---
title: "ReplicaSets en Kubernetes"
description: "Cómo un ReplicaSet mantiene un número deseado de Pods mediante labels y reconciliación."
tags: [Kubernetes, CKAD, ReplicaSets]
date: 2026-10-28T00:00:00+02:00
weight: 70
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/09-solucion-lab-replicasets/09-solucion-lab-replicasets/
draft: true
---

Si necesitamos que una aplicación tenga varias instancias, un Pod creado a mano no basta. Si se elimina, nadie lo reemplaza. Un **ReplicaSet** observa Pods que coinciden con su selector y crea o elimina réplicas hasta alcanzar el número declarado.

## Declarar el estado deseado

El selector identifica los Pods que administra. La plantilla describe los que creará:

~~~yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
~~~

Las labels del selector deben coincidir con las de la plantilla. Aplicamos el archivo y observamos el resultado:

~~~bash
kubectl apply -f replicaset.yaml
kubectl get rs,pods -l app=web
kubectl describe rs web
kubectl scale rs web --replicas=5
~~~

Si un Pod desaparece, el ReplicaSet detecta que hay menos de tres y crea otro. Si aparecen demasiados Pods que cumplen el selector, puede eliminarlos para volver al número pedido. Por eso un selector amplio o que coincide con Pods ajenos puede causar sorpresas.

## Réplicas no son actualizaciones

Un ReplicaSet mantiene la cantidad de réplicas, pero no ofrece una estrategia para actualizar versiones. Cambiar la imagen de su plantilla puede crear Pods nuevos, aunque no proporciona el historial ni el control de rollout que solemos necesitar al actualizar una aplicación. Para gestionar ese ciclo usamos un [Deployment](/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/), que administra los ReplicaSets.

En aplicaciones normales no creamos ReplicaSets directamente. Es útil conocerlos para entender la jerarquía y diagnosticar qué controlador mantiene un Pod:

~~~bash
kubectl get rs
kubectl describe rs web
kubectl get pods -l app=web
~~~

Al borrar un ReplicaSet, sus Pods se eliminan por defecto. El argumento <code>--cascade=orphan</code> cambia esa conducta. Conviene actualizar el recurso que realmente es dueño de las réplicas.
