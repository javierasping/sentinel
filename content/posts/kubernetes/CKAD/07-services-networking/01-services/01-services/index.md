---
title: "Services en Kubernetes"
description: "Cómo dar una dirección estable a un conjunto de Pods y comprobar sus destinos."
tags: [Kubernetes, CKAD, Services, Networking]
date: 2026-12-13T00:00:00+01:00
weight: 10
aliases:
  - /posts/kubernetes/ckad/02-core-concepts/14-services/14-services/
  - /posts/kubernetes/ckad/02-core-concepts/15-services-clusterip/15-services-clusterip/
  - /posts/kubernetes/ckad/02-core-concepts/16-solucion-lab-services/16-solucion-lab-services/
draft: true
---

Los Pods pueden sustituirse y recibir otra dirección IP. Un **Service** ofrece un punto de acceso estable y selecciona los Pods que recibirán las conexiones. Normalmente esa selección se hace con labels, de modo que podemos reemplazar Pods sin cambiar el nombre al que se conecta la aplicación cliente.

## Conectar un Service con sus Pods

Este ejemplo declara un Deployment y un Service. El selector usa la misma label que la plantilla del Deployment:

~~~yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 2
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
          ports:
            - name: http
              containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: web
spec:
  type: ClusterIP
  selector:
    app: web
  ports:
    - name: http
      port: 8080
      targetPort: http
~~~

El Service escucha en el puerto 8080 y reenvía al puerto llamado http en cada Pod. port es el puerto del Service y targetPort es el del contenedor. Si omitimos targetPort, toma el mismo valor que port. Los nombres de puerto ayudan a mantener la relación aunque cambie el número del puerto del contenedor.

ClusterIP es el tipo predeterminado y se utiliza dentro del clúster. NodePort también publica un puerto en cada nodo. LoadBalancer solicita integración con un balanceador externo si la plataforma la proporciona. ExternalName crea una respuesta DNS CNAME para un nombre externo. No selecciona Pods ni crea un proxy.

En un Service de tipo `NodePort`, el campo `nodePort` publica un puerto en cada nodo. El tráfico llega al `port` del Service y desde allí al `targetPort` del Pod. Si omitimos `nodePort`, Kubernetes puede asignar uno dentro del rango configurado por el clúster:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: web-public
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: http
      nodePort: 30080
~~~

El rango válido de `nodePort` se configura en el API Server y puede variar. El Service solo será accesible desde fuera si la red permite llegar a la IP del nodo y a ese puerto.

Por ejemplo, un Service ExternalName puede apuntar a una base de datos gestionada fuera del clúster:

~~~yaml
apiVersion: v1
kind: Service
metadata:
  name: reports-db
spec:
  type: ExternalName
  externalName: database.example.net
~~~

Podemos crear un Service para un Deployment con kubectl expose deployment web --port=8080 --target-port=80. Revisa el selector que genera antes de depender de él.

## DNS y diagnóstico

Dentro del mismo namespace, un cliente puede resolver web. Desde otro namespace puede usar web.testing. El nombre completo termina en .svc.cluster.local y solo resuelve dentro de la red DNS del clúster.

~~~bash
kubectl get services
kubectl get endpointslices -l kubernetes.io/service-name=web
kubectl describe service web
kubectl get pods -l app=web --show-labels
~~~

Si el Service existe pero no conecta, confirma que haya Pods listos con labels coincidentes, que targetPort sea el correcto y que existan EndpointSlices. Un selector vacío o una label distinta deja al Service sin destinos. NetworkPolicies también pueden bloquear una conexión aunque el Service esté bien configurado. La [documentación de Services](https://kubernetes.io/docs/concepts/services-networking/service/) explica los tipos y cómo se descubren por DNS.
