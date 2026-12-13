---
title: "Volúmenes en Kubernetes"
description: "Cómo dar almacenamiento a los contenedores y distinguir datos efímeros de persistentes."
tags: [Kubernetes, CKAD, Volumes, Storage]
date: 2026-10-28T00:00:00+02:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/08-state-persistence/01-introduction-to-docker-storage/01-introduction-to-docker-storage/
  - /posts/kubernetes/ckad/08-state-persistence/02-storage-in-docker/02-storage-in-docker/
draft: true
---

El sistema de archivos escribible de un contenedor pertenece a esa instancia. Si el contenedor se reemplaza, sus cambios pueden perderse. Un volumen añade almacenamiento al Pod y lo monta en la ruta que necesita cada contenedor.

## Compartir datos temporales

`emptyDir` crea un directorio nuevo cuando el Pod se asigna a un nodo. Los contenedores del mismo Pod pueden montar ese directorio:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: scratch-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo listo > /work/status.txt; sleep 3600"]
      volumeMounts:
        - name: work
          mountPath: /work
  volumes:
    - name: work
      emptyDir:
        sizeLimit: 256Mi
~~~

`volumes` declara el volumen del Pod y `volumeMounts` indica dónde lo ve el contenedor. Podemos consultar el archivo sin entrar al nodo:

~~~bash
kubectl apply -f scratch-demo.yaml
kubectl exec pod/scratch-demo -- cat /work/status.txt
~~~

El contenido sobrevive al reinicio de un contenedor mientras el Pod siga en el mismo nodo, pero desaparece cuando se elimina el Pod. `sizeLimit` fija un límite de tamaño. No garantiza que exista espacio físico disponible.

## Montar un directorio del nodo

`hostPath` conecta una ruta concreta del nodo con el Pod:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: node-path-demo
spec:
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo node-local > /data/example.txt; sleep 3600"]
      volumeMounts:
        - name: node-data
          mountPath: /data
  volumes:
    - name: node-data
      hostPath:
        path: /var/lib/example
        type: DirectoryOrCreate
~~~

Los archivos pertenecen al nodo, no al Pod. Si este se mueve a otro nodo, puede encontrar otra carpeta. `hostPath` también expone parte del sistema de archivos del nodo al contenedor. Úsalo solo cuando el caso lo requiera y limita la ruta y los permisos.

Para conservar datos al sustituir el Pod, utiliza un [PersistentVolumeClaim](/posts/kubernetes/ckad/08-state-persistence/05-persistent-volumes/05-persistent-volumes/).

La [documentación oficial de volúmenes](https://kubernetes.io/docs/concepts/storage/volumes/) enumera los tipos disponibles y su ciclo de vida.
