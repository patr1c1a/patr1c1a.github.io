---
layout: post
title: Se cortó internet y ahora tu aplicación tiene datos duplicados
date: 2026-12-12 01:00:00 -0300
categories: ia
tags: adviento2026 idempotencia idempotency_key
published: true
---

[![Se cortó internet y ahora tu aplicación tiene datos duplicados]({{ site.url }}/assets/2026-12-12-idempotencia.png){: width="40%" }]({{ site.url }}/assets/2026-12-12-idempotencia.png){: .thickbox title="" }

Cuando un pedido se reintenta, el código puede repetir lo que ya hizo. La solución: operaciones idempotentes.

> 🎄 **Este es el post del día 12 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Pensemos en una aplicación que envía una solicitud para realizar un pago.

El proveedor procesa el pago, pero la respuesta tarda demasiado y la aplicación agota el tiempo de espera.

¿Qué hace la aplicación? Vuelve a enviar la solicitud.

## El riesgo

El problema es que un timeout no significa necesariamente que la operación haya fallado.

Es posible que el proveedor haya procesado el pago, pero que la respuesta nunca haya llegado a la aplicación.

Si se repite la solicitud sin ningún mecanismo de protección, podría **cobrarle dos veces** al cliente.

## Qué revisar en el código generado por IA

Cuando una operación puede repetirse, preguntate:

* ¿Qué pasa si recibo dos veces la misma solicitud?
* ¿Puedo duplicar un pago, pedido o registro?
* ¿Cómo identifico que una operación ya fue procesada?

Una solución habitual es usar una **clave de idempotencia** ("idempotency key"). El cliente envía un identificador único para la operación y el servidor lo utiliza para reconocer los reintentos.

## ¿Dónde conviene aplicar idempotencia?

Especialmente en operaciones que pueden reintentarse:

* Pagos.
* Creación de pedidos.
* Transferencias.
* Procesamiento de mensajes.
* Webhooks.

No asumas que una solicitud se ejecutará una sola vez.
