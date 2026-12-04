---
layout: post
title: Agregaste pruebas, pero el código todavía puede fallar
date: 2026-12-18 01:00:00 -0300
categories: ia
tags: adviento2026 tests pruebas
published: true
---

[![Agregaste pruebas, pero el código todavía puede fallar]({{ site.url }}/assets/2026-12-18-tests-incorrectos.png){: width="40%" }]({{ site.url }}/assets/2026-12-18-tests-incorrectos.png){: .thickbox title="" }

La IA puede generar código y pruebas que compartan el mismo error de razonamiento.

> 🎄 **Este es el post del día 18 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Es común que pidamos a la IA que implemente una funcionalidad y también que genere sus tests.

Pero, aunque el código y las pruebas estén bien escritos, ambos podrían basarse en una interpretación equivocada del requisito.

Los tests siguen sirviendo para detectar regresiones y errores de ejecución. Lo que no garantizan es que el razonamiento sea correcto.

## El riesgo

Si la IA entiende incorrectamente lo que querías implementar, los tests pueden estar dando como válidos resultados que no son los correctos.

Por ejemplo: si una regla de negocio establece que un descuento no puede superar cierto límite, pero la IA malinterpreta ese límite.

## Qué revisar en el código generado por IA

Deberíamos verificar si:

* Los casos de prueba surgen de los requisitos (no solo de la implementación),
* Las pruebas verifican límites y casos extremos,
* Se prueban situaciones inválidas y combinaciones inesperadas,
* Los resultados esperados fueron definidos independientemente del código.

## Una buena práctica: definir los resultados esperados antes de implementar

Para cada requisito:

* Identificá qué resultado debería darse.
* Definí casos normales, casos límite y situaciones inválidas.
* Escribí las pruebas a partir de esos resultados.
* Compará lo que devuelve el código con lo que establece el requisito.
