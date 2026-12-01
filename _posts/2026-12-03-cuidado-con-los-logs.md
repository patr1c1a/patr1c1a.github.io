---
layout: post
title: Cuidado con lo que guardan tus logs
date: 2026-12-03 01:00:00 -0300
categories: ia
tags: adviento2026 seguridad logs api
published: true
---

[![Cuidado con lo que guardan tus logs]({{ site.url }}/assets/2026-12-03-cuidado-con-los-logs.png){: width="40%" }]({{ site.url }}/assets/2026-12-03-cuidado-con-los-logs.png){: .thickbox title="" }

Los logs del sistema pueden capturar información sensible sin que sea obvio a simple vista.

> 🎄 **Este es el post del día 3 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## ¿Qué podría pasar?

Siempre es conveniente agregar logs para facilitar el diagnóstico de errores.

Supongamos que hacemos esto:

```python
logger.info("Datos recibidos: %s", request.data)
```

Parece una buena idea: registrar los datos recibidos para entender qué está pasando. Pero ¿qué ocurre si la solicitud contiene una contraseña, un token o información personal?

## El riesgo

Los logs suelen almacenarse durante bastante tiempo. Además, pueden estar disponibles para más personas o sistemas que los datos originales.

Podríamos terminar exponiendo:

* Contraseñas y tokens de acceso
* Datos personales
* Información financiera
* Datos privados de tus usuarios

## Qué revisar en el código generado por IA

En lugar de registrar el cuerpo completo de una solicitud, registrá únicamente los datos necesarios:

```python
logger.info(
    "Datos recibidos: user_id=%s, 
        endpoint=%s",
        user.id,
        request.path
)
```

La idea es registrar información útil sin exponer datos innecesarios.

## Antes de implementar logs preguntate esto

* ¿Qué información se está registrando?
* ¿Hay datos sensibles dentro de los objetos completos?
* ¿Realmente necesito registrar ese contenido para diagnosticar el problema?
