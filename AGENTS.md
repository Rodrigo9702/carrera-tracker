---
project: carrera-tracker
division: personal-tools
type: academic-curriculum-tracker
status: active-production
stack:
  runtime: browser-vanilla
  framework: vanilla-html5-js
  styling: embedded-css3
  data_source: excel-xlsx
ports:
  dev: 3000 # Opcional vía servidor estático
entrypoints:
  app: "index.html"
  data: "Materias uni.xlsx"
env_required: []
commands:
  open_local: "explorer.exe index.html"
  serve_python: "python -m http.server 3000"
  serve_npx: "npx serve ."
description: "Contrato técnico del Carrera Tracker: mapa de archivos del sitio estático autocontenido y sincronización con Excel. Leer antes de modificar carrera-tracker/."
---

# 🎓 Carrera Tracker // Agent Engineering Contract & Architecture

Este archivo es la **fuente de verdad técnica** para agentes de IA (Antigravity, Claude Code, Cursor) operando en `carrera-tracker/`.

---

## 🎯 Misión del Proyecto
Herramienta visual e interactiva para el seguimiento de la carrera universitaria de Ingeniería:
1. **Visualizador de Malla Curricular:** Mapa de materias por cuatrimestre y correlatividades directas/indirectas (grafo de simulación física en Canvas).
2. **Cálculo Automático de Métricas:** Promedio general (finales rendidos y con cursadas), porcentaje de avance de la carrera, y proyecciones temporales.
3. **Simulador de Cursada y Finales:** Planificador para prever correlativas habilitadas al aprobar materias específicas y rutas hacia Título Intermedio (Analista) y Grado (Ingeniero).
4. **Cronograma Semanal y Oferta:** Generador de combinaciones horarias libres de colisiones y calendario semanal interactivo.
5. **Dataset Fuente:** `Materias uni.xlsx` contiene la lista oficial de materias, códigos, estados de aprobación y notas.

---

## 🎨 Arquitectura de UI & Diseño (Google Workspace & Apple HIG)

El sistema de diseño implementa una estética 100% libre de sesgos de IA genérica, combinando el diseño institucional de **Google Workspace / Classroom** con las directivas de **Apple Human Interface Guidelines (HIG)**:
1. **Sistema Tri-Tema (Selector de Paleta en Header `#btnTheme`)**:
   - **Google Workspace Light (`google-light` · Default)**: Lienzo blanco y papel suave (`--bg: #f8fafd`), tarjetas blanco puro (`--surface: #ffffff`), bordes de precisión Google (`--line: #dadce0`), tipografía primaria Google Ink (`#202124`, `#5f6368`), acento principal Google Blue (`#1a73e8`), badges aprobada Google Green (`#1e8e3e`, fondo `#e6f4ea`) y cursando Google Amber (`#e37400`, fondo `#fef7e0`). Íconos limpios desprovistos de cajas cuadradas de color.
   - **Apple Clean Light (`apple-light`)**: Fondo de sistema agrupado (`--bg: #f5f5f7`), tarjetas elevadas blanco puro (`--surface: #ffffff`), tipografía SF Pro carbón (`#1d1d1f`, `#6e6e73`), Apple System Blue (`#0071e3`) y separadores dinámicos suaves (`rgba(60, 60, 67, 0.12)`).
   - **Apple Dark (`apple-dark`)**: Negro OLED profundo (`--bg: #000000`), tarjetas de sistema macOS (`--surface: #1c1c1e`), tipografía de alto contraste (`#ffffff`, `#aeaeb2`) y separadores de precisión (`rgba(255, 255, 255, 0.09)`).
2. **Tokens Semánticos de Sistema (Google & Apple Standard)**:
   - **Aprobada**: Google Green 600 (`#1e8e3e` / `#137333`) y Apple System Green (`#34c759` / `#30d158`).
   - **Cursando**: Google Amber/Orange (`#e37400` / `#b06000`) y Apple System Orange (`#ff9500` / `#ff9f0a`).
   - **Disponible / Acción**: Google Blue 600 (`#1a73e8`) y Apple System Blue (`#0071e3` / `#0a84ff`).
   - **Pendiente / Bloqueada**: Google Neutral Grey (`#5f6368` / `#dadce0`) y Apple System Gray (`#8e8e93`).
   - **Alerta / Conflicto**: Google Red 600 (`#d93025` / `#c5221f`) y Apple System Red (`#ff3b30` / `#ff453a`).
   - **Título Intermedio (Analista)**: Google Purple 600 (`#9334e6` / `#7627bb`) y Apple System Purple (`#af52de` / `#bf5af2`).
3. **Ergonomía Visual & Eliminación de Anti-Patrones de IA**:
   - Supresión de cajas cuadradas de colores pastel alrededor de íconos en stat cards.
   - Eliminación de etiquetas monoespaciadas en mayúsculas diminutas (`PROGRESO GLOBAL DE GRADO`); uso de tipografía humanista regular y semibold.
   - Sombras realistas basadas en elevación de Google Material y Apple macOS en lugar de desenfoques oscuros masivos.
   - Bandas de año y nodos en Canvas con contraste optimizado para lienzo claro institucional.
4. **Sincronización Total UI ↔ Canvas**:
   - El motor Canvas lee `THEME_COLORS` dinámicamente y adapta nodos, enlaces, halos, textos y bandas de año en tiempo real ante cualquier cambio de tema.
5. **Micro-interacciones y Tipografía**:
   - Pila de fuentes nativa: `'Inter', -apple-system, BlinkMacSystemFont, "SF Pro Text", "Segoe UI", Roboto, sans-serif`.
   - `button:active { transform: scale(0.98); }`.
   - Transiciones rápidas (120ms–180ms) con curvas fluidas.

---

## 📂 Mapa de Archivos

```text
carrera-tracker/
├── index.html                 # Aplicación SPA autónoma con HTML, estilos CSS y lógica JS embebida
├── Materias uni.xlsx          # Planilla Excel fuente con el plan de estudios y calificaciones
├── 00_INDICE_CARRERA.md       # Índice de navegación para Obsidian
└── README.md                  # Descripción de uso e instrucciones
```

---

## ⚠️ Restricciones Técnicas Inquebrantables

1. **Portabilidad Total (Zero-Build):**
   - `index.html` debe poder abrirse directamente mediante doble clic (`file:///...`) en cualquier navegador web moderno sin necesidad de transpilación previa ni node_modules.
2. **Integridad de Datos:**
   - Si se actualizan calificaciones o materias, asegurar que las correlativas y cálculos matemáticos de promedios ponderados en `index.html` reflejen fielmente el contenido de `Materias uni.xlsx`.

