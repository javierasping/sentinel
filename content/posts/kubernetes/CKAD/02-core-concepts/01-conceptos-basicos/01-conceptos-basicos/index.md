---
title: "Arquitectura de Kubernetes"
description: "Cómo se organizan los nodos y qué componentes colaboran para mantener el estado de un clúster Kubernetes."
tags: [Kubernetes, CKAD, Arquitectura]
date: 2026-10-28T00:00:00+02:00
weight: 10
draft: true
---

Cuando enviamos un manifiesto, Kubernetes no lo ejecuta directamente en el nodo. Primero recibe una petición a la API y varios componentes colaboran para convertir lo que hemos declarado en recursos funcionando. Entender ese recorrido ayuda a diagnosticar problemas sin memorizar una lista de procesos.

## El clúster y sus nodos

Un clúster es el conjunto de máquinas que ejecutan Kubernetes. Cada máquina registrada es un **nodo**. A grandes rasgos, distinguimos el plano de control, que coordina el clúster, y los nodos de trabajo, que ejecutan los Pods de las aplicaciones.

El plano de control no es necesariamente una sola máquina. En una instalación administrada, parte de sus componentes puede estar oculta para quien despliega aplicaciones. Para el trabajo del CKAD nos interesa entender qué responsabilidad tiene cada componente, no instalarlo ni operarlo.

## Qué hace cada componente

El **API Server** es la puerta de entrada al clúster. `kubectl` le envía las peticiones y el servidor valida y guarda los objetos aceptados. **etcd** es una base de datos clave-valor que almacena el estado persistente del clúster. Las aplicaciones normalmente no interactúan con ella directamente.

El **Scheduler** busca un nodo apropiado para los Pods que todavía no tienen uno asignado. Tiene en cuenta recursos disponibles y restricciones como `nodeSelector`, afinidad y taints. El scheduler decide la ubicación, pero no inicia por sí mismo el contenedor.

Los **controllers** comparan el estado actual con el estado deseado y actúan cuando hay diferencias. El Controller Manager reúne varios controladores, por ejemplo el que mantiene las réplicas de un Deployment. Esa reconciliación explica por qué Kubernetes vuelve a crear un Pod eliminado si pertenece a un controlador.

En cada nodo, **kubelet** observa los Pods que se le han asignado y pide al runtime que prepare sus contenedores. El runtime, como `containerd`, se ocupa de la ejecución de contenedores. Puedes ampliar esta última parte en [Docker, containerd y los runtimes](/posts/kubernetes/ckad/02-core-concepts/02-docker-vs-containerd/02-docker-vs-containerd/).

## Recorrido de una petición

Al ejecutar:

```bash
kubectl apply -f deployment.yaml
```

`kubectl` envía el objeto al API Server. Tras validarlo, Kubernetes guarda el estado deseado. El controlador del Deployment crea un ReplicaSet. Este solicita Pods y el Scheduler los asigna a nodos. Después, kubelet pide al runtime que ejecute los contenedores.

El proceso no termina cuando el comando devuelve el control. Los controladores siguen observando el estado y corrigen las diferencias. Un `kubectl apply` exitoso confirma que la petición se aceptó, pero la aplicación todavía podría no estar lista. Para comprobarlo, consultamos el Deployment y sus Pods:

```bash
kubectl get deployments,pods
kubectl describe deployment mi-app
kubectl get events --sort-by=.metadata.creationTimestamp
```

Cuando un Pod queda `Pending`, revisamos los eventos y las restricciones de scheduling. Si el contenedor se reinicia, consultamos su estado y los logs. En los artículos de [Pods](/posts/kubernetes/ckad/02-core-concepts/04-recap-pods/04-recap-pods/) y [troubleshooting](/posts/kubernetes/ckad/05-observability/06-monitoring-and-debugging-applications/06-monitoring-and-debugging-applications/) veremos esos casos.

## Ideas para quedarse

El API Server recibe y valida peticiones, y etcd conserva el estado. Los controladores lo reconcilian, el Scheduler asigna Pods a nodos y kubelet pide al runtime que los ponga en marcha. Esta división de responsabilidades permite que Kubernetes mantenga las aplicaciones en ejecución sin que tengamos que lanzar comandos continuamente.

## Fuentes

- [Componentes de Kubernetes](https://kubernetes.io/docs/concepts/overview/components/)
- [Controladores de Kubernetes](https://kubernetes.io/docs/concepts/architecture/controller/)
