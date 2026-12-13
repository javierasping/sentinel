---
title: "Blue-Green and Canary Strategies"
description: "How to compare versions and gradually switch traffic with native Kubernetes resources."
tags: [Kubernetes, CKAD, Deployments, Blue-Green, Canary]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/06-pod-design/07-canary-deployments/07-canary-deployments/
  - /posts/kubernetes/ckad/06-pod-design/08-solucion-lab-deployment-strategies/08-solucion-lab-deployment-strategies/
draft: true
---

Blue-Green and Canary strategies let us introduce a new version with more control than replacing every Pod at once. Kubernetes provides Deployments and Services for these flows. A Service alone does not offer weighted traffic percentages.

## Switching from Blue to Green

With Blue-Green, we keep two versions ready and choose which one receives traffic by changing a Service selector. The active version is Blue. We prepare Green in parallel, verify the application, and then switch the Service:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-blue
spec:
  replicas: 3
  selector:
    matchLabels:
      app: shop
      track: blue
  template:
    metadata:
      labels:
        app: shop
        track: blue
    spec:
      containers:
        - name: app
          image: example/shop:1.0
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    app: shop
    track: blue
  ports:
    - name: http
      port: 80
      targetPort: http
~~~

We create another Deployment with `track: green` and the new image. While the Service selects `blue`, requests continue to reach the previous version. Once Green is ready, we change the selector to `track: green`. To roll back, we select Blue again.

This strategy makes it easy to switch destinations, but we need to plan for capacity to keep both versions, sticky sessions, data migrations, and compatibility between versions.

## Introducing a Canary

A Canary receives a small portion of traffic while we observe the new version. We can put four stable Pods and one new Pod behind the same Service:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-stable
spec:
  replicas: 4
  selector:
    matchLabels:
      app: shop
      track: stable
  template:
    metadata:
      labels:
        app: shop
        track: stable
    spec:
      containers:
        - name: app
          image: example/shop:1.0
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: shop-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: shop
      track: canary
  template:
    metadata:
      labels:
        app: shop
        track: canary
    spec:
      containers:
        - name: app
          image: example/shop:1.1
          ports:
            - name: http
              containerPort: 8080
---
apiVersion: v1
kind: Service
metadata:
  name: shop
spec:
  selector:
    app: shop
  ports:
    - name: http
      port: 80
      targetPort: http
~~~

Each Deployment has its own selector, so they do not compete to adopt each other's Pods. The Service selects both. With five endpoints, the Canary may receive close to one fifth of the traffic. That is not a guaranteed percentage of requests because balancing happens over connections and depends on clients, sessions, and networking.

Watch errors and metrics before increasing Canary replicas. To distribute traffic by an explicit percentage for each route, request, or weight, we usually need an Ingress Controller or service mesh that supports that feature.
