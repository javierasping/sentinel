---
title: "Pods en Kubernetes"
description: "Qué representa un Pod, cómo se crea y por qué las aplicaciones suelen escalar con más Pods."
tags: [Kubernetes, CKAD, Pods]
date: 2026-10-28T00:00:00+02:00
weight: 40
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/05-pods-with-yaml/05-pods-with-yaml/
  - /posts/kubernetes/ckad/02-core-concepts/06-demo-pods-with-yaml/06-demo-pods-with-yaml/
  - /posts/kubernetes/ckad/02-core-concepts/07-solucion-lab-pods/07-solucion-lab-pods/
draft: true
---

Kubernetes programa **Pods**, no contenedores sueltos. Un Pod es la unidad más pequeña que podemos desplegar. Reúne uno o más contenedores que comparten red, almacenamiento declarado y ciclo de vida. Lo habitual es que cada Pod tenga un contenedor principal. Si dos procesos necesitan escalarse por separado, normalmente conviene ejecutarlos en Pods distintos.

## Crear un Pod para entender el recurso

Podemos pedirlo de forma imperativa:

~~~bash
kubectl run web --image=nginx:1.27
kubectl get pods -o wide
kubectl describe pod web
~~~

O describir el estado deseado en YAML:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - name: http
          containerPort: 80
~~~

<code>metadata.name</code> identifica el objeto en su namespace. La etiqueta <code>app: web</code> permite que otros recursos lo encuentren. En <code>spec.containers</code> declaramos el contenedor y su imagen. <code>containerPort</code> documenta el puerto que usa dentro del Pod. No publica por sí solo la aplicación fuera del clúster.

Aplicamos y verificamos con <code>kubectl apply -f pod.yaml</code>, <code>kubectl get pod web</code> y <code>kubectl logs web</code>. Para eliminar este Pod independiente, usamos <code>kubectl delete pod web</code>. Si el Pod pertenece a un Deployment o ReplicaSet, su controlador puede crear otro para mantener el estado deseado.

## Estado y ciclo de vida

Un Pod puede pasar por fases como <code>Pending</code>, <code>Running</code>, <code>Succeeded</code> o <code>Failed</code>. La fase no cuenta toda la historia. Un contenedor puede aparecer en <code>Waiting</code> con <code>ImagePullBackOff</code> o reiniciarse con <code>CrashLoopBackOff</code> mientras el Pod siga en <code>Running</code>. Para encontrar la causa usamos <code>kubectl describe pod</code>, los eventos y los logs.

Un Pod creado directamente no se recrea si lo borramos. Para mantener réplicas delegamos esa tarea a un controlador, normalmente un [Deployment](/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/). Cada réplica es un Pod independiente. No añadimos copias del mismo contenedor dentro de un Pod.

Los contenedores del mismo Pod comparten la dirección IP y pueden hablar por <code>localhost</code>, así que coordinan sus puertos. Para compartir archivos, el Pod declara un volumen y cada contenedor lo monta. Los [patrones de Pods con varios contenedores](/posts/kubernetes/ckad/04-multi-container-pods/01-multi-container-pods/01-multi-container-pods/) explican cuándo compensa hacerlo.

Si el Pod queda pendiente, revisa los eventos. Puede deberse a que falta la imagen, hay recursos insuficientes o alguna regla impide programarlo. Si está en marcha pero necesitas un punto de acceso estable, usa un [Service](/posts/kubernetes/ckad/07-services-networking/01-services/01-services/).
