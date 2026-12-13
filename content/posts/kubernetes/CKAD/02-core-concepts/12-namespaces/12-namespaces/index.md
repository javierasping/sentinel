---
title: "Namespaces en Kubernetes"
description: "Cómo agrupar recursos del clúster en espacios de nombres y cambiar el contexto de kubectl."
tags: [Kubernetes, CKAD, Namespaces]
date: 2026-10-28T00:00:00+02:00
weight: 60
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/13-solucion-lab-namespaces/13-solucion-lab-namespaces/
draft: true
---

Un **Namespace** es una división lógica dentro del clúster. Permite que varios equipos o entornos utilicen nombres iguales sin mezclar sus recursos. No crea otro clúster y tampoco debe tratarse como una barrera de seguridad por sí sola.

## Consultar y crear recursos en un Namespace

Algunos Namespaces iniciales suelen ser <code>default</code>, <code>kube-system</code>, <code>kube-public</code> y <code>kube-node-lease</code>. Para inspeccionarlos:

~~~bash
kubectl get namespaces
kubectl get pods -n kube-system
kubectl get all -n default
~~~

El comando <code>get all</code> no significa literalmente todos los tipos de recursos. Muestra un conjunto habitual de workloads y Services. Para consultar recursos namespaced concretos, indica el nombre del recurso.

Creamos un espacio y un Pod:

~~~bash
kubectl create namespace pruebas
kubectl run web --image=nginx:1.27 -n pruebas
kubectl get pods -n pruebas
~~~

También podemos escribir <code>metadata.namespace: pruebas</code> en un manifiesto. Si no especificamos un Namespace, Kubernetes utiliza el namespace asociado al contexto actual. Normalmente es <code>default</code>.

Para no repetir <code>-n</code>, podemos fijar una preferencia en el contexto:

~~~bash
kubectl config set-context --current --namespace=pruebas
kubectl config view --minify
~~~

Ese cambio afecta a los comandos futuros que usan ese contexto. Antes de aplicar o borrar recursos, conviene revisar el contexto y namespace activos:

~~~bash
kubectl config current-context
kubectl get pods
~~~

## Alcance y comunicación

Pods, Deployments, ConfigMaps y Services son recursos namespaced. Nodes y PersistentVolumes son ejemplos de recursos de ámbito de clúster. Podemos comprobar el alcance con <code>kubectl api-resources</code>.

Los Namespaces organizan nombres y pueden ser usados por cuotas y políticas de acceso, pero los recursos de un namespace no quedan aislados automáticamente del tráfico de red ni de los permisos de otros usuarios. Para esos límites hacen falta otros mecanismos, como RBAC y NetworkPolicies.

Un Service tiene DNS dentro del clúster. Desde otro namespace se puede consultar como <code>servicio.namespace</code> o con el nombre completo <code>servicio.namespace.svc.cluster.local</code>. Esa dirección no sustituye la configuración de red. El tráfico también debe estar permitido y el Service debe tener endpoints.
