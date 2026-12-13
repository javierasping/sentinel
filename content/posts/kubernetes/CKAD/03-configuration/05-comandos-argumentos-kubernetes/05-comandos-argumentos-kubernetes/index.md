---
title: "Comandos y argumentos de los contenedores"
description: "Cómo Kubernetes configura el proceso de un contenedor con command y args."
tags: [Kubernetes, CKAD, Containers, command, args]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/03-configuration/04-comandos-argumentos-docker/04-comandos-argumentos-docker/
  - /posts/kubernetes/ckad/03-configuration/05-solucion-lab-comandos-argumentos/05-solucion-lab-comandos-argumentos/
draft: true
---

Una imagen puede definir qué proceso arrancar y sus argumentos por defecto. En Kubernetes, command sustituye el ejecutable predeterminado de la imagen y args sustituye sus argumentos por defecto. Si no indicamos ninguno, se conservan los valores incluidos en la imagen.

En la forma ejecutable de un Dockerfile, ENTRYPOINT corresponde a command y CMD corresponde a args. Esto es útil cuando queremos reutilizar una imagen y cambiar solo sus opciones.

## Pasar argumentos al proceso

Este Pod inicia un proceso de larga duración con un argumento:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: worker
spec:
  containers:
    - name: worker
      image: busybox:1.36
      command: ["sh", "-c"]
      args: ["echo starting; sleep 3600"]
~~~

command y args son listas de cadenas. Kubernetes no añade un shell automáticamente. Si necesitamos encadenar órdenes con un punto y coma, usar pipes o redirecciones, o expandir variables, tenemos que invocar un shell explícitamente, por ejemplo con sh -c. Si la imagen ya declara el ejecutable esperado, normalmente basta con especificar args.

No confundas este campo con un comando de kubectl. Define el proceso dentro del contenedor. Para tareas que terminan, como generar un informe, suele encajar mejor un Job que un Pod de larga duración.

## Comprobar qué se está ejecutando

~~~bash
kubectl apply -f worker.yaml
kubectl get pod worker
kubectl logs worker
kubectl describe pod worker
~~~

Si el Pod termina enseguida, revisa el ejecutable, sus argumentos, el código de salida y la política de reinicio. En una imagen Docker, --entrypoint cambia el proceso principal. En un Pod, esa configuración va en command. Cambiar command o args no requiere reconstruir la imagen.

La forma shell de ENTRYPOINT o CMD puede tener un comportamiento distinto de la forma ejecutable, especialmente al enviar señales al proceso. Para aplicaciones que deben cerrarse correctamente, conviene entender qué proceso recibe las señales y probar la imagen.
