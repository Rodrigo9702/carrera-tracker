---
description: "Carrera Tracker para un lector externo: sitio estático de una sola página que visualiza el avance del plan de estudios, sin backend, con datos embebidos. Incluye publicación en GitHub Pages."
---
# 🎓 Carrera Tracker — Seguimiento de Plan de Estudios Universitario

Sitio estático interactivo de una sola página (`index.html`) que visualiza el avance de la carrera universitaria a partir de tu planilla de materias: aprobadas, cursando, pendientes, promedio, disponibilidad para cursar y el cronograma vigente.

No depende de ningún backend ni base de datos externa: los datos están embebidos directamente en el código del HTML, por lo que puede desplegarse como sitio estático en GitHub Pages o abrirse localmente en el navegador.

---

## 🗺️ Las Cinco Vistas

1. **Grafo de Correlativas:** Malla interactiva de dependencias mediante simulación física en Canvas. Al pasar el cursor sobre una materia bloqueada, resalta la cadena causal de correlativas faltantes en rojo y las aprobadas en esmeralda.
2. **Dashboard de Avance:** Bento grid de métricas con porcentaje global de grado, promedio general de finales, título intermedio (Analista), barras de progreso por año e histograma de distribución de calificaciones.
3. **Cronograma Semanal & Oferta:** Planificador automático de comisiones sin superposición horaria y grilla semanal tipo calendario (08:00 a 23:00) con detección visual de choques.
4. **Legajo Académico:** Data table de alta densidad con filtros por estado, ordenación multicriterio, consulta de correlativas requeridas y exportación a CSV con formato compatible.
5. **Planificador Estratégico:** Proyección de tiempo restante según ritmo deseado (materias por cuatrimestre), con rutas optimizadas hacia el Título Intermedio y la Graduación final.

---

## 🚀 Publicación Gratuita en GitHub Pages

1. Crea un repositorio público en GitHub (por ejemplo, `carrera-tracker`).
2. Sube los archivos desde esta carpeta:
   ```bash
   git init
   git remote add origin https://github.com/TU_USUARIO/carrera-tracker.git
   git branch -M main
   git add .
   git commit -m "feat: initial commit carrera tracker"
   git push -u origin main
   ```
3. En GitHub: **Settings ➔ Pages ➔ Source: Deploy from a branch**, elige la rama `main` y la carpeta `/ (root)`.
4. El sitio quedará disponible públicamente en: `https://TU_USUARIO.github.io/carrera-tracker/`

---

## 📝 Actualización de Datos

Para modificar calificaciones, correlativas o nuevas materias cursadas, edita la planilla `Materias uni.xlsx` e inserta los datos correspondientes en el bloque de datos de `index.html`.
