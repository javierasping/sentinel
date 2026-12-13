---
title: "Secrets in Kubernetes"
description: "How to consume credentials and sensitive data without confusing encoding with encryption."
tags: [Kubernetes, CKAD, Secrets, Security]
date: 2026-10-28T00:00:00+02:00
weight: 50
aliases:
  - /posts/kubernetes/ckad/03-configuration/08-solucion-lab-secrets/08-solucion-lab-secrets/
  - /posts/kubernetes/ckad/03-configuration/09-cifrado-secrets-en-reposo/09-cifrado-secrets-en-reposo/
draft: true
---

A **Secret** separates credentials and other sensitive data from an application's main manifest. Kubernetes can expose it as environment variables or files. The resource helps organize access, but does not by itself guarantee that the value is encrypted or that only an authorized person can read it.

## Create and use a Secret

We can generate one from files:

~~~bash
kubectl create secret generic db-auth --from-file=./username --from-file=./password
kubectl describe secret db-auth
~~~

Store those files with appropriate local permissions and avoid putting real values in shell history. Another option is a manifest with stringData. The text below is a placeholder, not a password:

~~~yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-auth
type: Opaque
stringData:
  username: app
  password: REPLACE_WITH_A_SECRET
~~~

A Pod can read a specific key as an environment variable and mount the Secret as files:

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
        - name: DB_USER
          valueFrom:
            secretKeyRef:
              name: db-auth
              key: username
      volumeMounts:
        - name: credentials
          mountPath: /run/credentials
          readOnly: true
  volumes:
    - name: credentials
      secret:
        secretName: db-auth
~~~

Environment variables are set when the process starts. A volume eventually reflects updates, except when mounted with subPath. The application must read the file again. If the Secret is missing or does not contain the requested key, the Pod may fail to start correctly.

## Registries and protection

To authenticate a registry pull, create a Secret of type `kubernetes.io/dockerconfigjson` in the same namespace and reference its name from the Pod's `spec.imagePullSecrets`:

~~~yaml
spec:
  imagePullSecrets:
    - name: private-registry
~~~

Do not store the Secret's contents in a public repository.

Values under data are represented in Base64, which is encoding, not encryption. stringData accepts text, and the API Server transforms it for storage under data. Do not assume etcd encrypts Secrets automatically. Encryption at rest depends on cluster configuration. That configuration and key management belong to the cluster administrator.

Limit who can read Secrets with RBAC, avoid printing them to logs, and do not bake them into images. The [official Secret documentation](https://kubernetes.io/docs/concepts/configuration/secret/) explains their types, consumption, and limitations.
