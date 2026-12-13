---
title: "Network Policies: controlling who can communicate with whom"
description: "Control which Pods can start inbound or outbound connections with NetworkPolicies."
tags: [Kubernetes, CKAD, NetworkPolicies, Networking]
date: 2026-10-28T00:00:00+02:00
weight: 20
aliases:
  - /posts/kubernetes/ckad/07-services-networking/02-developing-network-policies/02-developing-network-policies/
  - /posts/kubernetes/ckad/07-services-networking/03-solucion-lab-network-policies/03-solucion-lab-network-policies/
draft: true
---

A **NetworkPolicy** declares which traffic can enter or leave a selected set of Pods. Policies work at the IP networking layer. They do not replace TLS, application authentication, or Kubernetes API authorization. The cluster's CNI plugin must implement NetworkPolicies for them to filter traffic.

A policy does not change traffic for every Pod by default. It isolates the Pods it selects for ingress, egress, or both. When several policies select the same Pod, their allowed traffic is combined.

## Allow traffic between the API and the database

This policy allows Pods labelled `app=api` in the `frontend` namespace to start TCP connections to Pods labelled `app=database` in the `backend` namespace on port 5432:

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

The policy's podSelector identifies the source Pods. The selector inside to identifies the destination. A peer that includes both podSelector and namespaceSelector combines them with AND. Separate entries in a from or to list are alternatives. We can restrict an external destination with ipBlock, for example an IP address or CIDR range. Avoid using ipBlock for Pod addresses if the CNI can translate them in a way that makes the rule stop matching.

The egress rule allows the connection to start, but the destination's ingress policies must also allow it. If a policy isolates the database Pods for incoming traffic, you need one that allows the API to connect on port 5432. If no policy isolates ingress to those Pods, that traffic is allowed by default. These are independent controls.

If a NetworkPolicy isolates database ingress, we can allow only the API in the `frontend` namespace. The namespace and Pod selectors appear together in one peer, so both conditions must match:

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

The `frontend` namespace must exist and contain those Pods. This rule does not open other Pods in the `backend` namespace. It only selects those labeled `app: database`.

## Default isolation

A policy with no ingress rules isolates ingress to all Pods in its namespace that it selects. For a new environment, we can start with an ingress-deny policy:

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

To isolate outbound traffic too, declare Egress in policyTypes and explicitly allow required destinations. If egress is blocked, remember DNS. Pods that resolve Services usually need to query cluster DNS. The labels on those Pods and the DNS path vary between installations, so inspect the cluster itself.

~~~bash
kubectl get networkpolicy
kubectl describe networkpolicy api-to-database
kubectl get pods --show-labels
~~~

If a policy appears correct but a connection is still allowed or blocked, check the CNI, namespace, and actual labels. The [official NetworkPolicy documentation](https://kubernetes.io/docs/concepts/services-networking/network-policies/) covers its rules and limitations.
