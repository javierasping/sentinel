---
title: "Network Policies: controlando quién puede comunicarse con quién"
description: "Controla qué Pods pueden iniciar conexiones entrantes o salientes mediante NetworkPolicies."
tags: [Kubernetes, CKAD, NetworkPolicies, Networking]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/07-services-networking/02-developing-network-policies/02-developing-network-policies/
  - /posts/kubernetes/ckad/07-services-networking/03-solucion-lab-network-policies/03-solucion-lab-network-policies/
draft: true
---

Un **NetworkPolicy** declara qué tráfico puede entrar o salir de un conjunto de Pods. Las políticas se aplican a nivel de red entre direcciones IP. No sustituyen TLS, la autenticación de la aplicación ni la autorización de la API de Kubernetes. Para que filtren tráfico, el plugin CNI del clúster debe implementar NetworkPolicies.

Una policy no cambia el tráfico de todos los Pods por defecto. Aísla los Pods que selecciona para ingreso, salida o ambos. Si varias políticas seleccionan al mismo Pod, sus permisos se suman.

## Permitir tráfico entre la API y la base de datos

Esta política permite a los Pods con label `app=api` del namespace `frontend` iniciar conexiones TCP hacia los Pods `app=database` del namespace `backend` por el puerto 5432:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-to-database
  namespace: frontend
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
    - Egress
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: backend
          podSelector:
            matchLabels:
              app: database
      ports:
        - protocol: TCP
          port: 5432
~~~

El podSelector de la policy identifica los Pods de origen. El selector dentro de to identifica el destino. Un peer que incluya podSelector y namespaceSelector combina ambos criterios con AND. Las entradas separadas en una lista from o to funcionan como alternativas. Podemos restringir un destino externo mediante ipBlock, por ejemplo una dirección o un rango CIDR. Evita usar ipBlock con direcciones de Pod si el CNI puede traducirlas de forma que no coincidan como esperas.

La regla de salida permite iniciar la conexión, pero también deben permitirla las políticas de ingreso del destino. Si una policy aísla los Pods de la base de datos para el tráfico entrante, necesitas una que permita la conexión desde la API por el puerto 5432. Si ninguna policy aísla su ingreso, ese tráfico está permitido por defecto. Son controles independientes.

Si la base de datos tiene una policy que aísla el tráfico de ingreso, podemos permitir solo la API del namespace `frontend`. El selector de namespace y el de Pod aparecen juntos en el mismo peer, así que deben cumplirse ambos:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-to-database-ingress
  namespace: backend
spec:
  podSelector:
    matchLabels:
      app: database
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: frontend
          podSelector:
            matchLabels:
              app: api
      ports:
        - protocol: TCP
          port: 5432
~~~

El namespace `frontend` debe existir y contener esos Pods. Esta regla no abre los demás Pods del namespace `backend`. Solo afecta a los seleccionados por `app: database`.

## Aislamiento por defecto

Una policy sin reglas ingress aísla el ingreso de todos los Pods del namespace que selecciona. Para un entorno nuevo podemos empezar con una regla de denegación de ingreso:

~~~yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: backend
spec:
  podSelector: {}
  policyTypes:
    - Ingress
~~~

Para aislar también el tráfico de salida se declara Egress en policyTypes y se permiten de forma explícita los destinos necesarios. Si se bloquea la salida, recuerda contemplar DNS. Los Pods que resuelven Services suelen necesitar consultar el DNS del clúster. Las labels de esos Pods y la ruta DNS varían según la instalación, así que hay que inspeccionar el propio clúster.

~~~bash
kubectl get networkpolicy
kubectl describe networkpolicy api-to-database
kubectl get pods --show-labels
~~~

Si la policy parece correcta pero una conexión sigue permitida o bloqueada, verifica el CNI, el namespace y las labels reales. La [documentación oficial de NetworkPolicy](https://kubernetes.io/docs/concepts/services-networking/network-policies/) cubre sus reglas y límites.
