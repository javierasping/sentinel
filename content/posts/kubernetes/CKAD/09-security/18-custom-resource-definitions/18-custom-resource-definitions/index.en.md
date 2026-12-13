---
title: "CRDs, Custom Controllers, and Operators"
description: "How to extend the Kubernetes API and add behavior to custom resources."
tags: [Kubernetes, CKAD, CRD, Operators]
date: 2026-10-28T00:00:00+02:00
weight: 70
aliases:
  - /posts/kubernetes/ckad/09-security/19-custom-controllers/19-custom-controllers/
  - /posts/kubernetes/ckad/09-security/20-operator-framework/20-operator-framework/
draft: true
---

Kubernetes lets us extend its API with a **CustomResourceDefinition (CRD)**. The CRD registers a new object type that we can create with manifests, much like a Deployment. Registering the type does not by itself implement application behavior.

This definition creates a namespaced Widget resource with a replicas property:

~~~yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: widgets.example.com
spec:
  group: example.com
  scope: Namespaced
  names:
    plural: widgets
    singular: widget
    kind: Widget
  versions:
    - name: v1
      served: true
      storage: true
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                replicas:
                  type: integer
~~~

Once registered, the API server can accept a Custom Resource:

~~~yaml
apiVersion: example.com/v1
kind: Widget
metadata:
  name: sample
spec:
  replicas: 2
~~~

## The controller provides behavior

A **controller** watches resources and compares actual state with desired state. The CRD describes the object's shape. The controller contains the logic that responds to it, such as creating dependent resources and updating them when the specification changes.

An **Operator** combines a custom API with a controller that encodes operational knowledge about an application. It can install, scale, upgrade, or recover the application. An Operator is not a different resource type and does not automatically guarantee high availability.

In a cluster without a controller, the Widget object may be stored, but nothing will perform the action requested by replicas. Inspect existing extensions with:

~~~bash
kubectl get crd
kubectl api-resources --api-group=example.com
kubectl get widgets
~~~

For CKAD application work, we need to recognize and use these resources. Building a complete Operator belongs to a different scope.
