---
title: "ReplicaSets in Kubernetes"
description: "How a ReplicaSet maintains a desired number of Pods through labels and reconciliation."
tags: [Kubernetes, CKAD, ReplicaSets]
date: 2026-10-28T00:00:00+02:00
weight: 70
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/09-solucion-lab-replicasets/09-solucion-lab-replicasets/
draft: true
---

If an application needs several instances, a manually created Pod is not enough. When it is deleted, nothing replaces it. A **ReplicaSet** watches Pods that match its selector and creates or removes replicas until it reaches the declared count.

## Declare the desired state

The selector identifies the Pods it manages. The template describes the Pods it creates:

~~~yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: web
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
~~~

The selector labels must match the template labels. Apply the file and inspect the result:

~~~bash
kubectl apply -f replicaset.yaml
kubectl get rs,pods -l app=web
kubectl describe rs web
kubectl scale rs web --replicas=5
~~~

If a Pod disappears, the ReplicaSet detects that fewer than three remain and creates another. If too many Pods match the selector, it may remove some to return to the requested count. A broad selector that also matches unrelated Pods can cause surprises.

## Replicas are not rollouts

A ReplicaSet maintains a count, not a version-update strategy. Changing its template image can create new Pods, but it does not provide the rollout history and controls we usually need when updating an application. A [Deployment](/en/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/) manages ReplicaSets through that lifecycle.

We do not normally create ReplicaSets directly in application work. Understanding them helps explain the hierarchy and diagnose which controller maintains a Pod:

~~~bash
kubectl get rs
kubectl describe rs web
kubectl get pods -l app=web
~~~

Deleting a ReplicaSet deletes its Pods by default. <code>--cascade=orphan</code> changes that behavior. Update the resource that actually owns the replicas.
