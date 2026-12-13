---
title: "Monitoring and Troubleshooting Kubernetes"
description: "Commands to understand Pod and node state, resource use, and common failures."
tags: [Kubernetes, CKAD, Troubleshooting, kubectl]
date: 2026-10-28T00:00:00+02:00
weight: 30
aliases:
  - /posts/kubernetes/ckad/05-observability/07-solucion-lab-monitoring/07-solucion-lab-monitoring/
draft: true
---

When an application fails, it is more useful to follow the evidence than to guess. Start with the affected object, inspect events, and expand the diagnosis based on the symptom.

~~~bash
kubectl get pods -A
kubectl describe pod app
kubectl get events --sort-by=.metadata.creationTimestamp
kubectl get pod app -o wide
~~~

`describe` gathers state, conditions, configuration, and recent events. Events often explain why a Pod was not scheduled or why an image pull failed. Some apparent errors are container waiting reasons. `ErrImagePull` reports a failure while trying to pull the image. `ImagePullBackOff` means Kubernetes is retrying with backoff. `CrashLoopBackOff` means the container keeps failing and the next restarts are spaced out. `Pending` often points to scheduling, volumes, or insufficient resources. Confirm the cause in events and the description.

## Resources and processes

`kubectl top` reads metrics from Metrics Server, if it is installed and available:

~~~bash
kubectl top nodes
kubectl top pods -A --containers
kubectl logs pod/app -c app --previous
~~~

It is not a historical metrics platform and will not show data if Metrics Server is unavailable. To inspect a process, use `kubectl exec` when the container has tools:

~~~bash
kubectl exec deploy/api -- printenv
kubectl exec deploy/api -- sh
~~~

Minimal images may not include a shell. `kubectl debug` can add an ephemeral container to a Pod for investigation without changing its image:

~~~bash
kubectl debug -it pod/api-abc --image=busybox:1.36 --target=api
~~~

The `--target` option depends on runtime and cluster support. You need permission to create the debugging container. Do not use this operation to alter an environment you do not own.

If a Pod will not start, inspect `kubectl describe`, logs, and events before changing the manifest. If it starts but a connection fails, trace the path from the Service and its EndpointSlices through labels, ports, and NetworkPolicies.
