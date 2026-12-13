---
title: "Container Commands and Arguments"
description: "How Kubernetes configures a container process with command and args."
tags: [Kubernetes, CKAD, Containers, command, args]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/03-configuration/04-comandos-argumentos-docker/04-comandos-argumentos-docker/
  - /posts/kubernetes/ckad/03-configuration/05-solucion-lab-comandos-argumentos/05-solucion-lab-comandos-argumentos/
draft: true
---

An image can define which process to start and its default arguments. In Kubernetes, command replaces the image's default executable and args replaces its default arguments. If we specify neither, the image defaults are used.

In the exec form of a Dockerfile, ENTRYPOINT corresponds to command and CMD corresponds to args. This is useful when reusing an image and changing only its options.

## Pass arguments to the process

This Pod starts a long-running process with an argument:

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

command and args are lists of strings. Kubernetes does not add a shell automatically. If we need semicolons, pipes, redirection, or variable expansion, we invoke one explicitly, such as sh -c. If the image already defines the executable we need, specifying args is usually enough.

Do not confuse this field with a kubectl command. It defines the process inside the container. For work that finishes, such as generating a report, a Job is usually a better fit than a long-running Pod.

## Check what is running

~~~bash
kubectl apply -f worker.yaml
kubectl get pod worker
kubectl logs worker
kubectl describe pod worker
~~~

If the Pod exits immediately, check the executable, arguments, exit code, and restart policy. In a Docker image, --entrypoint changes the main process. In a Pod, use command instead. Changing command or args does not require rebuilding the image.

The shell form of ENTRYPOINT or CMD can behave differently from the exec form, especially when signals are sent to the process. For applications that need to shut down cleanly, understand which process receives the signals and test the image.
