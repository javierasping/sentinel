---
title: "Gestión de aplicaciones con Helm"
date: 2026-11-18T00:00:00+01:00
description: "Busca charts, configura una instalación y gestiona el ciclo de vida de una release."
tags: [Kubernetes, CKAD, Helm, Charts, Releases]
weight: 20
aliases:
  - /posts/kubernetes/ckad/10-helm-fundamentals/05-solucion-lab-helm-concepts/05-solucion-lab-helm-concepts/
draft: true
---

En el artículo de [introducción a Helm](/posts/kubernetes/ckad/10-helm-fundamentals/01-helm-fundamentals/01-helm-fundamentals/) vimos que un chart agrupa plantillas y valores, y que cada instalación es una release. Ahora vamos a recorrer el flujo habitual. Buscaremos un chart, lo inspeccionaremos, lo instalaremos y revisaremos los cambios.

## Encontrar e inspeccionar un chart

Helm puede buscar charts en Artifact Hub, en repositorios tradicionales que añadamos al cliente o en registros OCI. Artifact Hub es un catálogo para descubrir paquetes. No es necesariamente la URL del repositorio que se configura localmente.

~~~bash
helm search hub nginx
helm repo add equipo https://charts.example.com
helm repo update
helm search repo nginx
helm repo list
~~~

El repositorio del ejemplo es ficticio. Sustituye la URL por una fuente que conozcas y revisa quién mantiene el chart. Para un registro OCI se utiliza una referencia que empieza por oci://. No se añade con helm repo add.

Antes de instalar, inspecciona el paquete y sus valores. Si ya está descargado localmente:

~~~bash
helm show chart ./mi-chart
helm show values ./mi-chart
helm template web ./mi-chart -f production-values.yaml
~~~

helm template solo renderiza los manifiestos. No crea una release ni envía recursos al clúster, por lo que es una buena forma de revisar qué producen los valores elegidos.

## Instalar y cambiar una release

Una release tiene un nombre y se instala en un namespace. El siguiente comando permite crearla o actualizarla si ya existe:

~~~bash
helm upgrade --install web ./mi-chart --namespace tienda --create-namespace -f production-values.yaml
helm status web -n tienda
helm list -n tienda
~~~

Un archivo pasado con -f o --values puede cambiar varios valores de una vez. --set sirve para sobrescribir una clave concreta desde la línea de comandos. Si un valor incluye comas, espacios o caracteres que interpreta el shell, hay que entrecomillarlo con cuidado. Para configuraciones que queramos conservar y revisar, suele ser más claro usar un archivo de valores.

El chart define qué valores entiende y cómo los usa. Un valor mal escrito puede ignorarse o no producir el cambio esperado. Compara la salida de helm template y consulta la documentación del chart antes de modificar más opciones.

## Revisar revisiones y retirar una instalación

~~~bash
helm history web -n tienda
helm get values web -n tienda
helm get manifest web -n tienda
helm rollback web 1 -n tienda
helm uninstall web -n tienda
~~~

helm get values muestra la configuración suministrada a la release. Con --all también permite consultar los valores calculados. helm get manifest ayuda a inspeccionar los recursos que Helm registró. rollback restaura una revisión de configuración anterior, pero no revierte cambios externos ni migraciones de datos.

helm uninstall elimina normalmente los recursos asociados a la release. Algunos charts marcan recursos para conservarlos y los datos persistentes tienen su propio ciclo de vida. Revisa qué va a borrarse antes de retirar una aplicación. La [guía oficial de uso de Helm](https://helm.sh/docs/intro/using_helm/) documenta repositorios, releases y sus operaciones.
