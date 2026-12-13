---
title: "Init Containers"
description: "Prepara el entorno de un Pod y ejecuta tareas secuenciales antes de iniciar la aplicación."
tags: [Kubernetes, CKAD, Init Containers]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/04-multi-container-pods/04-solucion-lab-init-containers/04-solucion-lab-init-containers/
draft: true
---

Un **Init Container** realiza una tarea antes de que arranquen los contenedores de aplicación. Kubernetes los inicia en orden y espera a que cada uno termine correctamente. Podemos usarlos para preparar archivos, descargar datos o esperar a que una dependencia esté disponible. Así evitamos meter esa lógica en la imagen principal.

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: report
spec:
  initContainers:
    - name: prepare
      image: busybox:1.36
      command: ["sh", "-c", "echo ready > /work/status"]
      volumeMounts:
        - name: work
          mountPath: /work
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: work
          mountPath: /usr/share/nginx/html
  volumes:
    - name: work
      emptyDir: {}
~~~

El volumen permite que la aplicación vea el archivo creado por el init container. Los contenedores no comparten automáticamente el sistema de archivos. Si un init container falla, Kubernetes vuelve a intentarlo según la política de reinicio del Pod. La aplicación no arranca hasta que la inicialización termina correctamente.

## Esperar a una dependencia

Un patrón habitual es comprobar una dependencia antes del arranque:

~~~yaml
initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command: ["sh", "-c", "until nc -z database 5432; do sleep 2; done"]
~~~

La dirección debe resolverse mediante un Service y la política de red debe permitir la conexión. Un bucle de espera no sustituye la tolerancia a fallos de la aplicación. La base de datos puede dejar de estar disponible después del arranque.

Para diagnosticar, revisa el estado de init y sus logs:

~~~bash
kubectl describe pod report
kubectl logs report -c prepare
kubectl get pod report -o jsonpath='{.status.initContainerStatuses[*].state}'
~~~

Si el proceso auxiliar debe permanecer activo junto a la aplicación, no uses un init container convencional. Utiliza el patrón sidecar nativo descrito en la siguiente publicación.
