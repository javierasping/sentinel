---
title: "Logs in Kubernetes"
description: "How to inspect the current and previous logs of Pod containers."
tags: [Kubernetes, CKAD, Logs, kubectl]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/05-observability/05-solucion-lab-logging/05-solucion-lab-logging/
draft: true
---

When a container exits or an application returns an error, logs are often the first clue. Kubernetes captures the process's standard output and error. We can inspect them with `kubectl logs` without logging into a node.

~~~bash
kubectl logs pod/web
kubectl logs -f pod/web
kubectl logs pod/web --since=10m
~~~

If a Pod has more than one container, select one:

~~~bash
kubectl logs pod/web -c app
kubectl logs pod/web -c sidecar --follow
~~~

For a Pod managed by a Deployment, we can use the resource name or a selector, even though a replacement Pod gets a different name:

~~~bash
kubectl logs deployment/api
kubectl logs -l app=api --all-containers=true --tail=100
~~~

If the container restarted, `--previous` shows logs from the previous instance:

~~~bash
kubectl logs pod/web -c app --previous
kubectl describe pod web
~~~

Container logs are temporary and may disappear when a Pod is deleted or the runtime rotates them. A real application often needs centralized logging, which kubectl logs does not provide. Before sharing logs, check for tokens, personal data, or other sensitive information.
