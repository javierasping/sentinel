---
title: "Rolling Updates y Rollbacks"
description: "Cómo actualizar un Deployment de forma gradual, observar el rollout y volver a una revisión anterior."
tags: [Kubernetes, CKAD, Deployments, Rollouts]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/06-pod-design/04-updating-a-deployment/04-updating-a-deployment/
  - /posts/kubernetes/ckad/06-pod-design/05-solucion-lab-rolling-updates/05-solucion-lab-rolling-updates/
draft: true
---

Un Deployment puede reemplazar Pods antiguos por nuevos de forma gradual y así evitar detener toda la aplicación a la vez. La estrategia predeterminada es <code>RollingUpdate</code>. <code>Recreate</code> termina los Pods anteriores antes de crear los nuevos.

## Controlar una actualización gradual

Con <code>maxSurge</code> indicamos cuántos Pods adicionales podemos crear. Con <code>maxUnavailable</code> indicamos cuántos pueden no estar disponibles durante el cambio.

~~~yaml
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
~~~

Con cuatro réplicas, estos valores permiten un Pod adicional y como máximo uno no disponible. Los porcentajes se calculan respecto a las réplicas deseadas. <code>maxSurge</code> redondea hacia arriba y <code>maxUnavailable</code> hacia abajo.

Al cambiar el Pod template, por ejemplo la imagen, el Deployment crea una revisión:

~~~bash
kubectl set image deployment/web nginx=nginx:1.28
kubectl rollout status deployment/web
kubectl rollout history deployment/web
~~~

Antes de continuar, comprueba que las réplicas están listas y que la versión nueva funciona. <code>rollout status</code> confirma el estado que observa el controlador, pero no prueba por sí solo el comportamiento de la aplicación.

## Volver atrás

Si una versión no funciona, <code>rollout undo</code> restaura la revisión anterior:

~~~bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl rollout history deployment/web
~~~

También podemos volver a una revisión concreta con <code>--to-revision</code>. El historial disponible depende de <code>revisionHistoryLimit</code>. No es un sistema de almacenamiento permanente de versiones.

<code>Recreate</code> puede servir cuando dos versiones no deben coexistir, pero crea una interrupción durante el cambio. Para minimizar interrupciones, revisa readiness probes, capacidad para <code>maxSurge</code> y la compatibilidad entre versiones. Si los Pods nuevos no progresan, inspecciona el Deployment, ReplicaSets, Pods y eventos antes de lanzar otro rollout.
