---
layout: post
title: Tu formulario puede permitir cambios que no querías
date: 2026-12-21 01:00:00 -0300
categories: ia
tags: adviento2026 mass_assignment vulnerabilidad
published: true
---

[![Tu formulario puede permitir cambios que no querías]({{ site.url }}/assets/2026-12-21-asignacion-masiva.png){: width="40%" }]({{ site.url }}/assets/2026-12-21-asignacion-masiva.png){: .thickbox title="" }

Para que tu aplicación sea vulnerable, basta con enviar un dato que el formulario ni siquiera tiene.

> 🎄 **Este es el post del día 21 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

El código generado por IA tiene una operación para actualizar un usuario. Pero ¿qué pasa si copia directamente todos los campos recibidos?

```python
Object.assign(usuario, request.body);
guardar(usuario);
```

Aunque el formulario solo permita cambiar el email, el backend asigna automáticamente todas las propiedades recibidas al objeto del usuario.

## El riesgo

Un usuario podría enviar propiedades adicionales que no aparecen en el formulario, como isAdmin o accountBalance.

Si se guarda todo sin verificar qué campos puede modificar esa persona, podrían cambiarse datos sensibles.

Este problema se conoce como **Mass Assignment**.

## Qué revisar en el código generado por IA

No alcanza con ver qué campos muestra el formulario. El cliente puede enviar más datos aunque no exista un control visual.

Revisá que:

* El backend defina explícitamente qué campos se pueden modificar.
* Los campos sensibles no se asignen directamente desde la request.
* Las operaciones de actualización usen una lista permitida de propiedades.
* Los permisos se comprueben también en el servidor.

## Guardá solo los campos que necesites

Indicá explícitamente las propiedades que el usuario puede modificar:

```python
usuario.nombre = request.body.nombre;
usuario.correo = request.body.correo;

guardar(usuario);
```

En frameworks con asignación automática de modelos la solución podría ser trabajar con DTOs, esquemas o allowlists.
