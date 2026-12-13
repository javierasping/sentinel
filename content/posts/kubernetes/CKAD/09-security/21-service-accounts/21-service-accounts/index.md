---
title: "ServiceAccounts en Kubernetes"
description: "Asigna una identidad a un Pod cuando una aplicación necesita hablar con la API."
tags: [Kubernetes, CKAD, ServiceAccounts, Security]
date: 2026-12-13T00:00:00+01:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/03-configuration/15-service-accounts/15-service-accounts/
draft: true
---

Una **ServiceAccount** representa la identidad de una aplicación dentro de un namespace. No es lo mismo que la identidad humana usada por kubectl. Si un Pod necesita consultar la API, le asignamos una cuenta y autorizamos solo las acciones necesarias mediante RBAC.

Cada namespace tiene una ServiceAccount default, pero eso no significa que deba usarse para todas las aplicaciones. Podemos crear una propia y seleccionarla en el Pod:

~~~yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: report-reader
---
apiVersion: v1
kind: Pod
metadata:
  name: report
spec:
  serviceAccountName: report-reader
  containers:
    - name: app
      image: example/report:1.0
~~~

Kubernetes administra tokens de corta duración que se proyectan en los Pods cuando hace falta. No crees tokens permanentes con Secrets para una aplicación si el clúster puede usar tokens proyectados. Un proceso que no llama al API Server normalmente no necesita montar credenciales:

~~~yaml
spec:
  automountServiceAccountToken: false
~~~

Para que la cuenta lea un recurso, enlazamos un Role o ClusterRole con un binding, según el alcance. Una ServiceAccount por sí sola no concede permisos. Revisa la identidad y su permiso efectivo con kubectl auth can-i --as=system:serviceaccount:default:report-reader get pods -n default. El impersonation puede requerir permisos propios del usuario que ejecuta la comprobación.

Limita el alcance del Role y del token, evita compartir la misma identidad entre aplicaciones no relacionadas y no imprimas el token en logs.

La [documentación oficial de ServiceAccounts](https://kubernetes.io/docs/concepts/security/service-accounts/) explica los tokens proyectados y la identidad de los Pods.
