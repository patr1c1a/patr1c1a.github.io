---
layout: post
title: Una consulta SQL que puede vulnerar tu aplicación
date: 2026-12-05 01:00:00 -0300
categories: ia
tags: adviento2026 seguridad sql_injection
published: true
---

[![Una consulta SQL que puede vulnerar tu aplicación]({{ site.url }}/assets/2026-12-05-consultas-sql-vulnerables.png){: width="40%" }]({{ site.url }}/assets/2026-12-05-consultas-sql-vulnerables.png){: .thickbox title="" }

No todos los usuarios tienen buenas intenciones…

> 🎄 **Este es el post del día 5 del calendario de adviento 2026**, donde cada día te doy un consejo para mejorar tu código, especialmente si te ayudas de IA para generarlo.

## El problema

Pedimos a la IA que genere una búsqueda de usuarios por email y hace:

```code
consulta = (
    f"SELECT * FROM usuarios "
    f"WHERE email = '{email}'"
)

cursor.execute(consulta)
```

Con un email normal, funciona. Pero hay un problema: el valor recibido **se incorpora directamente a la sentencia SQL**.

## Esto tiene un riesgo

¿Qué pasa si alguien introduce un valor especialmente preparado para modificar el significado de la consulta?

Eso puede permitir que un atacante acceda a información que no debería ver o incluso modifique datos (dependiendo de los permisos y las operaciones disponibles).

Esta vulnerabilidad se conoce como inyección SQL.

## Qué revisar en el código generado por IA

No construyas consultas concatenando datos externos. Deben ser parametrizadas:

```python
consulta = (
    "SELECT * FROM usuarios "
    "WHERE email = %s"
)

cursor.execute(consulta, [email])
```

De esta manera, el valor se envía como un parámetro y no como parte de la sentencia SQL.

## A veces no alcanza con parametrizar los valores

Si vas a construir consultas dinámicas con nombres de columnas, tablas o criterios de ordenamiento, no los tomes directamente del usuario: utilizá listas de valores permitidos ("allowlists").
