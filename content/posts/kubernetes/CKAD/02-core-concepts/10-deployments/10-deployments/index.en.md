---
title: "Deployments in Kubernetes"
description: "How a Deployment maintains replicas and coordinates application version changes."
tags: [Kubernetes, CKAD, Deployments]
date: 2026-10-28T00:00:00+02:00
weight: 80
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/11-solucion-lab-deployments/11-solucion-lab-deployments/
draft: true
---

A **Deployment** describes how we want an application to run without managing every Pod by hand. It maintains the replica count and manages ReplicaSets to roll out new versions. If you already know [Pods](/en/posts/kubernetes/ckad/02-core-concepts/04-recap-pods/04-recap-pods/) and [ReplicaSets](/en/posts/kubernetes/ckad/02-core-concepts/08-replicasets/08-replicasets/), the Deployment is the layer that coordinates their lifecycle.

## An application with three replicas

~~~yaml
apiVersion: apps/v1
kind: Deployment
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
          ports:
            - containerPort: 80
~~~

The Deployment selector must match the template labels. Pods inherit those labels, and the ReplicaSet created by the Deployment maintains them. Apply and verify:

~~~bash
kubectl apply -f deployment.yaml
kubectl get deployment,rs,pods -l app=web
kubectl rollout status deployment/web
~~~

We can change the desired replica count or update the image:

~~~bash
kubectl scale deployment/web --replicas=5
kubectl set image deployment/web nginx=nginx:1.28
kubectl rollout status deployment/web
~~~

The Deployment keeps revisions when its Pod template changes. A change to labels outside that template may update metadata without creating a new Pod revision. The image is part of the template.

## What to check when something fails

If the Deployment does not reach its replica count, inspect <code>kubectl describe deployment</code>, its ReplicaSet, and Pod events. An invalid image, a resource request that cannot fit on the nodes, or a failing probe may prevent Pods from becoming available. <code>kubectl get deployment</code> shows <code>READY</code> and <code>AVAILABLE</code>. The object's existence alone is not enough.

Do not edit Pods created by a Deployment. The controller can replace them and discard those changes, so update the Deployment or its manifest instead. In [Rolling Updates and Rollbacks](/en/posts/kubernetes/ckad/06-pod-design/03-rolling-updates-rollbacks/03-rolling-updates-rollbacks/), we will see how to watch and undo an update.
