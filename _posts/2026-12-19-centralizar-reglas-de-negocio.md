---
layout: post
title: El carrito dice $900. La factura dice $1000.
date: 2026-12-19 01:00:00 -0300
categories: ia
tags: adviento2026 reglas
published: true
---

[![El carrito dice $900. La factura dice $1000]({{ site.url }}/assets/.2026-12-19-centralizar-reglas-de-negocio.png){: width="40%" }]({{ site.url }}/assets/2026-12-19-centralizar-reglas-de-negocio.png){: .thickbox title="" }

Mismo pedido, misma app (hecha con la misma IA). Pero dos partes del código aplicaron el descuento de forma distinta.

> 🎄 **Este es el post del día 19 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Una tienda aplica un descuento del 10% a ciertos clientes. La IA implementa esa regla tanto en el backend como en el frontend y en otro proceso que genera facturas.

Cada implementación funciona correctamente por separado.

Pero, cuando una regla de negocio se implementa en varios lugares, mantenerla actualizada puede ser más difícil de lo que parece.

## El riesgo

Posteriormente, el negocio cambia la regla: el descuento ahora es del 15%.

Se actualizan el frontend y backend, pero alguien olvida modificar el proceso que genera las facturas.

A partir de ese momento, distintas partes del sistema aplican reglas diferentes. El usuario puede ver un precio y recibir una factura con otro.

## Qué revisar en el código generado por IA

* Validaciones repetidas en servicios y procesos automáticos.
* Condiciones que determinan si una operación está permitida.
* Valores y límites que aparecen escritos directamente en distintos archivos.

No siempre se puede evitar la duplicación: por ejemplo, el frontend puede necesitar una validación para mostrar una respuesta inmediata. Pero la regla que determina si una operación está permitida debe aplicarse también en el backend.

## Centralizá las reglas de negocio

* Definí cada regla en un lugar responsable de aplicarla.
* Los componentes deben reutilizar esa lógica cuando corresponda.
* Evitá copiar y pegar condiciones o cálculos.
* Si una regla debe existir en más de una capa, establecé cuál es la fuente de verdad.
