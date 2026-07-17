# Panel de Control de Incidencias — GRUPO 03

Dashboard estático en HTML para visualizar y filtrar incidencias de pruebas de software (casos de prueba e historias de usuario) del proyecto **GRUPO 03**.

## Vista previa

Panel oscuro/claro con KPIs, gráficos y filtros interactivos por proyecto, etapa de revisión y categoría.

## Características

- 📊 Gráficos interactivos con [Chart.js](https://www.chartjs.org/) y plugin de etiquetas de datos
- 🎛️ Filtros por **Proyecto**, **Etapa de Revisión** y **Categoría** (HU / CP)
- 🌗 Modo claro / oscuro
- 🔢 KPIs resumidos en el encabezado
- 📁 Datos cargados desde CSV exportado (Mantis/Jira-like)

## Estructura del proyecto

```
DISEÑO/
├── index.html                    # Dashboard principal
├── dashboard.html                # Copia del dashboard
├── F_PANDURO_7936_G3 (1).csv     # Dataset de incidencias
└── .gitignore
```

## Uso

Abrí `index.html` directamente en el navegador — no requiere servidor ni instalación:

```bash
start index.html   # Windows
```

## Tecnologías

- HTML5 + CSS3 (sin frameworks)
- JavaScript vanilla
- Chart.js 4.4.4
- chartjs-plugin-datalabels 2.2.0

## Datos

El archivo CSV contiene el detalle de incidencias: proyecto, prioridad, gravedad, estado, resolución, etapa de revisión, tipo (HU/CP), tester y programador asignado, entre otros campos.
