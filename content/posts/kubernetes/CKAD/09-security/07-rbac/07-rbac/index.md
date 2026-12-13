---
title: "Autorización y RBAC en Kubernetes"
description: "Concede permisos concretos a usuarios y ServiceAccounts con Roles y bindings."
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

Después de autenticar una petición, Kubernetes comprueba si esa identidad puede realizar la acción. Con **RBAC** expresamos permisos como combinación de recursos y verbos, y los asignamos mediante bindings.

Un **Role** concede permisos dentro de un namespace. Un **ClusterRole** describe permisos de ámbito de clúster o un conjunto reutilizable de permisos para recursos namespaced. Un **RoleBinding** aplica un Role en un namespace. También puede enlazar un ClusterRole, aunque el permiso sigue limitado a ese namespace. Un **ClusterRoleBinding** aplica un ClusterRole en todo el clúster.

## Permitir lectura de Pods en un namespace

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

El grupo vacío identifica la API core. Usa solo los verbos que necesita la aplicación. Evita conceder `*` o enlazar permisos de clúster cuando basta con un namespace. Para subrecursos, especifica su nombre, por ejemplo `pods/log`.

Si la aplicación solo necesita consultar un ConfigMap concreto, `resourceNames` puede limitar la regla a ese objeto:

~~~yaml
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    resourceNames: ["app-settings"]
    verbs: ["get", "update"]
~~~

No permite limitar las peticiones `create` ni `deletecollection` por nombre. Para autorizar `list` o `watch` sobre un nombre, el cliente debe enviar un selector `metadata.name`, por ejemplo `kubectl get configmaps --field-selector=metadata.name=app-settings`.

## Compartir una regla entre namespaces

Podemos reutilizar un ClusterRole y vincularlo a una ServiceAccount en todo el clúster:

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

Este binding permite leer Pods en cualquier namespace, así que úsalo solo si ese alcance es necesario. Si queremos reutilizar las mismas reglas pero limitar su alcance, enlaza el ClusterRole mediante un RoleBinding creado en cada namespace.

## Comprobar el permiso efectivo

~~~bash
kubectl auth can-i list pods -n testing --as=system:serviceaccount:testing:report-reader
kubectl auth can-i create deployments -n testing --as=system:serviceaccount:testing:report-reader
kubectl describe rolebinding report-reader -n testing
~~~

La opción `--as` comprueba esa identidad, pero el usuario que ejecuta la consulta debe tener permiso para impersonarla. RBAC acumula los permisos concedidos y no tiene una regla de denegación que anule otra concesión. Si una acción falla, confirma la identidad, el namespace, el binding, el recurso, el apiGroup y el verbo. El error `forbidden` suele indicar un problema de autorización, no un fallo de la ServiceAccount.

La [documentación oficial de RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) explica los cuatro recursos y sus alcances.
