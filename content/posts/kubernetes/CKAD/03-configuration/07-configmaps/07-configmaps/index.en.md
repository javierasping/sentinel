---
title: "ConfigMaps: configuring applications without changing their images"
description: "Separate application configuration from its image with ConfigMaps."
tags: [Kubernetes, CKAD, ConfigMaps]
date: 2026-10-28T00:00:00+02:00
weight: 40
aliases:
  - /posts/kubernetes/ckad/03-configuration/07-solucion-lab-configmaps/07-solucion-lab-configmaps/
draft: true
---

The same image may need a different log level in development and production. Rebuilding it whenever the configuration changes mixes those settings with application code. A **ConfigMap** stores non-confidential configuration data and lets us pass it to a container as environment variables or files.

## Create and consume configuration

We can generate a ConfigMap from a literal and a file:

~~~bash
kubectl create configmap app-settings --from-literal=LOG_LEVEL=debug --from-file=app.conf
kubectl get configmap app-settings -o yaml
~~~

We can also describe its data in a manifest:

~~~yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-settings
data:
  LOG_LEVEL: "info"
  app.conf: |
    server.port=8080
    feature.enabled=true
~~~

The Pod can read one key as an environment variable and mount the contents at a path:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
spec:
  containers:
    - name: app
      image: example/app:1.0
      env:
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: app-settings
              key: LOG_LEVEL
      volumeMounts:
        - name: settings
          mountPath: /etc/app
          readOnly: true
  volumes:
    - name: settings
      configMap:
        name: app-settings
~~~

The `app.conf` file appears at `/etc/app/app.conf`. The `LOG_LEVEL` variable comes from a specific key. If the application needs to import several valid keys as environment variables, we can use `envFrom`:

~~~yaml
containers:
  - name: app
    envFrom:
      - configMapRef:
          name: app-settings
~~~

Mounting is usually more appropriate for file data.

## What happens when it changes

An environment variable is set when the process starts. Updating the ConfigMap does not automatically change the existing process. We need to recreate its Pods, for example by changing a Deployment template.

Kubernetes eventually propagates changes to files mounted from a ConfigMap, but the application must read them again. A subPath mount does not receive updates. If we need Pods to restart when configuration changes, we can include a hash or annotation in the Deployment template.

~~~bash
kubectl describe configmap app-settings
kubectl exec pod/app -- printenv LOG_LEVEL
kubectl describe pod app
~~~

ConfigMaps are not designed for secrets. Passwords, tokens, and private keys belong in [Secrets](/en/posts/kubernetes/ckad/03-configuration/08-secrets/08-secrets/). ConfigMaps also have a size limit, so do not use one to distribute large files. The [official ConfigMap documentation](https://kubernetes.io/docs/concepts/configuration/configmap/) explains its limits and consumption methods.
