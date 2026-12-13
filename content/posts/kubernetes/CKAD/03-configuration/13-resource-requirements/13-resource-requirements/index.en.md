---
title: "Resource Management in Kubernetes"
description: "What requests and limits express, and how ResourceQuota and LimitRange control consumption."
tags: [Kubernetes, CKAD, CPU, Memory, ResourceQuota]
date: 2026-10-28T00:00:00+02:00
weight: 60
aliases:
  - /posts/kubernetes/ckad/03-configuration/14-solucion-lab-resource-requirements/14-solucion-lab-resource-requirements/
draft: true
---

The Scheduler needs to know whether a node has enough capacity for a Pod. It uses the **requests** declared by its containers. **Limits** set the maximum CPU or memory each container can use.

~~~yaml
resources:
  requests:
    cpu: "250m"
    memory: "128Mi"
  limits:
    cpu: "1"
    memory: "256Mi"
~~~

One CPU core is 1000m. Memory is usually expressed in Mi or Gi. A request helps the scheduler evaluate available capacity when placing a Pod. It does not reserve an exclusive physical CPU. If the application exceeds its request and the node has resources available, it can use more, up to its configured limit.

CPU and memory behave differently at the limit. A CPU limit applies throttling. This reduces available CPU time but does not terminate the container. When memory use exceeds its limit, the kernel may terminate a process. In Kubernetes, this often appears as `OOMKilled`. A request that is too high can leave the Pod `Pending` if no node has enough capacity.

## Setting defaults and limits for a namespace

A **LimitRange** can provide defaults and set per-container minimums or maximums. This way, a Pod that omits a value can receive one when it is admitted:

~~~yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: app-limits
  namespace: testing
spec:
  limits:
    - type: Container
      defaultRequest:
        cpu: "100m"
        memory: "128Mi"
      default:
        cpu: "500m"
        memory: "256Mi"
      min:
        cpu: "50m"
        memory: "64Mi"
      max:
        cpu: "2"
        memory: "1Gi"
~~~

A **ResourceQuota** limits aggregate consumption or the number of objects in a namespace:

~~~yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: app-budget
  namespace: testing
spec:
  hard:
    requests.cpu: "2"
    requests.memory: "2Gi"
    limits.cpu: "4"
    limits.memory: "4Gi"
    pods: "10"
~~~

Once a quota is exhausted, the API server can reject new objects even when the YAML is valid. If the quota tracks requests or limits and a Pod does not declare those values, a LimitRange can provide defaults. Without them, creation may fail.

For diagnosis, distinguish a Pod that cannot fit on any node from a container that runs out of memory:

~~~bash
kubectl describe pod my-app
kubectl describe resourcequota app-budget -n testing
kubectl top pods -n testing --containers
~~~

`kubectl top` depends on Metrics Server being installed and available. `describe` and events help find why a Pod is `Pending`. The container state and last termination can help identify `OOMKilled`. Set requests and limits using application usage data instead of copying values from another environment.

The [official resource management documentation](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) explains how these values are applied.
