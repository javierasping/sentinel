---
title: "Services in Kubernetes"
description: "How to give a stable address to a set of Pods and check its backends."
tags: [Kubernetes, CKAD, Services, Networking]
date: 2026-12-13T00:00:00+01:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/14-services/14-services/
  - /posts/kubernetes/ckad/02-core-concepts/15-services-clusterip/15-services-clusterip/
  - /posts/kubernetes/ckad/02-core-concepts/16-solucion-lab-services/16-solucion-lab-services/
draft: true
---

Pods can be replaced and receive a different IP address. A **Service** provides a stable access point and selects the Pods that receive connections. It usually selects them by labels, so we can replace Pods without changing the name a client uses.

## Connect a Service to its Pods

This example declares a Deployment and a Service. The selector uses the same label as the Deployment template:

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
        - name: nginx
          image: nginx:1.27
          ports:
            - name: http
              containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 8080
      targetPort: http
~~~

The Service listens on port 8080 and forwards to the port named http on each Pod. port is the Service port, and targetPort is the container port. If targetPort is omitted, it uses the same value as port. Named ports help keep the relationship when the container port number changes.

ClusterIP is the default type and is used inside the cluster. NodePort also exposes a port on each node. LoadBalancer requests integration with an external load balancer if the platform provides one. ExternalName creates a DNS CNAME response for an external name. It does not select Pods or create a proxy.

For a `NodePort` Service, the `nodePort` field exposes a port on each node. Traffic reaches the Service `port` and is then forwarded to the Pod `targetPort`. If we omit `nodePort`, Kubernetes can assign one from the range configured for the cluster:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: web-public
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: http
      nodePort: 30080
~~~

The valid `nodePort` range is configured in the API Server and can vary. The Service is only reachable from outside if the network allows traffic to the node IP and that port.

For example, an ExternalName Service can point to a database managed outside the cluster:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: reports-db
spec:
  type: ExternalName
  externalName: database.example.net
~~~

We can create a Service for a Deployment with kubectl expose deployment web --port=8080 --target-port=80. Check the generated selector before relying on it.

## DNS and troubleshooting

A client in the same namespace can resolve web. From another namespace it can use web.testing. The fully qualified name ends in .svc.cluster.local, and it only resolves inside the cluster DNS network.

~~~bash
kubectl get services
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl describe service web
kubectl get pods -l app=web --show-labels
~~~

If a Service exists but does not connect, confirm that ready Pods have matching labels, targetPort is correct, and EndpointSlices exist. An empty selector or a mismatched label leaves the Service with no backends. NetworkPolicies can also block a connection even when the Service is configured correctly. The [Service documentation](https://kubernetes.io/docs/concepts/services-networking/service/) explains the types and DNS discovery.
