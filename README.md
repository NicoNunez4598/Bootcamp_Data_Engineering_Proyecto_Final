# Argentina Fuel & Geospatial Intelligence

Proyecto final de Data Engineering | Argentina | OpenStreetMap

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

```mermaid
flowchart LR
 A[Overpass API] --> B[AWS S3 Landing]
 B --> C[Bronze Delta]
 C --> D[Silver Delta]
 D --> E[Gold Star Schema]
 E --> F[8 vistas SQL]
 F --> G[AI/BI Dashboard]
```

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

## Modelo y operación

Modelo estrella con dimensiones de estación (SCD Type 2), fecha, jurisdicción y combustible. La tabla de hechos representa un objeto OSM por combustible y fecha de snapshot. La disponibilidad distingue sí, no explícito y desconocido. El Job contiene 15 tareas y está programado los lunes a las 06:00 de Argentina. La ejecución manual integral fue exitosa; la primera ejecución programada aún no fue validada.

## Dashboard

Cuatro páginas: Executive Overview, Brand Intelligence, Geospatial Intelligence y Fuel Intelligence. Permiten analizar evolución, presencia territorial, transiciones observadas y cobertura de información. Los filtros geográficos afectan el mapa; los filtros de combustible afectan el detalle territorial, no los KPI nacionales.

## Documentación

- [Arquitectura](DOCS/architecture.md)
- [Diccionario de datos](DOCS/data_dictionary.md)
- [Calidad y pruebas](DOCS/data_quality.md)
- [Resultados de negocio](DOCS/business_insights.md)
- [Implementación](DOCS/deployment.md)

## Fuente y limitaciones

Datos © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), bajo ODbL. Extracción mediante [Overpass API](https://wiki.openstreetmap.org/wiki/Overpass_API). Los objetos cartográficos no equivalen necesariamente a establecimientos físicos únicos. La cobertura depende de aportes comunitarios; una edición no prueba un cambio comercial real. Los indicadores no representan ventas, demanda ni participación de mercado por facturación. La API pública no ofrece disponibilidad garantizada.
