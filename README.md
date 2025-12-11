README – Proyecto de Análisis de Ventas en Power BI


Este proyecto corresponde al laboratorio práctico de Power BI, cuyo objetivo principal es aplicar técnicas de transformación de datos, modelado relacional y diseño de visualizaciones interactivas para construir un panel de control profesional orientado al análisis de ventas y rendimiento comercial.

El informe final incluye un proceso completo de ETL, la creación de un modelo de datos estructurado, medidas DAX esenciales y un dashboard interactivo diseñado para facilitar la toma de decisiones basadas en datos.

Objetivo del Laboratorio

Aplicar los conocimientos de Power BI Desktop para transformar datos crudos, modelar un esquema relacional (estrella o copo de nieve) y desarrollar un dashboard interactivo que permita analizar métricas clave del negocio y apoyar decisiones informadas.

Requerimientos Técnicos

Entorno: Power BI Desktop

Repositorio: GitHub (público)

Archivos entregados:

Reporte final en formato .pbix

Documento en PDF explicando el proceso de ETL y el modelo de datos

Consigna del Trabajo

Elaborar un informe profesional de Power BI enfocado en el análisis de ventas y rendimiento comercial, utilizando datos proporcionados o generados por el estudiante. El trabajo debe incluir las fases de ETL, modelado, cálculos DAX y diseño visual del dashboard.

1. Extracción, Transformación y Carga (ETL)
Fuentes de Datos

El proyecto utiliza al menos tres fuentes de datos distintas, conectadas mediante Power BI Desktop.

Transformaciones en Power Query

Durante el proceso de limpieza y preparación de datos se realizaron al menos tres transformaciones significativas, tales como:

Renombrado y estandarización de columnas

Cambio de tipos de datos

Eliminación de errores o filas nulas

Combinación y anexado de consultas

Creación de columnas condicionales

Limpieza de Datos

Se garantizó que las tablas cargadas al modelo estuvieran libres de inconsistencias, valores nulos en claves y registros duplicados, asegurando su integridad para el modelado relacional.

2. Modelado de Datos
Estructura del Modelo

El modelo se construyó utilizando un esquema Estrella/Copo de Nieve, con una tabla de Hechos central de ventas y múltiples tablas de Dimensiones.

Cardinalidad y Relaciones

Relaciones correctamente definidas (1:M, M:1)

Dirección del filtro cruzado configurada según las necesidades analíticas

Integridad referencial verificada entre tablas

Inteligencia de Tiempo

Se creó una Tabla de Calendario (Date Table) con funciones DAX, marcada como tabla de fecha y relacionada con la tabla de hechos para permitir cálculos de inteligencia temporal.

3. Medidas DAX y KPIs

Se desarrollaron al menos tres medidas DAX explícitas, utilizadas para generar KPIs y visualizaciones clave.
Ejemplos:

Total de Ventas

Cantidad Vendida

Ventas YTD (Year-to-Date)

Estas medidas permiten analizar tendencias, comparar períodos y evaluar el rendimiento del negocio.

4. Diseño del Dashboard

El informe contiene una única página principal con diseño profesional, cumpliendo los requisitos visuales del laboratorio.

Visuales Incluidos

Mapa (de puntos o coroplético) mostrando ventas por ciudad o país

Gráfico de barras/columnas

Gráfico de líneas para tendencias

Tarjetas KPI

Otros visuales complementarios

Segmentación

Incluye un panel de segmentadores (slicers) que permite filtrar la información por al menos dos dimensiones relevantes.

Interactividad

Todos los elementos visuales están vinculados entre sí mediante interacciones, permitiendo filtros cruzados al seleccionar valores.
