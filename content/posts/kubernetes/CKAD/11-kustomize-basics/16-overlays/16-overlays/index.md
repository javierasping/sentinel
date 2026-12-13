---
title: "Bases y Overlays en Kustomize"
date: 2026-11-21T00:00:00+01:00
description: "Reutiliza recursos compartidos y personaliza cada entorno con overlays y componentes."
tags: [Kubernetes, CKAD, Kustomize, Overlays, Configuración]
weight: 20
aliases:
  - /posts/kubernetes/ckad/11-kustomize-basics/07-managing-directories/07-managing-directories/
  - /posts/kubernetes/ckad/11-kustomize-basics/08-managing-directories-demo/08-managing-directories-demo/
  - /posts/kubernetes/ckad/11-kustomize-basics/17-components/17-components/
draft: true
---

Una **base** reúne los recursos y valores que comparten varios despliegues. Un **overlay** parte de esa base y declara las diferencias de un entorno, por ejemplo el número de réplicas, una imagen o un recurso adicional. Así mantenemos una sola definición común y vemos con claridad qué cambia entre desarrollo y producción.

![Una base común alimenta overlays independientes. Cada entorno renderiza su propia configuración.](../img/overlays.es.svg)

## Compartir recursos y declarar diferencias

Una organización sencilla separa la base de las variantes:

~~~text
k8s/
├── base/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── dev/kustomization.yaml
    └── production/kustomization.yaml
~~~

Cada directorio con una Kustomization puede enumerar otros manifiestos o subdirectorios que también tengan su archivo kustomization.yaml. La base incluye los recursos compartidos:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
~~~

Un overlay referencia la base mediante resources y aplica solo lo que varía:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: web
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
      spec:
        replicas: 3
~~~

El nombre del recurso del patch debe coincidir con el nombre que tiene al seleccionarlo. Kustomize transforma referencias conocidas cuando aplica prefijos o sufijos, pero conviene construir y revisar cada overlay para confirmar el resultado.

![Una estructura por componentes permite que una Kustomization raíz reúna servicios de API, caché y base de datos.](../img/managing-directories.es.svg)

![Una variante de despliegue puede añadir recursos propios además de modificar los que comparte con la base.](../img/managing-directories-demo.es.svg)

Los overlays pueden añadir un recurso completo que solo necesita una variante, como un Deployment de monitorización en producción. También pueden organizarse por función y combinar varios directorios, siempre que las rutas sean relativas al archivo que las declara.

## Componentes opcionales

Un **Component** agrupa una personalización que puede reutilizarse en distintos overlays. Por ejemplo, podemos añadir un contenedor auxiliar a varios Deployments sin repetir el patch. La imagen BusyBox del fragmento solo mantiene el contenedor en ejecución para mostrar la composición. Reemplázala por la imagen y el proceso que necesite tu aplicación.

![Un Component permite activar una personalización compartida solo en los overlays que la necesitan.](../img/components.es.svg)

~~~yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      name: web
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: web
      spec:
        template:
          spec:
            containers:
              - name: metrics
                image: busybox:1.36
                command: ["sh", "-c", "while true; do sleep 3600; done"]
~~~

El overlay añade el componente con la ruta relativa:

~~~yaml
components:
  - ../../components/metrics
~~~

Los Components pueden agrupar recursos, generadores, transformaciones o patches. La configuración exacta depende de lo que queramos activar. Su API usa kind Component y apiVersion kustomize.config.k8s.io/v1alpha1, así que confirma que la versión de Kustomize disponible lo admite.

Construye cada variante antes de aplicarla:

~~~bash
kubectl kustomize k8s/overlays/dev
kubectl kustomize k8s/overlays/production
kubectl apply -k k8s/overlays/dev
~~~

El último comando modifica el clúster seleccionado por el contexto actual. Comprueba el YAML renderizado y el contexto antes de aplicarlo. La [guía de Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) cubre composición, patches y transformaciones.
