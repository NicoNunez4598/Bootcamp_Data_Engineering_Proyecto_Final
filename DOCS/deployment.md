# Implementación y ejecución

## Requisitos

Databricks con Serverless, Unity Catalog, acceso a AWS S3 mediante una storage credential y external location autorizadas, conectividad HTTPS a Overpass, y permisos de creación de tablas, volumen, Job y dashboard. Configurar credenciales fuera de GitHub. La disponibilidad de estas capacidades depende del entorno.

## Instalación inicial

1. Clonar el repositorio en un Git Folder o importar los notebooks a un workspace.
2. Configurar bucket, IAM, storage credential y external location con permisos mínimos. Adaptar la ubicación S3 en `00_DDL/02_create_external_volume` a la infraestructura propia.
3. Ejecutar los seis notebooks de `00_DDL` en orden numérico.
4. Ejecutar `01_ETL/01_ingestion_osm` y, para reproducir la historia, `02_ingestion_historical_backfill`. Respetar límites de la API; evitar repetir extracciones ya persistidas.
5. Ejecutar `03_etl_bronze`, `04_etl_silver`, `05_geographic_enrichment`, `06_etl_gold_dimensions`, `07_etl_gold_scd2` y `08_etl_gold_fact`.
6. Crear las vistas con `02_VIEWS/01_create_analytical_views`.
7. Configurar el Job a partir de `JOBS/job_fuel_pipeline.yml`, ajustando rutas al workspace real. Es una configuración de referencia exportada, no un despliegue portable probado.
8. Ejecutar el Job manualmente y verificar las 40 reglas con un mismo run_id, además de `quality.pipeline_control`.
9. Importar `DASHBOARD/fuel_intelligence.lvdash.json`, seleccionar warehouse y verificar permisos, datasets y filtros. La reimportación en otro workspace no fue probada.

## Operación

Programación: lunes 06:00, zona America/Buenos_Aires. El backfill y DDL no se repiten semanalmente. Ante fallo, revisar logs de tarea, `bronze.ingestion_log`, `quality.quality_results` y `quality.pipeline_control`. Corregir la causa antes de reintentar; no borrar Landing ni tablas para solucionar un timeout. Evitar ejecuciones simultáneas y revisar estados RUNNING huérfanos si hay cancelaciones.

```sql
SELECT * FROM argentina_fuel.quality.pipeline_control ORDER BY execution_start DESC;
SELECT snapshot_date, COUNT(*) AS fact_rows, COUNT(DISTINCT osm_key) AS mapped_objects
FROM argentina_fuel.gold.fact_station_fuel_snapshot GROUP BY snapshot_date ORDER BY snapshot_date;
```

## Pendientes y seguridad

Primera ejecución programada, prueba real de cuarentena, validación de despliegue en otro workspace y auditoría de información privada del repositorio. El registro de fallo no implementa rollback global. No publicar tokens, claves AWS, rutas personales, salidas sensibles ni datos crudos sin revisar licencia y privacidad.
