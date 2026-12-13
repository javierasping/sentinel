---
title: "Transformaciones con Kustomize"
date: 2026-11-19T00:00:00+01:00
description: "Cambia nombres, namespaces, labels, anotaciones e imágenes y genera ConfigMaps y Secrets."
tags: [Kubernetes, CKAD, Kustomize, Transformaciones, Configuración]
weight: 30
aliases:
  - /posts/kubernetes/ckad/11-kustomize-basics/10-image-transformer/10-image-transformer/
  - /posts/kubernetes/ckad/11-kustomize-basics/11-transformers-demo/11-transformers-demo/
draft: true
---

Kustomize puede aplicar un cambio común a varios manifiestos incluidos en una configuración. En lugar de editar cada Deployment y Service, declaramos transformaciones en kustomization.yaml y revisamos el resultado renderizado.

![Kustomize aplica labels, prefijos, namespace y anotaciones a los recursos que importa.](../img/common-transformers.es.svg)

## Namespaces, nombres y metadatos

Este ejemplo agrupa un Deployment y un Service. La etiqueta se añade a los objetos, a las plantillas y a sus selectores para conservar la relación entre el Service y los Pods:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
labels:
  - pairs:
      team: platform
    includeSelectors: true
    includeTemplates: true
namePrefix: demo-
nameSuffix: -dev
namespace: development
commonAnnotations:
  managed-by: kustomize
~~~

labels reemplaza a commonLabels, que está obsoleto. Se comportan de forma distinta. commonLabels propagaba los pares a los selectores, mientras que labels no los incorpora de forma predeterminada. Si queremos conservar ese comportamiento, configuramos includeSelectors e includeTemplates de manera explícita, como en el ejemplo.

En un Deployment existente, cambiar su selector puede ser rechazado porque es inmutable. Antes de aplicar, renderiza el resultado y comprueba si el selector cambia. Si solo necesitamos añadir metadata y no cambiar la selección, podemos dejar includeSelectors en false y mantener labels de plantilla compatibles con el selector existente.

namePrefix y nameSuffix ajustan nombres y referencias de recursos que Kustomize reconoce. namespace asigna un namespace a los recursos namespaced procesados, pero no crea el objeto Namespace. commonAnnotations añade metadatos descriptivos. Las anotaciones no son selectores.

## Imágenes y datos de configuración

Podemos cambiar la referencia de una imagen sin parchear el Deployment completo:

~~~yaml
images:
  - name: nginx
    newName: registry.example.com/web
    newTag: "1.28"
~~~

Kustomize busca la imagen de origen y actualiza la imagen en los contenedores que coinciden. El nombre del contenedor no cambia.

![El transformador de imágenes modifica el registry y el tag manteniendo el nombre del contenedor.](../img/image-transformer.es.svg)

La configuración también puede generarse desde archivos. Por ejemplo, este ConfigMap recibirá un sufijo basado en su contenido:

~~~yaml
configMapGenerator:
  - name: web-settings
    files:
      - app.conf
~~~

El hash cambia cuando cambian los datos, y Kustomize actualiza referencias reconocidas al ConfigMap generado. Ese cambio en la plantilla del Pod provoca que el controlador cree Pods nuevos.

secretGenerator funciona de forma parecida para datos sensibles. Generar un Secret desde un archivo no protege el archivo original. Evita guardar contraseñas reales en el repositorio y limita el acceso a la fuente.

![Los recursos declarados en subdirectorios pueden personalizarse localmente y recibir transformaciones comunes desde la raíz.](../img/transformers-demo.es.svg)

## Revisar lo que se aplicará

~~~bash
kubectl kustomize .
kubectl apply -k .
~~~

El primer comando solo renderiza YAML. El segundo lo aplica al clúster del contexto activo. Revisa nombres, namespaces, selectores e imágenes en la salida. La [documentación de Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) detalla labels, generators e imágenes.
