---
title: "Docker, containerd y los runtimes de contenedores"
description: "Qué papel tienen las imágenes, los runtimes y las interfaces CRI y OCI en Kubernetes."
tags: [Kubernetes, CKAD, Docker, containerd, CRI, OCI]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/03-aclaracion-docker-deprecation/03-aclaracion-docker-deprecation/
draft: true
---

Al empezar con Kubernetes es fácil pensar que Docker es quien pone en marcha los contenedores del clúster. Para aclararlo, conviene distinguir la herramienta con la que construimos una imagen, el formato de esa imagen y el runtime que ejecuta los contenedores en un nodo.

## Imágenes y runtimes

Una imagen empaqueta el sistema de archivos y los metadatos necesarios para iniciar un proceso. Un contenedor es una instancia de esa imagen en ejecución. Docker puede construir y probar imágenes. En los nodos, Kubernetes necesita un runtime que permita a kubelet administrar los contenedores.

La **Container Runtime Interface (CRI)** es la interfaz que usa kubelet para comunicarse con un runtime. **OCI** define formatos abiertos para imágenes y ejecución. `containerd` y CRI-O pueden funcionar como runtimes CRI. Docker Engine no implementa CRI directamente, aunque un adaptador externo como `cri-dockerd` permite utilizarlo como runtime.

## Qué cambió con dockershim

Antes, Kubernetes incluía `dockershim`, un adaptador entre kubelet y Docker Engine. Kubernetes lo declaró obsoleto en la versión 1.20 y lo retiró en la 1.24. Esto cambió la integración de los runtimes en los nodos, pero no eliminó Docker ni hizo incompatibles las imágenes creadas con Docker. Estas suelen seguir formatos OCI que los runtimes compatibles pueden ejecutar.

Una imagen que solo existe en el almacén local de Docker tampoco aparece automáticamente en cada nodo del clúster. En un flujo habitual la publicamos en un registry y referenciamos esa dirección desde el Pod:

~~~bash
docker build -t registry.example.com/equipo/web:1.0 .
docker run --rm -p 8080:80 registry.example.com/equipo/web:1.0
docker push registry.example.com/equipo/web:1.0
~~~

El registry del ejemplo es ficticio. En clústeres locales hay mecanismos propios para cargar la imagen en los nodos, pero ese flujo depende de la herramienta utilizada.

## Qué herramienta usar

| Tarea | Herramienta habitual |
| --- | --- |
| Construir y probar imágenes | `docker build`, `docker run` |
| Crear e inspeccionar recursos Kubernetes | `kubectl` |
| Consultar un runtime que expone CRI | `crictl` |
| Usar comandos similares a Docker con containerd | `nerdctl` |
| Depurar containerd a bajo nivel | `ctr` |

En el trabajo normal con aplicaciones, `kubectl` suele bastar para observar los Pods. Si la imagen no se descarga, revisa su referencia, el acceso al registry y los eventos:

~~~bash
kubectl describe pod mi-app
kubectl get events --sort-by=.metadata.creationTimestamp
~~~

`ImagePullBackOff` indica que la descarga está fallando y Kubernetes está reintentando. El motivo concreto puede ser un tag inexistente, credenciales incorrectas o un problema de conectividad.

Docker sigue siendo útil para crear imágenes. Kubernetes necesita un runtime conectado mediante CRI. La retirada de `dockershim` afectó a esa integración, pero no al formato de las imágenes ni al uso de Docker durante el desarrollo.

## Fuentes

- [Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Container Runtime Interface](https://kubernetes.io/docs/concepts/architecture/cri/)
- [Dockershim removal FAQ](https://kubernetes.io/blog/2022/02/17/dockershim-faq/)
- [Open Container Initiative](https://opencontainers.org/)
