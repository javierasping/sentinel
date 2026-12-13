---
title: "Kubectl: Managing Kubernetes Resources"
description: "Commands to create, inspect, generate, update, and apply Kubernetes resources."
tags: [Kubernetes, CKAD, kubectl]
date: 2026-10-28T00:00:00+02:00
weight: 90
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/18-formato-salida-kubectl/18-formato-salida-kubectl/
  - /posts/kubernetes/ckad/02-core-concepts/19-kubectl-explain/19-kubectl-explain/
  - /posts/kubernetes/ckad/02-core-concepts/20-solucion-test-comandos-imperativos/20-solucion-test-comandos-imperativos/
  - /posts/kubernetes/ckad/03-configuration/06-editar-pods-y-deployments/06-editar-pods-y-deployments/
draft: true
---

<code>kubectl</code> queries the Kubernetes API. Some commands create or change resources directly, while declarative manifests describe the desired state. Knowing both helps us handle a quick task and review or repeat a configuration.

## Create a resource or generate a template

Use <code>kubectl run</code> to create a Pod and <code>kubectl create deployment</code> to create a Deployment:

~~~bash
kubectl run web --image=nginx:1.27
kubectl create deployment api --image=nginx:1.27 --replicas=2
kubectl expose deployment api --port=80 --target-port=80
~~~

We can generate YAML without creating the resource:

~~~bash
kubectl create deployment api --image=nginx:1.27 --dry-run=client -o yaml > api.yaml
kubectl run web --image=nginx:1.27 --dry-run=client -o yaml
~~~

The output gives you a starting point. Review it before applying, because its fields depend on the command and kubectl version. Apply changes saved in files with:

~~~bash
kubectl diff -f api.yaml
kubectl apply -f api.yaml
kubectl get deployment api
kubectl delete -f api.yaml
~~~

## Inspect and modify

~~~bash
kubectl get pods -o wide
kubectl get pods -o name
kubectl get pod web -o yaml
kubectl get pods -o custom-columns="NAME:.metadata.name,IMAGE:.spec.containers[0].image"
kubectl explain deployment.spec.template.spec
~~~

<code>kubectl edit</code> changes the live object. That change may be lost if the manifest still declares the previous value. The API only allows a small set of Pod fields to be changed directly, including images, <code>activeDeadlineSeconds</code>, <code>terminationGracePeriodSeconds</code>, added tolerations, and certain changes to <code>schedulingGates</code>. Other changes usually require replacing the Pod.

Since Kubernetes 1.35, CPU and memory can also be adjusted through the <code>/resize</code> subresource, subject to cluster support and its limits. If the Pod belongs to a [Deployment](/en/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/), change <code>spec.template</code> on the controller so it manages the replacement. <code>kubectl patch</code> changes specific fields:

~~~bash
kubectl patch deployment api --type=merge -p '{"spec":{"replicas":3}}'
kubectl rollout status deployment/api
~~~

After any change, inspect actual state with <code>get</code>, <code>describe</code>, or <code>rollout status</code>. A command that returns without an error does not prove that Pods are ready. Check the context and namespace before changing resources with <code>kubectl config current-context</code> and <code>-n</code>.
