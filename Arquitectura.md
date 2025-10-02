# 🏗️ Guía de Arquitectura – Sistema de Registros Históricos

Este documento es la **guía oficial de arquitectura del proyecto**.  
Aquí se establecen los lineamientos que todo el equipo debe seguir para **crear apps en Django con Clean Architecture**, así como los criterios de decisión sobre **dónde ubicar un caso de uso** (CRUD vs consultas/reportes).

---

## 🎯 Principios de Clean Architecture

1. **Separación de responsabilidades**  
   - El negocio no depende de frameworks ni de bases de datos.  
   - Django, DRF y Postgres son detalles de implementación.

2. **Independencia tecnológica**  
   - La lógica de negocio debe poder probarse sin levantar Django ni Postgres.

3. **División clara por capas**  
   - `domain/`: reglas puras del negocio.  
   - `application/`: casos de uso.  
   - `infrastructure/`: adaptadores técnicos (DB, APIs, views DRF).  
   - `tests/`: validación.

4. **Apps por dominio, no por feature técnico**  
   - Cada app debe representar un **módulo de negocio** (ej. instituciones, registros).  
   - Los reportes/consultas no van dentro del CRUD, sino en una app separada de consultas.

---

## 📂 Estructura estándar de una app

```bash
<nombre_app>/
├── apps.py                 # Configuración de la app
├── admin.py                # (vacío si no usamos ORM)
├── models.py               # (vacío si usamos funciones de Postgres)
├── domain/                 # Entidades y contratos
│   ├── entities.py         # Entidades (dataclasses, reglas puras)
│   └── ports.py            # Interfaces (repositorios, gateways)
├── application/            # Casos de uso
│   ├── services/           # Commands (create, update, delete)
│   └── selectors/          # Queries (solo lectura)
├── infrastructure/         # Adaptadores técnicos
│   ├── repositories/       # Implementaciones de ports (Postgres, APIs)
│   └── web/                # Capa de exposición (API REST con DRF)
│       ├── serializers.py
│       ├── views.py
│       └── urls.py
└── tests/
    ├── unit/               # Tests de domain y application
    └── integration/        # Tests de repositories y web
```

---

## 📦 Tipos de apps en el proyecto

1. **Apps de negocio (CRUDs)**  
   - Manejan entidades con ciclo de vida completo.  
   - Ejemplos: `instituciones/`, `registros/`, `investigadores/`.

2. **App de consultas/reportes**  
   - Agrupa endpoints de estadísticas, dashboards y agregaciones.  
   - Ejemplos: top10, registros por estatus, conteo por sexo.  
   - Aquí no hay CRUD, solo queries.

3. **App core**  
   - Funcionalidades transversales como logs, auth, utilidades.  
   - Nunca debe contener lógica de negocio.

---

## 🔀 Cuándo crear una nueva app

✅ **Sí crear una app cuando:**
- Representa una **entidad de negocio independiente**.  
- Requiere **CRUD completo** (create, read, update, delete).  
- Tiene **reglas de negocio propias** que crecerán.  
- Necesita **tests dedicados**.

❌ **No crear una app cuando:**
- Es solo un **endpoint de consulta** → va en consultas.  
- Pertenece a un dominio ya existente.  
- Es una **utilidad transversal** → va en `core/`.  
- Se intenta dividir una entidad en sub-apps (ej. `instituciones_top10/`) → genera fragmentación innecesaria.

---

## 🧭 Checklist antes de `startapp`

1. ¿Es una **entidad de negocio con CRUD**?  
   - ✅ Sí → Nueva app.  
   - ❌ No → Usa una app existente.  

2. ¿Es una **consulta estadística** (ranking, conteo, agregación)?  
   - ✅ Sí → Va en la app de consultas.  

3. ¿Es algo **transversal** (auth, logs, utils)?  
   - ✅ Sí → Va en `core/`.  

---
## 🔎 CRUD vs Consultas/Reportes

Un error común es pensar que cualquier endpoint relacionado con una entidad debe ir en su app.  
La realidad es que debemos **diferenciar entre CRUD y consultas derivadas**:

- **Apps CRUD** → se encargan del ciclo de vida de la entidad.  
  Ejemplo: `instituciones/` maneja crear, actualizar, borrar y listar instituciones.

- **App de consultas** → se encarga de reportes, métricas y agregaciones.  
  Ejemplo: `consultas/` maneja rankings, conteos y distribuciones.

---

### Ejemplo práctico: Instituciones

- **App `instituciones/` (CRUD):**
  - `POST /api/instituciones/` → Crear institución  
  - `PUT /api/instituciones/{id}/` → Editar institución  
  - `GET /api/instituciones/` → Listar todas  

- **App `consultas/`:**
  - `GET /api/consultas/instituciones/top10/` → Ranking de las 10 con más registros  
  - `GET /api/consultas/registros/estatus/` → Conteo por estatus  
  - `GET /api/consultas/investigadores/sexo/` → Conteo por sexo  

---

### 🚦 Regla clara

- **Si la operación manipula directamente la entidad → va en la app de la entidad.**  
- **Si la operación es una consulta estadística, reporte o métrica → va en la app de consultas.**

---

## 📊 Arquitectura global recomendada

```
apps/
├── instituciones/      # CRUD de instituciones
├── registros/          # CRUD de registros
├── investigadores/     # CRUD de investigadores
├── consultas/          # Consultas, reportes y estadísticas
└── core/               # Funcionalidades transversales
```

---

## ✅ Buenas prácticas obligatorias

- **Un archivo = un caso de uso.**  
  Ej: `create_institucion.py`, `registros_estatus_selector.py`.  
- **Nunca SQL en views.**  
  Solo en repositorios.  
- **Selectors = queries, Services = commands.**  
- **Tests en todas las capas.**  
- **Documentar endpoints nuevos en el Wiki o `/docs/`.**  

---

## 🚀 Resumen final

- **CRUDs completos → apps por entidad.**  
- **Consultas y estadísticas → app de consultas.**  
- **Utilidades → core.**  
- **Top 10 instituciones** (y otros reportes) **NO son CRUD, por eso no van en la app de la entidad**.  
- Cada issue → 1 caso de uso (service o selector) implementado bajo esta arquitectura.

Con esta guía, el equipo podrá decidir por sí mismo cómo organizar nuevas funcionalidades sin depender de revisiones constantes.
