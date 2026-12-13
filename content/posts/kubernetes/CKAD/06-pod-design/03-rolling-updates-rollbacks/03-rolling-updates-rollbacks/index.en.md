---
title: "Rolling Updates and Rollbacks"
description: "How to update a Deployment gradually, observe the rollout, and return to an earlier revision."
tags: [Kubernetes, CKAD, Deployments, Rollouts]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/06-pod-design/04-updating-a-deployment/04-updating-a-deployment/
  - /posts/kubernetes/ckad/06-pod-design/05-solucion-lab-rolling-updates/05-solucion-lab-rolling-updates/
draft: true
---

A Deployment can replace old Pods with new ones gradually and avoid stopping the whole application at once. The default strategy is <code>RollingUpdate</code>. <code>Recreate</code> terminates the old Pods before creating new ones.

## Control a gradual update

With <code>maxSurge</code>, we set how many extra Pods can be created. With <code>maxUnavailable</code>, we set how many may be unavailable during the change.

~~~yaml
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 1
~~~

With four replicas, these values allow one extra Pod and at most one unavailable Pod. Percentages are calculated against the desired replica count. <code>maxSurge</code> rounds up, while <code>maxUnavailable</code> rounds down.

When the Pod template changes, such as its image, the Deployment creates a revision:

~~~bash
kubectl set image deployment/web nginx=nginx:1.28
kubectl rollout status deployment/web
kubectl rollout history deployment/web
~~~

Before proceeding, check that replicas are ready and the new version works. <code>rollout status</code> confirms the controller's observed state. It does not prove by itself that the application behaves correctly.

## Roll back

If a version fails, <code>rollout undo</code> restores the previous revision:

~~~bash
kubectl rollout undo deployment/web
kubectl rollout status deployment/web
kubectl rollout history deployment/web
~~~

We can also return to a specific revision with <code>--to-revision</code>. Available history depends on <code>revisionHistoryLimit</code>. It is not permanent version storage.

<code>Recreate</code> can help when two versions must not coexist, but it causes downtime during the change. To minimize interruptions, check readiness probes, capacity for <code>maxSurge</code>, and compatibility between versions. If new Pods do not progress, inspect the Deployment, ReplicaSets, Pods, and events before starting another rollout.
