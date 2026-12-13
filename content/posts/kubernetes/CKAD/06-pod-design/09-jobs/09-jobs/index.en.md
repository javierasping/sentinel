---
title: "Jobs in Kubernetes"
description: "Run finite tasks and control their completions, parallelism, and retries."
tags: [Kubernetes, CKAD, Jobs]
date: 2026-10-28T00:00:00+02:00
weight: 30
aliases:
  - /posts/kubernetes/ckad/06-pod-design/11-solucion-lab-jobs-cronjobs/11-solucion-lab-jobs-cronjobs/
draft: true
---

A process that generates a report or processes a batch finishes when its work is done. A **Job** creates Pods to complete that task and tracks how many executions have succeeded. If we need to keep an application running, we use a [Deployment](/en/posts/kubernetes/ckad/02-core-concepts/10-deployments/10-deployments/).

~~~yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: report
spec:
  completions: 3
  parallelism: 2
  backoffLimit: 4
  activeDeadlineSeconds: 300
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: task
          image: busybox:1.36
          command: ["sh", "-c", "echo report-ready"]
~~~

`completions` is the number of successful executions we want. `parallelism` limits how many Pods can run at once. With three completions and parallelism two, the Job tries to complete the work in batches of up to two Pods. The Pod template's `restartPolicy` must be `Never` or `OnFailure`.

If an execution fails, `backoffLimit` limits retries. `activeDeadlineSeconds` sets a maximum duration for the whole Job and takes precedence over backoffLimit. Even when we want only one execution, design the task to tolerate retries. A failure can cause the same work to start more than once.

## Checking the result and cleaning up

~~~bash
kubectl apply -f job.yaml
kubectl get jobs,pods
kubectl describe job report
kubectl logs job/report
~~~

The Job and its completed Pods are kept so we can inspect their status and logs. The `ttlSecondsAfterFinished` field in this example asks Kubernetes to delete the finished Job and its Pods after an hour. We can also delete the Job ourselves with `kubectl delete job report`. Check the logs before cleaning up if you need to diagnose an execution.

To review retries and controller messages, use `kubectl describe job report` and the Pod events. A task that produces external effects, such as issuing a payment or inserting rows, should check whether the work has already completed before trying it again.

The [official Job documentation](https://kubernetes.io/docs/concepts/workloads/controllers/job/) covers retries, limits, and cleanup.
