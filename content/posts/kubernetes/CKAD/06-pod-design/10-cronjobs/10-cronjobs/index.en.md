---
title: "CronJobs in Kubernetes"
description: "Schedule recurring Jobs and choose how overlapping executions are handled."
tags: [Kubernetes, CKAD, CronJobs, Jobs]
date: 2026-10-28T00:00:00+02:00
weight: 40
draft: true
---

A **CronJob** creates Jobs on a schedule. Its specification contains the schedule and a Job template. The Job defines the Pod template.

~~~yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "30 2 * * *"
  timeZone: "Etc/UTC"
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 300
  successfulJobsHistoryLimit: 2
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: report
              image: busybox:1.36
              command: ["sh", "-c", "echo report"]
~~~

The expression requests a run every day at 02:30 UTC. `timeZone` lets us specify a time zone and has been stable since Kubernetes 1.27. If omitted, the controller uses its local time zone. Declaring it helps avoid surprises when the environment changes.

## Preventing overlap and checking runs

Set `concurrencyPolicy` to `Allow` to let Jobs overlap, `Forbid` to skip a run while the previous one is active, or `Replace` to replace the active run. `suspend: true` pauses future runs but does not stop Jobs that already exist.

Scheduling is approximate. Do not use a CronJob when a task must run exactly once or at a precise instant. A run can be delayed, skipped, or repeated, so the task should be idempotent. Choose the policy that fits the consequences of overlapping runs.

~~~bash
kubectl get cronjob,jobs
kubectl describe cronjob nightly-report
kubectl get pods --sort-by=.metadata.creationTimestamp
~~~

`successfulJobsHistoryLimit` and `failedJobsHistoryLimit` determine how many completed Jobs are kept for inspection. Check failed Jobs and their Pods as well. Before deleting a CronJob and its dependent Jobs, confirm which records you need to keep.

The [official CronJob documentation](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/) describes schedules and concurrency policies.
