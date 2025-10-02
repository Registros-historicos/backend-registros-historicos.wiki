# 🏗️ Wiki – Sistema de Registros Históricos

Bienvenido al Wiki del proyecto.  
Aquí encontrarás la documentación necesaria para entender la **arquitectura**, las **apps** y las **buenas prácticas** que seguimos en el desarrollo con Django + Clean Architecture.

---

## 📚 Contenido principal

- [Arquitectura del proyecto](./Arquitectura.md)  
  Explicación detallada de Clean Architecture en Django, estructura de apps, capas (`domain`, `application`, `infrastructure`) y reglas de dependencia.  

- [Reglas para crear apps](./Reglas-Crear-Apps.md)  
  Checklist para decidir cuándo crear una app nueva, qué va en CRUD y qué va en consultas.  

- [Ejemplos de casos de uso](./Casos-Uso.md)  
  Ejemplos implementados paso a paso:  
  - CRUD de instituciones  
  - Consulta de “Top 10 instituciones”  
  - Registros agrupados por estatus  

- [Buenas prácticas](./Buenas-Practicas.md)  
  Normas de estilo, convenciones de nombres, commits y organización de tests.  

- [Guías de instalación](./Instalacion.md)  
  Configuración del entorno, dependencias y ejecución del proyecto.  

---

## 🚦 Guía rápida para devs

1. **Nunca crear un `startapp` por cada issue.**  
   - CRUD → app de la entidad (ej. `instituciones/`).  
   - Consultas/reportes → app `consultas/`.  
   - Utilidades transversales → `core/`.  

2. **Un archivo = un caso de uso.**  
   - Ej: `create_institucion.py`, `registros_estatus_selector.py`.  

3. **Respetar las capas de Clean Architecture.**  
   - `domain` → reglas puras de negocio.  
   - `application` → casos de uso.  
   - `infrastructure` → DB, DRF, repositorios.  

4. **Pruebas.**  
   - Unit tests en `domain` y `application`.  
   - Integration tests en `repositories` y `web`.  

---

## 👥 Equipo

- Este proyecto es mantenido por el equipo de desarrollo del **Sistema de Registros Históricos**.  
- Las decisiones de arquitectura deben alinearse con lo documentado en este Wiki.  
- Dudas o propuestas → abrir un issue en GitHub con la etiqueta `question` o `enhancement`.

---

## 📌 Nota final

Este Wiki es **la referencia oficial** para tomar decisiones de arquitectura.  
Antes de crear nuevas apps, endpoints o casos de uso, revisa las secciones correspondientes para mantener la coherencia del proyecto.
