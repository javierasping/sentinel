---
title: "Init Containers"
description: "Prepare a Pod and run sequential tasks before starting the application."
tags: [Kubernetes, CKAD, Init Containers]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/04-multi-container-pods/04-solucion-lab-init-containers/04-solucion-lab-init-containers/
draft: true
---

An **init container** performs work before application containers start. Kubernetes runs init containers in order and waits for each one to complete successfully before starting the application. We can use them to prepare files, download data, or wait for a dependency. This keeps that logic out of the main image.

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

The volume lets the application see a file created by the init container. Containers do not automatically share a filesystem. If an init container fails, Kubernetes retries it according to the Pod restart policy. The application remains unstarted until initialization succeeds.

## Wait for a dependency

A common pattern checks a dependency before startup:

~~~yaml
initContainers:
  - name: wait-for-db
    image: busybox:1.36
    command: ["sh", "-c", "until nc -z database 5432; do sleep 2; done"]
~~~

The name must resolve through a Service, and network policy must allow the connection. A wait loop does not replace application resilience. The database can become unavailable after startup.

To troubleshoot, inspect init status and logs:

~~~bash
kubectl describe pod report
kubectl logs report -c prepare
kubectl get pod report -o jsonpath='{.status.initContainerStatuses[*].state}'
~~~

If a helper process must remain active alongside the application, do not use a regular init container. Use the native sidecar pattern described in the next article.
