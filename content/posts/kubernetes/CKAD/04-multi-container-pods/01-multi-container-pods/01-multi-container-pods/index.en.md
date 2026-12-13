---
title: "Multi-Container Pods and Design Patterns"
description: "When to group containers in a Pod and how sidecar, adapter, and ambassador patterns relate."
tags: [Kubernetes, CKAD, Pods, Multi-Container]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/04-multi-container-pods/02-multi-container-pods-design-patterns/02-multi-container-pods-design-patterns/
draft: true
---

Several containers can live in one Pod when they need to run and scale together. Grouping services only because they belong to the same application is not enough. Kubernetes schedules them as one unit, and they share the Pod network. To share files, the Pod declares a volume that both containers mount.

~~~yaml
spec:
  containers:
    - name: app
      image: example/api:1.0
    - name: log-forwarder
      image: example/forwarder:1.0
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  volumes:
    - name: logs
      emptyDir: {}
~~~

Each container has its own filesystem and process. The containers share the Pod IP and can communicate through <code>localhost</code>, so they must coordinate ports. This <code>emptyDir</code> lasts as long as the Pod. It is not persistent storage.

## Adapter and ambassador patterns

A **sidecar** adds a helper function to the main process, such as collecting logs or providing a local proxy. An **adapter** transforms application output into a format another system expects. The main container does not need to know about that format. An **ambassador** acts as a local proxy and presents a simpler connection to a remote service, perhaps hiding retry or destination details.

These are design patterns, not separate Kubernetes resource types. Use one Pod when the helper shares the application's lifecycle and must stay beside it. If it needs an independent deployment, scaling, or recovery cycle, a separate workload with its own Service is usually a better fit.

Do not confuse this pattern with an [Init Container](/en/posts/kubernetes/ckad/04-multi-container-pods/03-init-containers/03-init-containers/) or [native sidecars](/en/posts/kubernetes/ckad/04-multi-container-pods/04-sidecar-containers/04-sidecar-containers/), which have a specific lifecycle.
