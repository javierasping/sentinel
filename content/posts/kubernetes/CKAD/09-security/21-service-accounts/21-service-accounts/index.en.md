---
title: "ServiceAccounts in Kubernetes"
description: "Assign an identity to a Pod when an application needs to access the API."
tags: [Kubernetes, CKAD, ServiceAccounts, Security]
date: 2026-12-13T00:00:00+01:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/03-configuration/15-service-accounts/15-service-accounts/
draft: true
---

A **ServiceAccount** represents an application's identity within a namespace. It is different from the human identity used by kubectl. If a Pod needs to query the API, assign it an account and authorize only the required actions with RBAC.

Every namespace has a default ServiceAccount, but that does not mean every application should use it. Create a dedicated account and select it in the Pod:

~~~yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: report-reader
---
apiVersion: v1
kind: Pod
metadata:
  name: report
spec:
  serviceAccountName: report-reader
  containers:
    - name: app
      image: example/report:1.0
~~~

Kubernetes manages short-lived tokens projected into Pods when needed. Do not create permanent token Secrets for an application if the cluster can use projected tokens. A process that does not call the API usually does not need credentials mounted:

~~~yaml
spec:
  automountServiceAccountToken: false
~~~

To let the account read a resource, bind a Role or ClusterRole according to the required scope. A ServiceAccount alone grants no permissions. Check its effective permission with kubectl auth can-i --as=system:serviceaccount:default:report-reader get pods -n default. Impersonation may itself require permission from the user running the check.

Limit the Role and token scope, avoid sharing one identity across unrelated applications, and do not print the token in logs.

The [official ServiceAccount documentation](https://kubernetes.io/docs/concepts/security/service-accounts/) explains projected tokens and Pod identity.
