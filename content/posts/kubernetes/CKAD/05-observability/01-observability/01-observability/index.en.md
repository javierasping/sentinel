---
title: "Probes: how Kubernetes knows whether an application is working"
description: "How readiness, liveness, and startup probes report an application's state."
tags: [Kubernetes, CKAD, Probes, Health Checks]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/05-observability/02-liveness-probes/02-liveness-probes/
  - /posts/kubernetes/ckad/05-observability/03-solucion-lab-readiness-liveness/03-solucion-lab-readiness-liveness-probes/
draft: true
---

A process that is still running does not necessarily mean the application can handle requests. Kubernetes cannot infer that by looking at the container either. Each **probe** helps Kubernetes decide whether to stop sending traffic, restart the container, or wait for the application to start.

## Three checks with three purposes

- **Readiness** tells Kubernetes whether the container can handle requests. When it fails, Kubernetes temporarily removes the Pod from its Services' ready endpoints, but does not restart it for that reason.
- **Liveness** checks whether the process is stuck and should be restarted. Do not use it to check a remote dependency such as a database. A shared failure could trigger a restart storm.
- **Startup** gives a slow application time to initialize. Until it succeeds, Kubernetes waits before running readiness and liveness probes.

Each probe belongs inside the container it checks:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: app
          image: example/app:1.0
          ports:
            - name: http
              containerPort: 8080
          startupProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 5
            failureThreshold: 30
          readinessProbe:
            httpGet:
              path: /ready
              port: http
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: http
            periodSeconds: 10
~~~

This example assumes the application implements those endpoints. The startup allowance is approximately periodSeconds times failureThreshold. With these values, Kubernetes waits up to about 150 seconds before treating startup as failed. Tune timeoutSeconds, successThreshold, initialDelaySeconds, and failureThreshold to match the application's actual behavior.

## Methods and troubleshooting

A probe can use httpGet, tcpSocket, exec, or grpc when the application implements the health protocol. An HTTP probe considers responses from 200 through 399 successful. A TCP probe only confirms that a connection can be opened. It does not prove that the application can process a request.

If the Deployment has a Service selecting its Pods, we can also inspect its EndpointSlices:

~~~bash
kubectl describe pod -l app=web
kubectl get pods -l app=web
kubectl get endpointslices -l kubernetes.io/service-name=web
~~~

A failed readiness probe usually removes traffic. A failed liveness probe restarts the container. If the application takes a long time to start, a startup probe describes that state more clearly than a very large initialDelaySeconds. The [official probe documentation](https://kubernetes.io/docs/concepts/workloads/pods/probes/) covers their parameters and results.
