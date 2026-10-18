---
title: "Carrera Tracker // Portal Maestro & Documentación"
division: Utilidades Académicas
created: 2026-09-10
updated: 2026-09-11
tags:
  - carrera-tracker
  - academic
  - graph-view
  - d3js
  - dashboard
  - moc
cssclasses:
  - dashboard
  - athen-vault
description: "Portal del Carrera Tracker: las 5 vistas interactivas del dashboard de avance académico."
---

# 🎓 Carrera Tracker // Portal Maestro & Documentación

> **Seguimiento interactivo de plan de estudios universitario**  
> Aplicación web estática de página única (`index.html`) que renderiza el plan de materias como un grafo interactivo de correlativas, línea de tiempo de cursada y estadísticas de promedio académico.

---

## 🗺️ Mapa de Vistas de Carrera Tracker

```mermaid
graph TD
    classDef tracker fill:#3B82F6,stroke:#111215,stroke-width:2px,color:#FFFFFF;
    classDef view fill:#1A1C20,stroke:#C5A880,stroke-width:1px,color:#F8F6F2;

    TRACKER["🎓 CARRERA TRACKER<br/>[[README|README Técnico]]"]:::tracker

    TRACKER --> GRAPH["🕸️ Grafo de Correlativas<br/>D3.js force-directed con hover"]:::view
    TRACKER --> TIMELINE["📅 Cronograma & Cuatrimestres<br/>Visualización temporal de materias"]:::view
    TRACKER --> STATS["📊 Métricas & Promedio<br/>Aprobadas, cursando, pendientes"]:::view
    TRACKER --> EXCEL["📑 Sincronización Excel<br/>Datos en 'Materias uni.xlsx'"]:::view
```

---

## 📚 Las 5 Vistas Interactivas

| Vista | Funcionalidad |
| :--- | :--- |
| **🕸️ Grafo de Correlativas** | Malla interactiva de dependencias mediante simulación física en Canvas. Al pasar el cursor sobre una materia bloqueada, resalta la cadena causal de correlativas faltantes en rojo y las aprobadas en esmeralda. |
| **📊 Dashboard de Avance** | Bento grid de métricas con porcentaje global de grado, promedio general de finales, título intermedio (Analista), barras de progreso por año e histograma de notas. |
| **📅 Cronograma & Horarios** | Generador automático de comisiones sin choques horarios y grilla semanal interactiva (08:00 a 23:00) sincronizada con la oferta académica vigente. |
| **📋 Legajo Académico** | Tabla de datos de alta densidad con filtros por condición, ordenación por columnas, requisitos de correlatividades expandibles y exportación CSV. |
| **🎯 Planificador Estratégico** | Simulador de cuatrimestres restantes según ritmo deseado (1 a 8 materias) con rutas priorizadas hacia el Título Intermedio y la Graduación. |

---

## ⚡ Cómo Abrir y Usar

* Al ser un archivo autocontenido, simplemente abre `index.html` en cualquier navegador web moderno:
```bash
start index.html
```
* Para actualizar materias y calificaciones, edita la planilla `Materias uni.xlsx`.

---

## 🗺️ Mapa de contenido

<!-- BEGIN:AUTO-INDEX -->
> [!abstract]- Índice generado — 0 portales · 2 notas
> Compilado por `Global_Skills/build-index.mjs` desde la clave `description` de cada nota.
> **No editar a mano:** se regenera. Para corregir una fila, editá el `description` de la nota.

| Nota | Qué contiene / cuándo consultarla |
| :--- | :--- |
| [[carrera-tracker/AGENTS\|AGENTS]] | Contrato técnico del Carrera Tracker: mapa de archivos del sitio estático autocontenido y sincronización con Excel. Leer antes de modificar carrera-tracker/. |
| [[carrera-tracker/README\|README]] | Carrera Tracker para un lector externo: sitio estático de una sola página que visualiza el avance del plan de estudios, sin backend, con datos embebidos. Incluye publicación en GitHub Pages. |

<!-- END:AUTO-INDEX -->
