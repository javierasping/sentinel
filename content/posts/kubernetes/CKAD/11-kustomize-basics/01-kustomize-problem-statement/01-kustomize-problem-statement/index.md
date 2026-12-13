---
title: "Introducción a Kustomize"
date: 2026-11-18T00:00:00+01:00
description: "Personaliza manifiestos YAML para distintos entornos con Kustomize sin convertirlos en plantillas."
tags: [Kubernetes, CKAD, Kustomize, Configuración]
weight: 10
aliases:
  - /posts/kubernetes/ckad/11-kustomize-basics/02-kustomize-vs-helm/02-kustomize-vs-helm/
  - /posts/kubernetes/ckad/11-kustomize-basics/03-installation-setup/03-installation-setup/
  - /posts/kubernetes/ckad/11-kustomize-basics/04-kustomization-file/04-kustomization-file/
  - /posts/kubernetes/ckad/11-kustomize-basics/05-kustomize-output/05-kustomize-output/
  - /posts/kubernetes/ckad/11-kustomize-basics/06-api-version-kind/06-api-version-kind/
draft: true
---

Cuando una aplicación tiene varias configuraciones, copiar todos sus manifiestos para desarrollo, pruebas y producción obliga a repetir en cada copia los cambios comunes. **Kustomize** permite partir de recursos YAML normales y aplicarles personalizaciones declarativas desde un archivo kustomization.yaml.

![Helm renderiza plantillas con valores. Kustomize combina manifiestos y personalizaciones, y ambas herramientas producen recursos Kubernetes.](../img/kustomize-vs-helm.es.svg)

## El archivo que reúne la configuración

Partimos de un Deployment y un Service que pertenecen a la misma aplicación:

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

El Service usa las mismas labels para localizar los Pods del Deployment:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
~~~

En el mismo directorio podemos declarar qué recursos componen la configuración:

~~~yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
~~~

El archivo kustomization.yaml no es un Deployment ni otro recurso que se envía al API Server. Le indica a Kustomize qué archivos componer y qué cambios aplicar. El manifiesto de Kubernetes, en cambio, declara apiVersion y kind del objeto de la aplicación.

![El archivo kustomization.yaml compone recursos Kubernetes y aplica cambios a la salida renderizada.](../img/kustomization-file.es.svg)

El comando kubectl kustomize ./ renderiza el directorio y muestra los manifiestos resultantes. kubectl apply -k ./ envía esos recursos al clúster seleccionado en el contexto actual. Renderizar no aplica los cambios. Antes de usar apply -k, revisa el YAML y confirma el contexto.

![Renderizar con Kustomize y aplicar los manifiestos son pasos distintos.](../img/kustomize-output.es.svg)

## Elegir una herramienta y preparar el entorno

Kustomize no introduce expresiones de plantillas en los manifiestos base. Helm sí utiliza plantillas y valores, y además gestiona releases. Kustomize resulta cómodo cuando queremos conservar YAML declarativo y expresar diferencias mediante overlays. Las dos herramientas pueden usarse juntas. La elección depende de cómo se distribuye y mantiene la aplicación.

![Kustomize puede usarse con la CLI independiente o con la versión integrada en kubectl. Para renderizar no hace falta conectarse al clúster.](../img/kustomize-installation.es.svg)

La CLI de Kustomize se instala por separado siguiendo la [guía oficial](https://kubectl.docs.kubernetes.io/installation/kustomize/). kubectl incluye una versión de Kustomize, que puede ser distinta de la instalada como ejecutable independiente. kubectl version y kustomize version permiten identificar las herramientas disponibles.

Los manifiestos normales se declaran con apiVersion y kind. La configuración de Kustomize tiene su propia versión y usa kind Kustomization:

![La cabecera de Kustomization describe el proceso de build y no se convierte en un recurso de Kubernetes.](../img/kustomize-api-version-kind.es.svg)

Si aplicamos la misma organización a varios entornos, conviene extraer los recursos compartidos a una base y expresar las diferencias mediante overlays. En [Bases y Overlays](/posts/kubernetes/ckad/11-kustomize-basics/16-overlays/16-overlays/) veremos cómo estructurarlos.
