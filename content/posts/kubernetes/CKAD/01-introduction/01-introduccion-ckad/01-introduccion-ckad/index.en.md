---
title: "My experience preparing for and earning the CKAD"
description: "How I prepared for the CKAD certification, what it covers, and how this collection is organized."
date: 2026-12-13T00:00:00+01:00
tags: [Kubernetes, CKAD, Certification]
weight: 10
aliases:
  - /posts/kubernetes/ckad/13-certification-tips/01-time-management/01-time-management/
---

I recently earned the **Certified Kubernetes Application Developer (CKAD)** certification. While preparing, I studied Kubernetes with a KodeKloud Udemy course and, above all, practised its resources and commands until I understood the problem each one solves.

My experience with Kubernetes started well before that. I first came across it during my vocational studies in Networked Computer Systems Administration (ASIR), where my teacher, **José Domingo Muñoz**, taught us Docker and Kubernetes. I continued learning through his courses on OpenWebinars and the practical material he shares on GitHub. Later, I spent two years working with Kubernetes at Adidas through Devoteam. So when I began preparing for the CKAD, I already had hands-on experience with Kubernetes and was not starting from zero.

I want to share what I learned through this collection. It is not a transcript of the course or a replacement for the official documentation. I reorganized my notes into articles that explain concepts with original examples and show how Kubernetes resources fit together.

## What the CKAD covers

The CKAD syllabus is divided into five areas of knowledge. They cover application design and build, deployment, observability and maintenance, the application environment, configuration and security, plus services and networking. This collection covers Pods, configuration, workloads, storage, troubleshooting, application security, Helm, Kustomize, and service communication.

The certification is not about memorizing definitions. To solve a task, you need to recognize the right resource, create or change its configuration, and check that the result matches what you need. During my preparation, it helped to practise with small manifests and use kubectl explain, describe, events, and logs when something did not behave as expected.

## Practise with a time limit

My main advice is to practise. To finish the exam on time, you need to be very comfortable with kubectl and know the commands you use most often. You should know which resource to create or change and quickly check that the result is what you expected. Understanding the concepts matters, but fluency comes with practice.

When practising a task, read the full goal before running commands. Note which resource needs to change and how you will verify the result. If you get stuck, save the state and move to another task. Come back to it later with a specific question in mind. That helps you avoid spending all your time on one issue.

## How to use this collection

We start with basic Kubernetes objects and gradually move on to configuration, application patterns, networking, storage, and security. Helm and Kustomize come later. Follow this order if you are starting out, or go straight to the resource you need. Each article introduces its context and links to related concepts.

Alongside these notes, I recommend keeping the [official CKAD curriculum](https://github.com/cncf/curriculum), the [Kubernetes documentation](https://kubernetes.io/docs/), the [Helm documentation](https://helm.sh/docs/), and the [Kustomize guide](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) close by. Exam conditions can change, so check the current details on the [official certification page](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/).

You do not need to install a cluster to read these articles. To follow the practical examples, you will need access to a test cluster. Always check the active context before changing resources.
