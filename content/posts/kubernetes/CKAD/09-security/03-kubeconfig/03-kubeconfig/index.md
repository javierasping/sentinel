---
title: "Autenticación y KubeConfig"
description: "Cómo kubectl selecciona un clúster, unas credenciales y un contexto para enviar peticiones."
tags: [Kubernetes, CKAD, Authentication, KubeConfig]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/09-security/02-authentication/02-authentication/
  - /posts/kubernetes/ckad/09-security/04-solucion-lab-kubeconfig/04-solucion-lab-kubeconfig/
draft: true
---

Antes de autorizar una petición, el API Server necesita saber quién la envía. Kubernetes puede autenticar mediante certificados de cliente, tokens o proveedores de identidad configurados por la plataforma. Los detalles dependen del clúster y los desarrolladores normalmente reciben las credenciales ya preparadas.

kubectl guarda la configuración de acceso en un archivo **kubeconfig**. Puede contener tres elementos. El clúster incluye la dirección de la API y los certificados de confianza. El usuario guarda las credenciales. El contexto combina el usuario, el clúster y el namespace preferido. El archivo no crea usuarios de Kubernetes.

## Seleccionar un contexto

~~~bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context dev
kubectl config set-context --current --namespace=testing
kubectl config view --minify
~~~

El archivo activo suele ser ~/.kube/config. KUBECONFIG también puede señalar varios archivos. Antes de cambiar recursos, confirma el contexto y namespace para no aplicar el manifiesto al clúster equivocado.

La autenticación y la autorización son pasos distintos. Un kubeconfig que permite conectar con el API Server no implica permiso para crear Pods. Ese permiso lo determina la autorización, normalmente mediante [RBAC](/posts/kubernetes/ckad/09-security/07-rbac/07-rbac/).

## Proteger el acceso

Un kubeconfig puede contener credenciales reutilizables. No lo compartas en repositorios, capturas ni logs. Limita sus permisos locales y utiliza el mecanismo de identidad indicado por el administrador del clúster. Evita copiar certificados y tokens entre entornos.

Para comprobar una tarea sin revelar secretos, podemos preguntar a kubectl si la identidad actual puede realizar una acción:

~~~bash
kubectl auth can-i create deployments -n testing
kubectl auth can-i get secrets -n testing
~~~

Si la respuesta es no, revisa qué usuario y contexto están activos y solicita el permiso mínimo necesario. No intentes arreglar un problema de autenticación creando identidades dentro del clúster. La gestión de identidades depende del proveedor configurado.
