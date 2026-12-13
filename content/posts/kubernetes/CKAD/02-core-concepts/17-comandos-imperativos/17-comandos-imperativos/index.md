---
title: "Kubectl: gestión de recursos en Kubernetes"
description: "Comandos para crear, inspeccionar, generar, actualizar y aplicar recursos durante el trabajo con Kubernetes."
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

<code>kubectl</code> consulta la API de Kubernetes. Algunos comandos crean o modifican recursos directamente, mientras que los manifiestos declarativos describen el estado deseado. Saber trabajar de las dos formas ayuda a resolver una tarea rápida y a revisar o repetir una configuración.

## Crear y generar una plantilla

Usa <code>kubectl run</code> para crear un Pod y <code>kubectl create deployment</code> para crear un Deployment:

~~~bash
kubectl run web --image=nginx:1.27
kubectl create deployment api --image=nginx:1.27 --replicas=2
kubectl expose deployment api --port=80 --target-port=80
~~~

Podemos generar YAML sin crear el recurso:

~~~bash
kubectl create deployment api --image=nginx:1.27 --dry-run=client -o yaml > api.yaml
kubectl run web --image=nginx:1.27 --dry-run=client -o yaml
~~~

La salida sirve como punto de partida. Revísala antes de aplicarla, porque los campos dependen del comando y de la versión de kubectl. Para aplicar cambios guardados en archivos:

~~~bash
kubectl diff -f api.yaml
kubectl apply -f api.yaml
kubectl get deployment api
kubectl delete -f api.yaml
~~~

## Consultar y modificar

~~~bash
kubectl get pods -o wide
kubectl get pods -o name
kubectl get pod web -o yaml
kubectl get pods -o custom-columns="NAME:.metadata.name,IMAGE:.spec.containers[0].image"
kubectl explain deployment.spec.template.spec
~~~

<code>kubectl edit</code> modifica el objeto actual. Ese cambio puede perderse si el manifiesto todavía declara el valor anterior. La API solo permite modificar directamente algunos campos de un Pod, como las imágenes, <code>activeDeadlineSeconds</code>, <code>terminationGracePeriodSeconds</code>, añadir tolerations y ciertos cambios en <code>schedulingGates</code>. El resto suele requerir crear un Pod de reemplazo.

Desde Kubernetes 1.35, CPU y memoria también pueden ajustarse mediante el subrecurso <code>/resize</code>, siempre que el clúster lo admita y dentro de sus límites. Si el Pod pertenece a un [Deployment](/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/), cambia <code>spec.template</code> en el controlador para que gestione el reemplazo. <code>kubectl patch</code> sirve para cambiar campos concretos:

~~~bash
kubectl patch deployment api --type=merge -p '{"spec":{"replicas":3}}'
kubectl rollout status deployment/api
~~~

Después de cualquier cambio, comprueba el estado real con <code>get</code>, <code>describe</code> o <code>rollout status</code>. Un comando sin error no demuestra que los Pods estén listos. Antes de modificar recursos, revisa el contexto y namespace con <code>kubectl config current-context</code> y <code>-n</code>.
