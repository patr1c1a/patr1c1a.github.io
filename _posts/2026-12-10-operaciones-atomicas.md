---
layout: post
title: Por qué a veces tus cambios se guardan a medias
date: 2026-12-10 01:00:00 -0300
categories: ia
tags: adviento2026 transacciones atomicidad
published: true
---

[![Por qué a veces tus cambios se guardan a medias]({{ site.url }}/assets/2026-12-10-operaciones-atomicas.png){: width="40%" }]({{ site.url }}/assets/2026-12-10-operaciones-atomicas.png){: .thickbox title="" }

La IA puede generar código que modifica varios datos relacionados sin garantizar que todos los cambios se completen.

> 🎄 **Este es el post del día 10 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## Cuándo surge el problema

Supongamos que desarrollamos una tienda online. Cuando se confirma una compra, nuestra aplicación necesita:

1. Registrar el pedido.
2. Descontar los productos del inventario.
3. Registrar el pago.

La IA genera una implementación que ejecuta estas operaciones una después de la otra.
Pero ¿qué pasa si la segunda operación falla?

## El riesgo

Podrías terminar con datos inconsistentes:

* El pedido existe, pero el inventario no se actualizó.
* El inventario se descontó, pero el pedido no quedó registrado.
* El pago se registró, pero el pedido quedó incompleto.

La aplicación puede funcionar perfectamente cuando todo sale bien. El problema aparece cuando una operación falla en el medio.

## Qué revisar en el código generado por IA

Debemos identificar las operaciones que forman parte de una misma unidad de trabajo (operaciones "atómicas"):

* ¿Todas deben completarse para considerar exitosa la operación?
* ¿Qué ocurre si una falla? ¿Los cambios anteriores se revierten?

Para las operaciones que deben ser atómicas, utilizá transacciones de base de datos: permiten confirmar todos los cambios juntos o revertirlos si ocurre un error.

**Ejemplos:** transferencias bancarias, creación de pedidos, actualización de inventario, registro de pagos.

## ¿Cuándo conviene usar transacciones?

Cuando varias modificaciones en la base de datos deben considerarse una única operación.

Para coordinar operaciones entre sistemas diferentes se necesitan otros mecanismos, como **compensaciones** o **sagas**.
