---
layout: post
title: No expongas secretos en tu código
date: 2026-12-01 01:00:00 -0300
categories: ia
tags: adviento2026 seguridad secretos
published: true
---

[![No expongas secretos en tu código]({{ site.url }}/assets/2026-12-01-no-exponer-secretos.png){: width="40%" }]({{ site.url }}/assets/2026-12-01-no-exponer-secretos.png){: .thickbox title="" }

Un error común al programar con IA es exponer secretos en el código. Acá te cuento cómo evitarlo y cuáles son los riesgos.

> 🎄 **Este es el post del día 1 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Pedimos a la IA que conecte nuestra aplicación con un servicio externo, y genera algo como esto:.

```python
API_KEY = "sk-123456789abcdef"

client = ExternalService(
    api_key=API_KEY
)
```

La integración funciona. La aplicación se conecta correctamente. Pero acabamos de incorporar **una credencial al código fuente**.

## El riesgo

Los secretos pueden terminar expuestos de muchas maneras:

* Al subir el proyecto a GitHub.
* Al compartir el código con otra persona.
* Al enviar fragmentos a una herramienta de IA.
* En los logs o mensajes de error.
* En el historial de Git, incluso después de borrar el secreto del archivo.

Que el repositorio sea privado no elimina estos riesgos.

No olvides que **un secreto que aparece en el código deja de ser secreto**.

Si una credencial ya fue expuesta, eliminarla del archivo no alcanza: tendrás que revocarla o rotarla.

## Qué revisar en el código generado por IA

Buscá credenciales y datos que deberían mantenerse privados:

* API keys
* Contraseñas
* Tokens de acceso
* Claves privadas
* Credenciales de bases de datos

Para desarrollo, podemos usar variables de entorno:

```python
import os

API_KEY = os.environ["EXTERNAL_API_KEY"]
```

En producción, considerá utilizar un gestor de secretos. Y asegurate de no subir archivos `.env` con credenciales reales al repositorio.
