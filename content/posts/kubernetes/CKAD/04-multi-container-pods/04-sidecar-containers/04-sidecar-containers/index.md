---
title: "Sidecar Containers en Kubernetes"
description: "Cómo un contenedor auxiliar comparte el ciclo de vida de un Pod y qué aporta el soporte nativo."
tags: [Kubernetes, CKAD, Sidecar, Pods]
date: 2026-12-13T00:00:00+01:00
weight: 30
draft: true
---

Un **sidecar** acompaña al contenedor principal para añadir una función que la aplicación no necesita implementar por sí misma. Puede recopilar logs, renovar archivos o actuar como proxy local. Ambos contenedores viven en el mismo Pod, comparten su red y pueden montar un volumen común.

Este Pod ilustra un caso sencillo de recolección de logs. La aplicación escribe en un directorio compartido y el sidecar sigue el archivo para enviar su contenido a su propia salida estándar:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: log-demo
spec:
  initContainers:
    - name: log-reader
      image: busybox:1.36
      restartPolicy: Always
      command:
        - sh
        - -c
        - until [ -f /var/log/app/app.log ]; do sleep 1; done; exec tail -f /var/log/app/app.log
      volumeMounts:
        - name: app-logs
          mountPath: /var/log/app
  containers:
    - name: app
      image: busybox:1.36
      command:
        - sh
        - -c
        - i=0; while true; do i=$((i + 1)); echo "message-$i" >> /var/log/app/app.log; sleep 5; done
      volumeMounts:
        - name: app-logs
          mountPath: /var/log/app
  volumes:
    - name: app-logs
      emptyDir: {}
~~~

El sidecar aparece dentro de `initContainers` con `restartPolicy: Always`. Es un sidecar nativo. Se inicia en el orden de los init containers, permanece activo junto a la aplicación y se detiene después de que terminan los contenedores principales. Esta funcionalidad es estable desde Kubernetes 1.33. En versiones anteriores todavía estaba en desarrollo, así que comprueba qué versión utiliza el clúster.

Podemos consultar la salida del sidecar sin entrar al nodo:

~~~bash
kubectl logs pod/log-demo -c log-reader --follow
kubectl describe pod log-demo
~~~

El ejemplo demuestra el ciclo de vida y el volumen compartido. Un agente real suele reenviar esos logs a un sistema externo. Para una tarea que termina antes de la aplicación, utiliza un [Init Container](/posts/kubernetes/ckad/04-multi-container-pods/03-init-containers/03-init-containers/). Para conocer los patrones de agrupación, vuelve a [Multi-Container Pods](/posts/kubernetes/ckad/04-multi-container-pods/01-multi-container-pods/01-multi-container-pods/).

La [documentación oficial de Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) detalla este orden de inicio y apagado.
