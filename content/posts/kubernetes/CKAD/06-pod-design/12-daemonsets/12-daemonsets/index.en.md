---
title: "DaemonSets in Kubernetes"
description: "Keep one Pod on every eligible node for node-level agents and services."
tags: [Kubernetes, CKAD, DaemonSets, Workloads]
date: 2026-12-13T00:00:00+01:00
weight: 50
draft: true
---

A **DaemonSet** ensures a Pod exists on every node that matches its selection rules. When an eligible node is added, the controller creates a Pod there. If a node no longer matches, its Pod is removed. We do not declare a fixed replica count as we do with a Deployment.

A common use is an agent that needs to run on each node, such as a log collector or networking component. It is usually not the right choice for an API that scales with traffic.

~~~yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-agent
spec:
  selector:
    matchLabels:
      app: node-agent
  template:
    metadata:
      labels:
        app: node-agent
    spec:
      nodeSelector:
        workload: general
      containers:
        - name: agent
          image: example/node-agent:1.0
~~~

The selector and template labels must match. nodeSelector limits eligible nodes. Node affinity can be used as well. The DaemonSet creates Pods on nodes that satisfy both conditions and the remaining constraints. Do not assume it runs on every node. Some taints can prevent that.

## Updates and diagnosis

The controller updates Pods according to updateStrategy. By default, it uses a rolling update. Check which nodes have a Pod and inspect events if one is missing:

~~~bash
kubectl get daemonset node-agent
kubectl get pods -l app=node-agent -o wide
kubectl describe daemonset node-agent
~~~

Use a DaemonSet when the unit of work is tied to each node. For a controlled number of application replicas, a Deployment remains the usual resource.
