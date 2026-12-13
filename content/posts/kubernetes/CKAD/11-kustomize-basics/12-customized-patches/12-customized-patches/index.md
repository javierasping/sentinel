---
title: "Patches en Kustomize"
date: 2026-11-21T00:00:00+01:00
description: "Selecciona recursos y modifica campos concretos con patches JSON o Strategic Merge."
tags: [Kubernetes, CKAD, Kustomize, Patches, Configuración]
weight: 40
aliases:
  - /posts/kubernetes/ckad/11-kustomize-basics/13-patch-types/13-patch-types/
  - /posts/kubernetes/ckad/11-kustomize-basics/14-patching-dictionaries/14-patching-dictionaries/
  - /posts/kubernetes/ckad/11-kustomize-basics/15-patching-lists/15-patching-lists/
draft: true
---

Una transformación común afecta de forma amplia a los recursos de una configuración. Un **patch** sirve para ajustar campos concretos de los objetos seleccionados. Por ejemplo, podemos cambiar las réplicas en producción o añadir una variable a un contenedor.

![Un patch selecciona recursos y modifica campos concretos mediante JSON Patch o Strategic Merge.](../img/customized-patches.es.svg)

## Elegir el recurso y el campo

Partimos de un Deployment que queremos escalar en un overlay:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
~~~

La Kustomization puede seleccionar ese objeto y sustituir replicas:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: web
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 3
~~~

El patch anterior usa operaciones JSON Patch, estandarizadas por [RFC 6902](https://datatracker.ietf.org/doc/html/rfc6902). add añade un valor, remove lo elimina y replace cambia uno existente. Las rutas siguen JSON Pointer. Por ejemplo, /spec/replicas identifica el campo replicas dentro de spec. Las listas usan posiciones numéricas. Para añadir al final se usa /-. Por eso un patch basado en índices puede volverse frágil si cambia el orden de los elementos.

![Las operaciones de JSON Patch usan rutas y valores. La ruta puede apuntar a una clave o a una posición de una lista.](../img/patch-types.es.svg)

## Strategic Merge para fragmentos de manifiesto

También podemos guardar el cambio como un fragmento de recurso:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3
~~~

Y referenciar el archivo:

~~~yaml
patches:
  - path: replicas.yaml
~~~

Strategic Merge combina los campos indicados con el recurso coincidente. En listas donde el esquema de Kubernetes define una clave de combinación, como los contenedores identificados por name, el patch puede cambiar o añadir un elemento sin reemplazar toda la lista. No todas las listas tienen la misma estrategia, así que revisa el YAML final.

![Un fragmento Strategic Merge actualiza un diccionario de labels sin alterar el selector del Deployment.](../img/patching-dictionaries.es.svg)

![JSON Patch puede referirse a la posición de un elemento. Strategic Merge puede identificar contenedores por nombre cuando el esquema lo permite.](../img/patching-lists.es.svg)

Kustomize permite declarar estas formas dentro del campo patches, con contenido inline o en archivos. Algunas versiones todavía reconocen los campos patchesStrategicMerge y patchesJson6902, pero están obsoletos. En configuraciones nuevas, usa patches. La [referencia de tipos de Kustomize](https://github.com/kubernetes-sigs/kustomize/blob/master/api/types/kustomization.go) documenta esa migración.

## Renderizar antes de aplicar

~~~bash
kubectl kustomize overlays/production
kubectl apply -k overlays/production
~~~

Compara el objeto renderizado con el recurso original. Confirma que el target coincide y que ningún selector o lista importante se ha sustituido por error. Renderizar no cambia el clúster. Aplicar los manifiestos sí modifica el clúster seleccionado por el contexto actual.
