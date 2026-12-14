# Clasificación de diabetes (MCDI504 · Machine Learning I · Grupo 3)

Clasificación binaria supervisada sobre el conjunto Pima Indians Diabetes, con metodología KDD.

**Integrantes:** Christian Vásquez, Felipe Gutiérrez Castro, Rolando Donoso, Alfredo Abraham  
**Docente:** David Ruete

## Pregunta analítica
¿En qué medida las variables clínicas y demográficas permiten clasificar correctamente los resultados positivos y negativos de diabetes mediante técnicas de aprendizaje supervisado?

## Estructura
Este proyecto utiliza archivos .gitkeep en las carpetas vacías para que Git pueda incluirlas en el repositorio.

Git no realiza seguimiento de directorios vacíos de forma nativa. Por esta razón, se agrega un archivo .gitkeep como marcador de posición para mantener la estructura de carpetas necesaria para el proyecto.

Los archivos .gitkeep no tienen ninguna funcionalidad dentro de la aplicación y pueden permanecer vacíos. Su único propósito es conservar la organización del proyecto dentro del control de versiones.
- `F1/`: notebook, informe y bitácora de decisiones.
- `F2/`, `F3/`, `F4/`: fases siguientes.
- `data/raw/`: datos locales (no versionados).

## Ejecución
1. Copiar `pima-indians-diabetes-2.csv` en `data/raw/`.
2. `python -m venv .venv` y activarlo (Windows: `.venv\Scripts\activate`; Linux/macOS: `source .venv/bin/activate`).
3. `pip install -r requirements.txt`
4. `jupyter lab F1/F1_Definición.ipynb` y ejecutar todas las celdas desde un kernel limpio.

SHA-256 del CSV: `bce36494ed9af5d71a1a580924a4a25430f548a5f9eb6f655b401aaa0fd00ca7`

## Alcance
Fase 1: definición, exploración y preparación inicial. No se entrenan modelos. Uso académico; no es una herramienta diagnóstica. La licencia del CSV no está verificada.
