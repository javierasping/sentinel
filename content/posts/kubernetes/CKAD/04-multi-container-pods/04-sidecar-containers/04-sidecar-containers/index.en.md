---
title: "Sidecar Containers in Kubernetes"
description: "How a helper container shares a Pod lifecycle and what native sidecar support adds."
tags: [Kubernetes, CKAD, Sidecar, Pods]
date: 2026-12-13T00:00:00+01:00
weight: 30
draft: true
---

A **sidecar** accompanies the main container to add a capability the application does not need to implement itself. It might collect logs, refresh files, or act as a local proxy. Both containers live in the same Pod, share its network, and can mount a common volume.

This Pod shows a simple log collection pattern. The application writes to a shared directory, and the sidecar follows the file to send its contents to its own standard output:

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

The sidecar is listed under `initContainers` with `restartPolicy: Always`. It is a native sidecar. It starts in the init-container order, remains active alongside the application, and stops after the main containers finish. This feature has been stable since Kubernetes 1.33. It was still developing in earlier releases, so check the version when working with older clusters.

We can read the sidecar's output without accessing the node:

~~~bash
kubectl logs pod/log-demo -c log-reader --follow
kubectl describe pod log-demo
~~~

This example demonstrates lifecycle and shared storage. A real agent usually forwards those logs to an external system. For a task that finishes before the application starts, use an [Init Container](/en/posts/kubernetes/ckad/04-multi-container-pods/03-init-containers/03-init-containers/). For grouping patterns, see [Multi-Container Pods](/en/posts/kubernetes/ckad/04-multi-container-pods/01-multi-container-pods/01-multi-container-pods/).

The [official Sidecar Containers documentation](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) describes this startup and shutdown order.
