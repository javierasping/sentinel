---
title: "Labels, Selectors, and Annotations"
description: "How to label resources and connect Pods to controllers and Services with selectors."
tags: [Kubernetes, CKAD, Labels, Selectors, Annotations]
date: 2026-12-13T00:00:00+01:00
weight: 50
aliases:
  - /posts/kubernetes/ckad/06-pod-design/01-pod-design/01-pod-design/
  - /posts/kubernetes/ckad/06-pod-design/02-solucion-lab-labels-selectors/02-solucion-lab-labels-selectors/
draft: true
---

Kubernetes creates many objects, and names are not enough to group them. **Labels** are key-value pairs we attach to resources to classify them. A **selector** finds resources that meet certain conditions. A Service uses one to find its Pods, and a ReplicaSet uses one to identify the Pods it maintains.

## Add labels and filter

We can declare labels in <code>metadata</code>:

~~~yaml
metadata:
  labels:
    app: shop
    tier: frontend
    environment: dev
~~~

To inspect them and filter by equality:

~~~bash
kubectl get pods --show-labels
kubectl get pods -l app=shop
kubectl get pods -l 'environment!=prod'
kubectl get pods -l 'app=shop,tier=frontend'
~~~

Set-based expressions allow more options, such as <code>environment in (dev,staging)</code> or <code>tier notin (database)</code>. <code>Exists</code> checks that a key is present, and <code>DoesNotExist</code> checks that it is absent. If a selector does not find the Pod we expect, compare its labels with the selector conditions. The resource name does not matter.

## How controllers and Services use them

A ReplicaSet selects Pods, and its template declares the labels new Pods will receive. Its selector and template must agree. If two controllers accidentally adopt the same Pods, they can interfere. In a Deployment, let the controller manage the ReplicaSet and avoid changing its selectors after creation.

A Service uses its selector to group Pods behind a stable address. If it has no endpoints, checking the selector and labels is a useful first step:

~~~bash
kubectl get pods -l app=shop
kubectl get endpointslices
kubectl describe service shop
~~~

## Labels are different from annotations

**Annotations** also store key-value metadata, but they are not used to select objects. They hold information tools or people may need, such as a description, external identifier, or controller-specific configuration. Do not store passwords in labels or annotations.

Labels should be small, stable, and useful for querying. Before choosing one, think about what you want to find out, such as which Pods belong to the application or which environment they are deployed to. That helps the same criterion work across Deployments, Services, and troubleshooting commands.
