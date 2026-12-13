---
title: "Authorization and RBAC in Kubernetes"
description: "Grant specific permissions to users and ServiceAccounts with Roles and bindings."
tags: [Kubernetes, CKAD, RBAC, Authorization]
date: 2026-10-28T00:00:00+02:00
weight: 30
aliases:
  - /posts/kubernetes/ckad/09-security/06-authorization/06-authorization/
  - /posts/kubernetes/ckad/09-security/08-solucion-lab-rbac/08-solucion-lab-rbac/
  - /posts/kubernetes/ckad/09-security/09-cluster-roles/09-cluster-roles/
  - /posts/kubernetes/ckad/09-security/10-solucion-lab-cluster-roles/10-solucion-lab-cluster-roles/
draft: true
---

After a request is authenticated, Kubernetes checks whether that identity can perform the action. With **RBAC**, we express permissions as combinations of resources and verbs, then assign them through bindings.

A **Role** grants permissions within a namespace. A **ClusterRole** describes cluster-scoped permissions or a reusable set of permissions for namespaced resources. A **RoleBinding** applies a Role in one namespace. It can also bind a ClusterRole, while keeping the permission limited to that namespace. A **ClusterRoleBinding** applies a ClusterRole across the cluster.

## Allowing Pod reads in one namespace

~~~yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: testing
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: report-reader
  namespace: testing
subjects:
  - kind: ServiceAccount
    name: report-reader
    namespace: testing
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: pod-reader
~~~

An empty group identifies the core API. Use only the verbs the application needs. Avoid granting `*` or binding cluster-wide permissions when one namespace is enough. For subresources, specify their name, for example `pods/log`.

If an application only needs to access one ConfigMap, `resourceNames` can limit the rule to that object:

~~~yaml
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["app-settings"]
    verbs: ["get", "update"]
~~~

This cannot restrict top-level `create` or `deletecollection` requests by name. To authorize `list` or `watch` for a named object, the client must send a `metadata.name` field selector, for example `kubectl get configmaps --field-selector=metadata.name=app-settings`.

## Reusing a rule across namespaces

We can reuse a ClusterRole and bind it to a ServiceAccount across the cluster:

~~~yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: pods-observer
rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: report-reader-all-namespaces
subjects:
  - kind: ServiceAccount
    name: report-reader
    namespace: testing
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: pods-observer
~~~

This binding allows Pod reads in every namespace, so use it only if that scope is required. If we want to reuse the same rules but limit their scope, bind the ClusterRole through a RoleBinding created in each namespace.

## Checking the effective permission

~~~bash
kubectl auth can-i list pods -n testing --as=system:serviceaccount:testing:report-reader
kubectl auth can-i create deployments -n testing --as=system:serviceaccount:testing:report-reader
kubectl describe rolebinding report-reader -n testing
~~~

The `--as` option checks that identity, but the user running the query must be allowed to impersonate it. RBAC grants are additive. There is no deny rule that overrides another grant. If an action fails, check the identity, namespace, binding, resource, apiGroup, and verb. A `forbidden` error usually points to an authorization issue, not a ServiceAccount failure.

The [official RBAC documentation](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) explains the four resources and their scopes.
