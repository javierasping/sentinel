---
title: "Monitorización y troubleshooting en Kubernetes"
description: "Comandos para entender el estado, consumo y fallos habituales de Pods y nodos."
tags: [Kubernetes, CKAD, Troubleshooting, kubectl]
date: 2026-10-28T00:00:00+02:00
weight: 30
aliases:
  - /posts/kubernetes/ckad/05-observability/07-solucion-lab-monitoring/07-solucion-lab-monitoring/
draft: true
---

Cuando una aplicación no funciona, es más útil seguir las señales que adivinar. Empieza por el objeto afectado, consulta los eventos y amplía el diagnóstico según el síntoma.

~~~bash
kubectl get pods -A
kubectl describe pod app
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get pod app -o wide
~~~

`describe` reúne estado, condiciones, configuración y eventos recientes. Los eventos suelen explicar por qué un Pod no se ha programado o por qué falla una imagen. Algunos estados que parecen errores son motivos de espera del contenedor. `ErrImagePull` señala un fallo al intentar descargar la imagen. `ImagePullBackOff` indica que Kubernetes ya está reintentando con pausas. `CrashLoopBackOff` significa que el contenedor falla repetidamente y los siguientes reinicios se espacian. `Pending` normalmente apunta a programación, volúmenes o recursos insuficientes. Confirma la causa en los eventos y en la salida de describe.

## Recursos y proceso

`kubectl top` lee métricas de Metrics Server, si está instalado y disponible:

~~~bash
kubectl top nodes
kubectl top pods -A --containers
kubectl logs pod/app -c app --previous
~~~

No sustituye a una plataforma de métricas históricas. Tampoco muestra datos si Metrics Server no está operativo. Para inspeccionar un proceso, usa `kubectl exec` cuando el contenedor tenga herramientas:

~~~bash
kubectl exec deploy/api -- printenv
kubectl exec deploy/api -- sh
~~~

Las imágenes mínimas a veces no incluyen shell. `kubectl debug` permite añadir un contenedor efímero al Pod para investigar sin cambiar su imagen:

~~~bash
kubectl debug -it pod/api-abc --image=busybox:1.36 --target=api
~~~

La opción `--target` depende del soporte del runtime y del clúster. Hace falta autorización para crear el contenedor de depuración. No uses esta operación para alterar un entorno ajeno.

Si el Pod no puede arrancar, revisa `kubectl describe`, logs y eventos antes de cambiar el manifiesto. Si sí arranca pero falla una conexión, sigue el recorrido desde el Service y sus EndpointSlices hasta labels, puertos y NetworkPolicies.
