# telecom-analysis

📡 ConnectaTel — Análisis de Clientes
Análisis exploratorio de comportamiento de clientes para una empresa de telecomunicaciones en Latinoamérica.
![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-2.x-150458?logo=pandas&logoColor=white)
![Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)
![Status](https://img.shields.io/badge/Estado-Completado-brightgreen)
---
🎯 Objetivo del proyecto
Evaluar el comportamiento de los clientes de ConnectaTel a partir de datos registrados hasta 2024. El análisis cubre limpieza de datos, estadísticas descriptivas, detección de outliers y segmentación de clientes, con el fin de:
Identificar patrones de consumo por tipo de plan y perfil de usuario
Detectar comportamientos atípicos que impacten la operación
Apoyar estrategias de retención basadas en segmentos reales
Proponer mejoras en los planes ofrecidos por la empresa
---
📂 Datasets utilizados
Archivo	Descripción
`plans.csv`	Planes disponibles: precio, minutos incluidos, GB y costos por excedente
`users_latam.csv`	Clientes: edad, ciudad, fecha de registro, plan asignado y estado de churn
`usage.csv`	Uso real por evento: tipo (llamada/mensaje), duración y fecha
> Los archivos deben ubicarse en la carpeta `/datasets/` o ajustar la ruta en el notebook.
---
🧩 Etapas del análisis
Paso	Descripción
Paso 1	Carga y exploración inicial de los tres datasets
Paso 2	Identificación de problemas de calidad: nulos, sentinels y fechas fuera de rango
Paso 3	Limpieza: corrección de `age=-999`, `city="?"` y fechas futuras (año 2026)
Paso 4	Agregación de uso por usuario (mensajes, llamadas, minutos) y resumen estadístico
Paso 5	Visualización de distribuciones e identificación de outliers con histogramas y boxplots
Paso 6	Segmentación por edad (Joven / Adulto / Adulto Mayor) y nivel de uso (Bajo / Medio / Alto)
Paso 7	Insight ejecutivo: conclusiones accionables para el negocio
---
🚀 Cómo ejecutar el notebook
Opción A — Google Colab (recomendado)
Abre Google Colab y sube el archivo `.ipynb` desde Archivo → Subir notebook.
Sube los archivos CSV desde el panel lateral (icono de carpeta → icono de subida) dentro de una carpeta llamada `datasets/`.
Ejecuta todas las celdas en orden: Entorno de ejecución → Ejecutar todo (`Ctrl+F9`).
Las librerías requeridas (`pandas`, `numpy`, `matplotlib`, `seaborn`) vienen preinstaladas en Colab.
Opción B — Ejecución local
Clona el repositorio
```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git
   cd tu-repositorio
   ```
Instala las dependencias
```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
Abre el notebook
```bash
   jupyter notebook S7_Version-Estudiante-Project-ConnectaTel.ipynb
   ```
> Asegúrate de que los archivos CSV estén en la carpeta `/datasets/` relativa al notebook.
---
🔁 Guía de reproducción
Para reproducir el análisis de principio a fin:
Coloca los tres archivos CSV en `/datasets/`
Ejecuta las celdas en orden secuencial (Pasos 1 al 7)
Cada sección incluye comentarios explicativos y celdas de verificación
Los gráficos se generan automáticamente con `matplotlib` y `seaborn`
Las conclusiones del Paso 7 resumen los hallazgos principales
---
🛠️ Librerías utilizadas
`pandas` — manipulación y limpieza de datos
`numpy` — operaciones numéricas y segmentación condicional
`matplotlib` — visualizaciones base
`seaborn` — histogramas y boxplots con agrupación por plan
---
Proyecto desarrollado como parte del Sprint 7 — TripleTen Latam · Datos registrados hasta 2024
