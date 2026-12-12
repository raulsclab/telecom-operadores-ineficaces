# Identificación de operadores ineficaces – Telecom (CallMeMaybe)

Proyecto final del bootcamp de **Data Analyst de TripleTen**.

## Problema
CallMeMaybe es un servicio de telefonía virtual que quiere detectar a los **operadores ineficaces** de sus centros de llamadas para mejorar la atención a sus clientes.

## Datos
- Más de **53,000 registros** diarios de llamadas de **1,092 operadores** y 290 clientes.
- Tablas de llamadas (dirección, interna/externa, llamadas perdidas, duración, tiempo de espera) y de clientes (plan tarifario, fecha de alta).

## Qué hice
1. **Limpieza y preprocesamiento:** duplicados, valores ausentes, conversión de fechas y cálculo del tiempo de espera.
2. **Análisis exploratorio:** volumen de llamadas por semana, distribución por dirección y tipo, valores atípicos.
3. **Métricas de eficiencia por operador:** tasa de llamadas entrantes perdidas, tiempo promedio de espera y llamadas salientes por día.
4. **Umbrales** (percentiles 90/90/10) para marcar a los operadores ineficaces.
5. **Pruebas de hipótesis** (Mann-Whitney y Kruskal-Wallis) para validar las diferencias entre grupos y planes.

## Resultados
- **139 de 801 operadores evaluados (17.4 %)** quedaron marcados como ineficaces en al menos un criterio.
- Las diferencias entre operadores eficaces e ineficaces son estadísticamente significativas.
- Recomendaciones: seguimiento de los operadores marcados, revisión de la carga de trabajo y monitoreo continuo con un dashboard.

## Entregables
- 📓 Notebook: [`operadores_ineficaces.ipynb`](operadores_ineficaces.ipynb)
- 📊 Dashboard en Tableau Public: [ver dashboard](https://public.tableau.com/app/profile/raul.campos8138/viz/TelecomCallMeMaybe-Operadores/TelecomCallMeMaybe-Llamadas)
- 📑 Presentación (PDF): [ver en Google Drive](https://drive.google.com/file/d/1RUnj8x2t52jGcVYz-o1MMB4OuoEdJui9/view?usp=sharing)

## Herramientas
Python · pandas · NumPy · SciPy · Matplotlib · Seaborn · Tableau

---
**Raúl Serapio Campos** · Data Analyst · [LinkedIn](https://www.linkedin.com/in/raul-serapio-campos-6250ba24a/) · raul.serapio.campos@gmail.com
