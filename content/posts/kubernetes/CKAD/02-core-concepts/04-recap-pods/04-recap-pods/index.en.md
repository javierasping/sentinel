---
title: "Pods in Kubernetes"
description: "What a Pod represents, how to create one, and why applications usually scale with more Pods."
tags: [Kubernetes, CKAD, Pods]
date: 2026-10-28T00:00:00+02:00
weight: 40
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/05-pods-with-yaml/05-pods-with-yaml/
  - /posts/kubernetes/ckad/02-core-concepts/06-demo-pods-with-yaml/06-demo-pods-with-yaml/
  - /posts/kubernetes/ckad/02-core-concepts/07-solucion-lab-pods/07-solucion-lab-pods/
draft: true
---

Kubernetes schedules **Pods**, not standalone containers. A Pod is the smallest unit we can deploy. It groups one or more containers that share networking, declared storage, and a lifecycle. Most Pods have one main container. When two processes need to scale independently, they usually belong in separate Pods.

## Create a Pod to understand the resource

We can request one imperatively:

~~~bash
kubectl run web --image=nginx:1.27
kubectl get pods -o wide
kubectl describe pod web
~~~

Or describe the desired state in YAML:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - name: http
          containerPort: 80
~~~

<code>metadata.name</code> identifies the object in its namespace. The <code>app: web</code> label lets other resources find it. Under <code>spec.containers</code> we declare the container and its image. <code>containerPort</code> documents its port inside the Pod. It does not publish the application outside the cluster.

Apply and inspect with <code>kubectl apply -f pod.yaml</code>, <code>kubectl get pod web</code>, and <code>kubectl logs web</code>. To delete this standalone Pod, run <code>kubectl delete pod web</code>. If a Deployment or ReplicaSet owns the Pod, its controller may create another one to maintain the desired state.

## State and lifecycle

A Pod can move through phases such as <code>Pending</code>, <code>Running</code>, <code>Succeeded</code>, or <code>Failed</code>. The phase does not tell the whole story. A container may be <code>Waiting</code> with <code>ImagePullBackOff</code> or restarting with <code>CrashLoopBackOff</code> while the Pod remains <code>Running</code>. Use <code>kubectl describe pod</code>, events, and logs to find the cause.

A Pod created directly is not recreated when we delete it. To maintain replicas, delegate that job to a controller, usually a [Deployment](/en/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/). Each replica is a separate Pod. We do not add copies of the same container inside one.

Containers in one Pod share its IP and can communicate through <code>localhost</code>, so they must coordinate ports. To share files, the Pod declares a volume and each container mounts it. The [multi-container Pod patterns](/en/posts/kubernetes/ckad/04-multi-container-pods/01-multi-container-pods/01-multi-container-pods/) article explains when this is useful.

If a Pod stays pending, inspect its events. A missing image, insufficient resources, or a scheduling rule may prevent it from being scheduled. If it is running but needs a stable access point, use a [Service](/en/posts/kubernetes/ckad/07-services-networking/01-services/01-services/).
