---
title: "Security Contexts in Kubernetes"
description: "Reduce Pod and container privileges with users, capabilities, and read-only filesystems."
tags: [Kubernetes, CKAD, SecurityContext, Containers]
date: 2026-12-13T00:00:00+01:00
weight: 40
aliases:
  - /posts/kubernetes/ckad/03-configuration/10-seguridad-docker/10-seguridad-docker/
  - /posts/kubernetes/ckad/03-configuration/11-security-contexts/11-security-contexts/
  - /posts/kubernetes/ckad/03-configuration/12-solucion-lab-security-contexts/12-solucion-lab-security-contexts/
draft: true
---

A **Security Context** controls how a Pod or container runs. It defines the user and group, Linux capabilities, filesystem access, and other restrictions. It is part of the application configuration and helps limit the impact of a vulnerability.

This Pod runs BusyBox without root privileges. Its process only writes to the temporary volume mounted at /tmp:

~~~yaml
apiVersion: v1
kind: Pod
metadata:
  name: secure-worker
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 10001
    runAsGroup: 10001
    fsGroup: 10001
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: worker
      image: busybox:1.36
      command: ["sh", "-c", "touch /tmp/ready && sleep 3600"]
      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: tmp
          mountPath: /tmp
  volumes:
    - name: tmp
      emptyDir: {}
~~~

runAsNonRoot asks Kubernetes not to run the process as UID 0. runAsUser and runAsGroup set the numeric identity. The image must be able to start with that user. fsGroup can help grant access to volumes, although its effect depends on the storage type.

This example does not add capabilities because the process does not need them. If an application requires a specific kernel feature, add only that capability. privileged: true grants much broader permissions, so it should not be a quick fix for a permissions error. allowPrivilegeEscalation: false limits certain ways to gain more privileges. With readOnlyRootFilesystem, mount volumes at paths where the application needs to write.

## Check identity and permissions

~~~bash
kubectl apply -f secure-worker.yaml
kubectl exec pod/secure-worker -- id
kubectl describe pod secure-worker
~~~

If the container exits with permission denied, check the UID/GID, volume permissions, capabilities, and temporary paths. Before removing a restriction, identify the operation the process actually needs. The [Security Context documentation](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/) explains these fields.
