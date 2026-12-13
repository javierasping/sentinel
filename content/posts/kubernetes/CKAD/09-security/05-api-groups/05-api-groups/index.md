---
title: "API Groups, versiones y deprecaciones"
description: "Cómo encontrar recursos en la API de Kubernetes y adaptar manifiestos a versiones compatibles."
tags: [Kubernetes, CKAD, API, Versions]
date: 2026-10-28T00:00:00+02:00
weight: 60
aliases:
  - /posts/kubernetes/ckad/09-security/15-api-versions/15-api-versions/
  - /posts/kubernetes/ckad/09-security/16-api-deprecations/16-api-deprecations/
  - /posts/kubernetes/ckad/09-security/17-solucion-lab-api-versions-deprecations/17-solucion-lab-api-versions-deprecations/
draft: true
---

Cada manifiesto indica una apiVersion y un kind. La API agrupa recursos relacionados. Pod pertenece al grupo core y se declara como v1. Deployment pertenece a apps y suele declararse como apps/v1. Job pertenece a batch y usa batch/v1.

## Descubrir recursos y campos

~~~bash
kubectl api-resources
kubectl api-versions
kubectl explain deployment
kubectl explain deployment.spec.strategy --recursive
~~~

api-resources muestra nombres cortos, grupos, versiones y si un recurso es namespaced. api-versions lista las versiones que sirve el API Server. kubectl explain consulta el esquema disponible en el servidor y puede ser más fiable que copiar un ejemplo antiguo.

Las versiones Alpha indican una funcionalidad experimental y pueden cambiar o desaparecer. Beta ofrece más estabilidad, aunque aún puede evolucionar. Para aplicaciones, lo habitual es elegir versiones estables como v1 o apps/v1.

## Adaptarse a una versión retirada

Una API puede quedar obsoleta y dejar de servirse en una versión futura. Cuando eso ocurre, el API Server rechaza manifiestos antiguos aunque el objeto conceptual siga existiendo. Revisa apiVersion y los campos requeridos contra la versión del clúster antes de aplicar:

~~~bash
kubectl explain ingress
kubectl api-resources --api-group=networking.k8s.io
kubectl get deployment web -o yaml
~~~

No basta con cambiar la cadena apiVersion si el esquema nuevo también ha cambiado. Migra los campos, conserva labels y selectores correctos, y comprueba el objeto resultante. La versión de almacenamiento interna del API Server es un detalle de administración del clúster. Para desarrollar, utiliza una versión servida y estable.

La [política oficial de deprecación de Kubernetes](https://kubernetes.io/docs/reference/deprecation-policy/) explica los plazos según la estabilidad de cada API.
