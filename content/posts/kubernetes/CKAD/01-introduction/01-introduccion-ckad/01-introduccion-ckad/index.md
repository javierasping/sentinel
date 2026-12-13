---
title: "Mi experiencia preparando y obteniendo el CKAD"
description: "Cómo preparé la certificación CKAD, qué conocimientos cubre y cómo está organizada esta colección."
date: 2026-12-13T00:00:00+01:00
tags: [Kubernetes, CKAD, Certificación]
weight: 10
aliases:
  - /posts/kubernetes/ckad/13-certification-tips/01-time-management/01-time-management/
---

Hace poco obtuve la certificación **Certified Kubernetes Application Developer (CKAD)**. Durante mi preparación estudié Kubernetes con un curso de Udemy de KodeKloud y, sobre todo, practiqué los recursos y comandos hasta entender qué problema resuelve cada uno.

Mi contacto con Kubernetes había empezado bastante antes. Lo conocí durante el ciclo de Administración de Sistemas Informáticos en Red (ASIR), donde mi profesor, **José Domingo Muñoz**, nos enseñó Docker y Kubernetes. Después seguí aprendiendo con sus cursos en OpenWebinars y con el contenido práctico que comparte en GitHub. Más adelante trabajé durante dos años con Kubernetes en Adidas a través de Devoteam. Así que, cuando empecé a preparar el CKAD, ya tenía experiencia previa con Kubernetes y no partía de cero.

Con esta colección quiero compartir lo que aprendí. No es una transcripción del curso ni pretende sustituir la documentación oficial. He reorganizado mis apuntes en artículos que explican los conceptos con ejemplos propios y relacionan unos recursos con otros.

## Qué conocimientos cubre el CKAD

El temario del CKAD se divide en cinco áreas de conocimiento. Abarca el diseño y la construcción de aplicaciones, su despliegue, la observabilidad y el mantenimiento, el entorno, la configuración y la seguridad, además de los servicios y las redes. En esta colección veremos Pods, configuración, workloads, almacenamiento, diagnósticos, seguridad de aplicaciones, Helm, Kustomize y comunicación entre servicios.

La certificación no consiste en memorizar definiciones. Para resolver tareas hay que reconocer el recurso adecuado, crear o modificar su configuración y comprobar que el resultado coincide con lo que necesitamos. A mí me ayudó practicar con manifiestos pequeños y usar kubectl explain, describe, los eventos y los logs cuando algo no funcionaba como esperaba.

## Practicar con tiempo limitado

Mi principal consejo es practicar. Para terminar el examen a tiempo, hay que ser un hacha con kubectl y conocer bien los comandos que usamos a menudo. Debemos saber qué recurso crear o modificar y comprobar rápidamente si el resultado es el esperado. Entender los conceptos ayuda, pero la soltura llega practicando.

Cuando practiques una tarea, acostúmbrate a leer el objetivo completo antes de ejecutar comandos. Anota qué recurso debe cambiar y cómo comprobarás el resultado. Si te atascas, guarda el estado y pasa a otra tarea. Vuelve después con una pregunta concreta en mente. Así evitas gastar todo el tiempo en una sola incidencia.

## Cómo recorrer esta colección

Empezaremos con los objetos más básicos de Kubernetes y poco a poco avanzaremos hacia la configuración, los patrones de aplicación, las redes, el almacenamiento y la seguridad. Más adelante veremos Helm y Kustomize. Puedes seguir este orden si estás empezando o consultar directamente el recurso que necesites. Cada publicación introduce el contexto necesario y enlaza los conceptos relacionados.

Además de estos apuntes, recomiendo tener cerca el [currículo oficial del CKAD](https://github.com/cncf/curriculum), la [documentación de Kubernetes](https://kubernetes.io/docs/), la [documentación de Helm](https://helm.sh/docs/) y la [guía de Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/). Las condiciones del examen pueden cambiar, así que conviene comprobar los detalles vigentes en la [página oficial de la certificación](https://training.linuxfoundation.org/certification/certified-kubernetes-application-developer-ckad/).

No hace falta instalar un clúster para leer los artículos. Para seguir los ejemplos prácticos sí necesitarás acceso a un clúster de pruebas. Revisa siempre el contexto activo antes de modificar recursos.
