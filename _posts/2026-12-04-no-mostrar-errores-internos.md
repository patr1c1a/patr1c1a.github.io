---
layout: post
title: Que tu usuario no vea tus errores internos
date: 2026-12-04 01:00:00 -0300
categories: ia
tags: adviento2026 seguridad excepciones
published: true
---

[![Que tu usuario no vea tus errores internos]({{ site.url }}/assets/2026-12-04-no-mostrar-errores-internos.png){: width="40%" }]({{ site.url }}/assets/2026-12-04-no-mostrar-errores-internos.png){: .thickbox title="" }

No es solo un detalle: puede traer riesgos de seguridad.

> 🎄 **Este es el post del día 4 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## Cuál es el problema

Le pedimos a una IA que genere el manejo de errores de un endpoint. Y produce algo como esto:

```python
try:
    procesar_pago(request.data)
except Exception as error:
    return Response(
        {"error": str(error)},
        status=500
    )
```

Suena razonable: si algo falla, se devuelve una explicación. Pero ¿quién recibe esa explicación?

## El riesgo

El mensaje de una excepción puede revelar información interna:

* Rutas y nombres de archivos.
* Estructura de la base de datos.
* Nombres de tablas y columnas.
* Detalles de servicios internos.
* Información sobre la infraestructura.

Un atacante puede usar esos datos para conocer detalles del funcionamiento de tu aplicación y buscar nuevas vulnerabilidades.

## Qué revisar en el código generado por IA

Al usuario se le debería devolver un mensaje sin detalles técnicos:

```python
try:
    procesar_pago(request.data)
except Exception:
    logger.exception("Error procesando pago")

    return Response(
        {"error": "No se procesó el pago."},
        status=500
    )
```

Además, el error debería quedar en los logs para informar al equipo de desarrollo. Y no olvides que los logs no deberían almacenar información sensible.

No todos los detalles que ayudan a depurar un error deberían llegar al usuario.

De esta forma, el usuario no ve detalles que no necesita y tampoco se exponen sus datos.
