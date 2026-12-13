---
title: "Admission Controllers en Kubernetes"
description: "Qué ocurre con una petición después de autenticarse y antes de guardarse en el clúster."
tags: [Kubernetes, CKAD, Admission Controllers, Security]
date: 2026-10-28T00:00:00+02:00
weight: 50
aliases:
  - /posts/kubernetes/ckad/09-security/12-solucion-lab-admission-controllers/12-solucion-lab-admission-controllers/
  - /posts/kubernetes/ckad/09-security/13-validating-and-mutating-admission-controllers/13-validating-and-mutating-admission-controllers/
  - /posts/kubernetes/ckad/09-security/14-solucion-lab-validating-mutating-admission-controllers/14-solucion-lab-validating-mutating-admission-controllers/
draft: true
---

Cuando una petición llega al API Server, primero se autentica la identidad y se comprueba si tiene autorización. Después pasa a la fase de **admission**. Los admission controllers pueden modificar o rechazar el objeto antes de que Kubernetes lo almacene.

Algunos controladores integrados aplican reglas del clúster, por ejemplo limitar recursos o validar políticas. Los **mutating** controllers pueden completar o cambiar campos. Los **validating** controllers aceptan o rechazan el objeto según ciertas reglas. Los webhooks permiten que el clúster consulte un servicio externo de mutación o validación.

## Qué significa para una aplicación

Un manifiesto puede ser YAML válido y aun así no superar una política de admisión. Puede faltarle un campo obligatorio o pedir un contenedor privilegiado. Un controlador mutador también puede añadir defaults, por lo que el objeto almacenado puede incluir campos que no escribimos.

Podemos detectar el rechazo sin crear el recurso usando validación del servidor cuando el recurso admite dry-run:

~~~bash
kubectl apply --dry-run=server -f deployment.yaml
kubectl describe pod app
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

El servidor aún puede aplicar validadores y mutadores que admitan dry-run. Si un webhook está caído o tarda demasiado, su failurePolicy determina si la petición se rechaza o continúa. El administrador del clúster debe valorar esa decisión desde el punto de vista de la disponibilidad y la seguridad.

Para quien despliega aplicaciones, lo importante es leer el mensaje de la API y ajustar el manifiesto a las políticas vigentes. No intentes habilitar plugins del API Server desde un Pod. La configuración del control plane queda fuera del trabajo de desarrollo de aplicaciones del CKAD.

La [documentación oficial de Admission Control](https://kubernetes.io/docs/reference/access-authn-authz/admission-controllers/) describe los plugins y sus fases.
