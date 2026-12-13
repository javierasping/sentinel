---
title: "Deployments en Kubernetes"
description: "Cómo un Deployment mantiene réplicas y coordina cambios de versión de una aplicación."
tags: [Kubernetes, CKAD, Deployments]
date: 2026-10-28T00:00:00+02:00
weight: 80
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/11-solucion-lab-deployments/11-solucion-lab-deployments/
draft: true
---

Un **Deployment** describe cómo queremos ejecutar una aplicación sin gestionar cada Pod a mano. Mantiene el número de réplicas y administra ReplicaSets para desplegar nuevas versiones. Si ya conoces los [Pods](/posts/kubernetes/ckad/02-core-concepts/04-recap-pods/04-recap-pods/) y [ReplicaSets](/posts/kubernetes/ckad/02-core-concepts/08-replicasets/08-replicasets/), el Deployment es la capa que coordina su ciclo de vida.

## Una aplicación con tres réplicas

~~~yaml
apiVersion: apps/v1
kind: Deployment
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
          ports:
            - containerPort: 80
~~~

El selector del Deployment debe coincidir con las labels de la plantilla. Los Pods heredan esas labels y el ReplicaSet creado por el Deployment los mantiene. Aplicamos y comprobamos:

~~~bash
kubectl apply -f deployment.yaml
kubectl get deployment,rs,pods -l app=web
kubectl rollout status deployment/web
~~~

Podemos cambiar el número deseado de réplicas o actualizar la imagen:

~~~bash
kubectl scale deployment/web --replicas=5
kubectl set image deployment/web nginx=nginx:1.28
kubectl rollout status deployment/web
~~~

El Deployment conserva revisiones cuando cambia su Pod template. Un cambio en labels que no forman parte del template puede actualizar metadatos sin crear una versión nueva de los Pods. La imagen sí forma parte de la plantilla.

## Qué mirar cuando algo no funciona

Si el Deployment no alcanza las réplicas, revisa <code>kubectl describe deployment</code>, el ReplicaSet asociado y los eventos de los Pods. Una imagen inválida, una solicitud de recursos que no cabe en los nodos o una probe que falla pueden impedir que los Pods estén disponibles. <code>kubectl get deployment</code> muestra <code>READY</code> y <code>AVAILABLE</code>. No basta con que el objeto exista.

No edites los Pods creados por el Deployment. El controlador puede reemplazarlos y perder esos cambios, así que modifica el Deployment o su manifiesto. En [Rolling Updates y Rollbacks](/posts/kubernetes/ckad/06-pod-design/03-rolling-updates-rollbacks/03-rolling-updates-rollbacks/) veremos cómo observar y revertir una actualización.
