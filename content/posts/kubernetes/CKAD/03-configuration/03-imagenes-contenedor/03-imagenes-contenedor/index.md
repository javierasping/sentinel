---
title: "Imágenes de contenedores"
description: "Cómo construir una imagen, publicarla en un registry y controlar cómo Kubernetes la descarga."
tags: [Kubernetes, CKAD, Docker, Imágenes]
date: 2026-10-28T00:00:00+02:00
weight: 10
draft: true
---

Una imagen empaqueta una aplicación y lo que necesita para arrancar. Kubernetes no la construye. El Pod indica qué referencia descargar y un runtime ejecuta el contenedor. Por eso debemos distinguir el registry, el nombre, el tag y las credenciales de acceso.

## Construir y publicar una imagen

Un Dockerfile describe las instrucciones de construcción:

~~~dockerfile
FROM nginx:1.27
COPY site/ /usr/share/nginx/html/
~~~

Con una herramienta compatible con Docker construimos una etiqueta local:

~~~bash
docker build -t registry.example.com/web:1.0 .
docker run --rm -p 8080:80 registry.example.com/web:1.0
docker push registry.example.com/web:1.0
~~~

El punto final es el contexto de construcción. El registry del ejemplo es ficticio. Sustitúyelo por uno al que tengas acceso. Para que un nodo descargue la imagen, la subimos a una fuente a la que pueda llegar el clúster. La [documentación de imágenes de Kubernetes](https://kubernetes.io/docs/concepts/containers/images/) describe las referencias y credenciales.

## Tags, digest y políticas de descarga

Un tag como 1.0 puede apuntar a otra imagen más adelante. Un digest identifica el contenido de una imagen y evita que una etiqueta móvil cambie silenciosamente el artefacto desplegado. Para una versión reproducible, utiliza tags que controles o fija el digest.

Si no declaras imagePullPolicy, Kubernetes la determina al crear el objeto. Una imagen con el tag latest o sin tag suele recibir Always. Con otro tag suele usar IfNotPresent. Kubernetes no vuelve a calcular ese valor por defecto si después cambia la referencia de la imagen. Always consulta el registry al iniciar, aunque se puedan reutilizar las capas locales. IfNotPresent usa una imagen local si está disponible, mientras que Never no intenta descargarla.

Un registry privado necesita credenciales. Crea un Secret de tipo docker-registry en el mismo namespace y referencia su nombre en el Pod:

~~~yaml
spec:
  imagePullSecrets:
    - name: registry-login
  containers:
    - name: web
      image: registry.example.com/web:1.0
~~~

No incluyas contraseñas en el Dockerfile ni en un manifiesto público. El artículo de [Secrets](/posts/kubernetes/ckad/03-configuration/08-secrets/08-secrets/) explica cómo se crean y protegen estos datos.

Si aparece ImagePullBackOff, revisa nombre, tag o digest, credenciales, conectividad y eventos:

~~~bash
kubectl describe pod web
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

La política de descarga no corrige credenciales incorrectas ni una referencia que no existe.
