# 📊 Tasas de Interés — Colombia

Aplicación web interactiva desarrollada en **R Shiny** para el análisis y modelado de las tasas de interés de colocación en Colombia (1998–2025), con modelos ARIMA, análisis exploratorio de datos y visualizaciones dinámicas.

---

## 🖥️ Vista previa

> App con tema **Obsidian Gold** — fondo oscuro con acentos dorados, gráficas interactivas con Plotly y navegación por secciones.

---

## 📁 Estructura del proyecto

```
shiny_tasas/
├── global.R              # Carga de librerías, datos y modelos precalculados
├── ui.R                  # Interfaz: navbar + filtro global de fecha
├── server.R              # Registro de todos los módulos
├── requirements.R        # Instalación automática de paquetes
├── data/
│   └── tasas_interes.xlsx
├── model/
│   └── train_model.R
├── modules/
│   ├── mod_introduccion.R
│   ├── mod_contexto.R
│   ├── mod_problema.R
│   ├── mod_objetivos.R
│   ├── mod_marco_teorico.R
│   ├── mod_metodologia.R
│   ├── mod_resultados.R
│   ├── mod_arima.R
│   ├── mod_prediccion.R
│   ├── mod_conclusiones.R
│   └── mod_limitaciones.R
└── www/
    ├── custom.css
    ├── poppins.css
    └── fix_dropdown.js
```

---

## ⚙️ Requisitos

- **R** ≥ 4.2.0 → [https://cran.r-project.org](https://cran.r-project.org)
- **RStudio** (recomendado) → [https://posit.co/download/rstudio-desktop](https://posit.co/download/rstudio-desktop)

### Paquetes de R necesarios

```r
shiny, shinyWidgets, plotly, ggplot2, dplyr, tidyr,
lubridate, readxl, DT, ggcorrplot, tseries, zoo, forecast
```

---

## 🚀 Instalación y ejecución paso a paso

### 1. Clonar el repositorio

Abre una terminal (o Git Bash en Windows) y ejecuta:

```bash
git clone https://github.com/TU_USUARIO/TU_REPOSITORIO.git
```

O descarga el ZIP desde GitHub → **Code → Download ZIP** y descomprímelo.

### 2. Abrir el proyecto en RStudio

Navega a la carpeta del proyecto:

```
C:/Users/DEYVYS MARIA VALDES/Documents/DATAVIZ/shiny_tasas_colombia_v39/shiny_tasas
```

Abre cualquiera de los archivos `.R` en RStudio, o ve a **File → Open Project** si tienes un `.Rproj`.

### 3. Instalar los paquetes

En la consola de RStudio ejecuta:

```r
source("requirements.R")
```

Esto instala automáticamente todos los paquetes necesarios si aún no los tienes.

### 4. Correr la aplicación

En la consola de RStudio:

```r
shiny::runApp()
```

O abre `ui.R` o `server.R` y haz clic en el botón **Run App** que aparece en la esquina superior derecha del editor.

La app abrirá en tu navegador en `http://127.0.0.1:PUERTO`.

---

## 📌 Secciones de la app

| Sección | Contenido |
|---|---|
| **Introducción** | Presentación del proyecto |
| **Contexto** | Marco económico de las tasas en Colombia |
| **Problema** | Planteamiento del problema de investigación |
| **Objetivos** | Objetivo general y específicos |
| **Marco Teórico** | Fundamentos de series de tiempo y ARIMA |
| **Metodología** | Proceso de análisis y modelado |
| **Resultados EDA** | Análisis exploratorio, ACF/PACF, pruebas ADF y KPSS |
| **ARIMA** | Grid search, comparación de modelos, predicciones y análisis de residuos |
| **Conclusiones** | Hallazgos y recomendaciones |

---

## 📊 Datos

- **Fuente:** Banco de la República de Colombia
- **Serie:** Tasas de interés de colocación (Consumo, Tesorería, Ordinarios, Preferenciales, Total)
- **Período:** Abril 1998 — Agosto 2025
- **Archivo:** `data/tasas_interes.xlsx` — hoja *"Series de datos"*

---

## 🤖 Modelos ARIMA evaluados

Los modelos se precalculan en `global.R` al iniciar la app para no recalcular en cada sesión:

| Modelo | Descripción |
|---|---|
| ARIMA(1,1,0) | AR de orden 1 con diferenciación |
| ARIMA(0,1,1) | MA de orden 1 con diferenciación |
| ARIMA(0,1,3) | MA de orden 3 con diferenciación — **mejor AIC** |

La selección se hace por **Grid Search sobre AIC**, evaluando combinaciones p = 0:3, d = 0:1, q = 0:3.

---

## 🛠️ Tecnologías

- [R](https://cran.r-project.org) + [Shiny](https://shiny.posit.co)
- [Plotly for R](https://plotly.com/r/) — gráficas interactivas
- [forecast](https://pkg.robjhyndman.com/forecast/) — modelos ARIMA
- [DT](https://rstudio.github.io/DT/) — tablas interactivas
- [tseries](https://cran.r-project.org/package=tseries) — pruebas ADF y KPSS

---

## 👩‍💻 AutorES

**JESUS BARRIOS Y JACOBO LONDOÑO**
Proyecto de análisis de tasas de colocacion Banco De La Republica — Colombia, 2025
