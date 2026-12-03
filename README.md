# Argentina Fuel & Geospatial Intelligence

**Proyecto final de Data Engineering · Argentina · OpenStreetMap**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?logo=apachespark&logoColor=white) ![Databricks](https://img.shields.io/badge/Databricks-FF3621?logo=databricks&logoColor=white) ![Delta Lake](https://img.shields.io/badge/Delta%20Lake-003366) ![AWS S3](https://img.shields.io/badge/AWS-S3-232F3E)

Pipeline batch de inteligencia territorial para analizar la presencia de marcas, la evolución histórica y la oferta registrada de combustibles en estaciones de servicio. Integra una API pública con AWS S3, Databricks Serverless y Delta Lake, desde la ingesta hasta un dashboard analítico.

## Resultados validados

| Indicador | Resultado |
|---|---:|
| Objetos OSM de estaciones, 01/12/2026 | 6.060 |
| Jurisdicciones | 24 |
| Marcas identificadas (sin bandera blanca ni desconocidas) | 35 |
| Registros clasificados como bandera blanca | 1.728 (28,51%) |
| Snapshots | 6 |
| Filas de hechos | 213.576 |
| Versiones SCD2 | 11.566 |
| Versiones históricas | 4.429 |
| Calidad integral | 40/40 PASS |
| Idempotencia Gold | 5/5 tablas sin diferencias |

## Arquitectura y tecnologías

![Arquitectura de datos](IMAGES/architecture.png)

Python y requests para extracción; PySpark y Spark SQL para transformación; Unity Catalog y Delta Lake para almacenamiento y gobierno; Lakeflow Jobs para orquestación; GitHub para versionado. No se utiliza Pandas en el pipeline.

## Organización

| Directorio | Función |
|---|---|
| `00_DDL` | Creación de catálogo, volumen y tablas |
| `01_ETL` | Ingesta actual, backfill, Bronze, Silver, enriquecimiento y Gold |
| `02_VIEWS` | Vistas analíticas |
| `03_QUALITY` | Framework, controles por capa y resumen global |
| `04_ORCHESTRATION` | Inicio, cierre y gestión de fallos |
| `JOBS` | [Configuración del Job](JOBS/job_fuel_pipeline.yml) |
| `DASHBOARD` | [Definición AI/BI](DASHBOARD/fuel_intelligence.lvdash.json) |
| `DOCS` | Documentación técnica |
| `IMAGES` | Diagramas de arquitectura, modelo y orquestación |

## Modelo dimensional

![Modelo dimensional Gold](IMAGES/dimensional_model.png)

Modelo estrella con dimensiones de estación (SCD Type 2), fecha, jurisdicción y combustible. La tabla de hechos representa un objeto OSM por combustible y fecha de snapshot. La disponibilidad distingue sí, no explícito y desconocido. 

### SCD Type 2: ejemplo observado

El objeto `node:272165691` conserva una versión ESSO desde el snapshot de 2020 hasta el de 2024 y una versión PUMA desde 2024. Las fechas representan observaciones, no fechas comerciales efectivas.

## Orquestación

![Flujo de Lakeflow Jobs](IMAGES/pipeline_workflow.png)

El Job contiene 15 tareas y está programado los lunes a las 06:00 de Argentina. La ejecución manual integral fue exitosa; la primera ejecución programada aún no fue validada.

## Evidencia de ejecución

| Prueba | Resultado |
|---|---|
| Ejecución integral manual (01/12/2026 UTC) | SUCCESS · 12 min 18 s |
| Bronze / Silver / Gold / Views | 4 / 12 / 16 / 8 controles aprobados |
| Reprocesamiento Gold | 227.730 filas en cinco tablas, sin diferencias mediante `exceptAll` bidireccional |
| Manejo de fallos | Simulación manual registrada como TEST_FAILED; fallo integral orquestado aún no probado |

## Dashboard

Cuatro páginas: Executive Overview, Brand Intelligence, Geospatial Intelligence y Fuel Intelligence. Permiten analizar evolución, presencia territorial, transiciones observadas y cobertura de información. Los filtros geográficos afectan el mapa; los filtros de combustible afectan el detalle territorial, no los KPI nacionales.

### Páginas analíticas

| Página | Objetivo |
|---|---|
| Executive Overview | Indicadores nacionales y evolución histórica |
| Brand Intelligence | Presencia competitiva y cambios observados de marca |
| Geospatial Intelligence | Mapa, distribución provincial y presencia independiente |
| Fuel Intelligence | Oferta registrada y cobertura de información |

[Definición exportada del dashboard](DASHBOARD/fuel_intelligence.lvdash.json) · 18 datasets SQL.

## Documentación

- [Arquitectura](DOCS/architecture.md)
- [Diccionario de datos](DOCS/data_dictionary.md)
- [Calidad y pruebas](DOCS/data_quality.md)
- [Resultados de negocio](DOCS/business_insights.md)
- [Implementación](DOCS/deployment.md)

## Reproducción

Consultar la [guía de implementación](DOCS/deployment.md) para configurar el volumen externo, ejecutar los DDL, completar el backfill y desplegar el Job y el dashboard. Las rutas del Job deben adaptarse al workspace de destino. No se ha validado un despliegue completo en un segundo workspace.

## Fuente y limitaciones

Datos © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), bajo ODbL. Extracción mediante [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API). Los objetos cartográficos no equivalen necesariamente a establecimientos físicos únicos. La cobertura depende de aportes comunitarios; una edición no prueba un cambio comercial real. Los indicadores no representan ventas, demanda ni participación de mercado por facturación. La API pública no ofrece disponibilidad garantizada.


## Evidencias visuales del dashboard

### Executive Overview

![Executive Overview](IMAGES/executive_overview.png)

### Brand Intelligence

![Brand Intelligence](IMAGES/brand_intelligence.png)

- 883 cambios de bandera observados.
- 830 objetos OSM con cambios de marca.
- YPF representa el 31,37% de los registros mapeados.

### Geospatial Intelligence

![Geospatial Intelligence](IMAGES/geospatial_intelligence.png)

### Fuel Intelligence

![Fuel Intelligence](IMAGES/fuel_intelligence.png)

- 6 tipos de combustibles analizados.
- 43,85% de cobertura de información.

## Evidencias técnicas

### Ejecución integral del pipeline

![Pipeline Success](IMAGES/pipeline_success.png)

Ejecución manual satisfactoria en 12 minutos y 18 segundos.

### Data Quality

![Quality Results](IMAGES/quality_results.png)

Resumen visual de los resultados SQL del run
291091954642409.

| Capa | Controles | Aprobados | Fallidos |
|---|---:|---:|---:|
| Bronze | 4 | 4 | 0 |
| Silver | 12 | 12 | 0 |
| Gold | 16 | 16 | 0 |
| Views | 8 | 8 | 0 |
| **Total** | **40** | **40** | **0** |

### Validación de idempotencia Gold

Comparación mediante Delta Time Travel (versión 2)
y exceptAll bidireccional contra las tablas reprocesadas.

| Tabla | Antes | Después | Diferencias | Estado |
|---|---:|---:|---:|---|
| dim_province | 25 | 25 | 0 | PASS |
| dim_date | 2557 | 2557 | 0 | PASS |
| dim_fuel | 6 | 6 | 0 | PASS |
| dim_station | 11566 | 11566 | 0 | PASS |
| fact_station_fuel_snapshot | 213576 | 213576 | 0 | PASS |
| **Total** | **227730** | **227730** | **0** | **PASS** |

El reprocesamiento probado no produjo registros
agregados, eliminados ni modificados.
