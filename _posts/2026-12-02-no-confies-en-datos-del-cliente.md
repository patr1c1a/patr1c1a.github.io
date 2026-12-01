---
layout: post
title: Nunca confíes ciegamente en los datos del cliente
date: 2026-12-02 01:00:00 -0300
categories: ia
tags: adviento2026 seguridad endpoint idor
published: true
---

[![Nunca confíes ciegamente en los datos del cliente
]({{ site.url }}/assets/2026-12-02-no-confies-en-datos-del-cliente.png){: width="40%" }]({{ site.url }}/assets/2026-12-02-no-confies-en-datos-del-cliente.png){: .thickbox title="" }

Aunque todo se vea perfecto, no sabemos quién puede interferir. Por eso, nunca debemos confiar ciegamente en los datos del cliente.

> 🎄 **Este es el post del día 2 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## Qué puede pasar

Imaginemos que tenemos un endpoint para consultar los detalles de una factura:

```python
def get_factura(request, identificador):
    factura = Factura.objects.get(id=identificador)
    return serialize(factura)
```

El endpoint funciona. Recibe un identificador, busca la factura y devuelve sus datos.

## Pero hay un riesgo…

¿Qué pasa si un usuario modifica el identificador y solicita una factura que pertenece a otra persona?

Por ejemplo:

* **Usuario A** consulta `/factura/100`.
* **Usuario B** cambia la URL y consulta `/factura/101`.
* La API devuelve la factura 101, aunque pertenece al **usuario A**.

Esto puede ser una vulnerabilidad de autorización conocida como **IDOR (Insecure Direct Object Reference)**.

## Qué revisar en el código generado por IA

No alcanza con validar que el identificador exista o tenga el formato esperado. El servidor debe comprobar que el recurso pertenece al usuario autenticado o que ese usuario tiene autorización para acceder a él.

La identidad del usuario debe provenir del contexto de autenticación, no de un dato que el cliente pueda modificar.

## Validar datos y verificar permisos son dos cosas diferentes

Cuando revises código generado por IA, buscá siempre dónde y cómo se comprueba la autorización.
