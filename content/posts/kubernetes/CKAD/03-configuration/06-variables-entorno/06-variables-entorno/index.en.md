---
title: "Environment Variables in Kubernetes"
description: "Configure processes with env, envFrom, references to other resources, and the Downward API."
tags: [Kubernetes, CKAD, Configuration, Environment Variables]
date: 2026-10-28T00:00:00+02:00
weight: 30
draft: true
---

Applications often receive part of their configuration through environment variables. Kubernetes lets us declare them in a container, read them from a ConfigMap or Secret, and expose selected Pod data through the Downward API.

## Direct and shared values

Use <code>env</code> for a simple value:

~~~yaml
env:
  - name: LOG_LEVEL
    value: "info"
~~~

When several keys come from a ConfigMap, <code>envFrom</code> imports them as variables:

~~~yaml
envFrom:
  - configMapRef:
      name: app-settings
~~~

We can also select one key or read it from a Secret:

~~~yaml
env:
  - name: FEATURE_MODE
    valueFrom:
      configMapKeyRef:
        name: app-settings
        key: mode
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: database
        key: password
~~~

This lets us vary settings between environments without rebuilding the image. Do not put passwords in <code>value</code> or ConfigMaps. The [ConfigMaps](/en/posts/kubernetes/ckad/03-configuration/07-configmaps/07-configmaps/) and [Secrets](/en/posts/kubernetes/ckad/03-configuration/08-secrets/08-secrets/) articles cover these options in more detail.

## Downward API

The Downward API passes metadata or some resources assigned to the container without making the application query the API server:

~~~yaml
env:
  - name: POD_NAME
    valueFrom:
      fieldRef:
        fieldPath: metadata.name
  - name: POD_NAMESPACE
    valueFrom:
      fieldRef:
        fieldPath: metadata.namespace
~~~

This is not a Kubernetes access credential. It exposes only fields allowed in the Pod spec.

## Changes and verification

Environment variables are set when the container process starts. Changing a ConfigMap consumed as variables does not automatically update an existing process. We usually need to recreate the Pods, for example by updating a Deployment's template.

~~~bash
kubectl exec deploy/web -- printenv LOG_LEVEL
kubectl describe pod -l app=web
~~~

Avoid printing secrets into shared terminals or logs. For settings that need to change without a restart, consider mounting a ConfigMap as files and check how the application detects those changes.
