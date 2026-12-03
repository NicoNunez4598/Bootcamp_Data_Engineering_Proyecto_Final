# Arquitectura técnica

## Diseño

Una única fuente pública: Overpass API (`https://overpass-api.de/api/interpreter`), con respuestas JSON y consultas históricas mediante Attic Data. El procesamiento batch semanal separa extracción, persistencia, transformación, consumo y controles.

| Capa | Responsabilidad |
|---|---|
| Landing | JSON original en S3, archivos inmutables por extracción, checkpoints y validación de respuesta |
| Bronze | Elementos OSM, metadatos de origen, JSON por elemento y log de ingesta |
| Silver | Tipado, normalización de marcas, deduplicación por objeto y timestamp, enriquecimiento provincial y disponibilidad nullable |
| Gold | Dimensiones conformadas, SCD2 y hechos periódicos |
| Views | Ocho vistas SQL para consumo analítico |
| Quality | Resultados de reglas, cuarentena y control de ejecuciones |

El catálogo `argentina_fuel` contiene los esquemas `raw`, `bronze`, `silver`, `gold`, `views` y `quality`. El volumen externo `raw.s3_landing` conecta el almacenamiento S3 con Unity Catalog. Ruta lógica: `/Volumes/argentina_fuel/raw/s3_landing/osm_elements/snapshot_date=YYYY-MM-DD/ingestion_date=YYYY-MM-DD/`.

## Extracción y transformación

La extracción actual combina estaciones y 24 jurisdicciones en una respuesta nacional. El backfill utiliza cuatro fechas (2020, 2022, 2024 y enero de 2026), dividido por jurisdicción para reducir timeouts. Se validan HTTP, JSON, ausencia de mensajes de error, claves y metadatos temporales; los reintentos son acotados. Los archivos exitosos se conservan y los checkpoints evitan repetir cargas completas.

Bronze utiliza MERGE insert-only por archivo, tipo e ID. Silver tipa coordenadas, fechas e identificadores, conserva tags y marcas originales, y normaliza variantes conocidas. Los valores desconocidos de combustible permanecen nulos. La asignación provincial aprovecha particiones históricas, coincidencias de coordenadas y consultas Overpass para pendientes. No se usa una segunda API. La deduplicación lógica no garantiza eliminar todos los duplicados físicos.

## Gold

La dimensión estación utiliza hash de atributos y claves sustitutas determinísticas. Los intervalos de vigencia son semiabiertos [valid_from, valid_to), con fin nulo para la última versión observada. La ausencia en un snapshot no cierra automáticamente una estación. La fact se vincula con la versión dimensional vigente en el momento de observación. MERGE condicional evita reescrituras innecesarias. Se evita particionar tablas pequeñas sin justificación; no se afirma una mejora de rendimiento por OPTIMIZE no medida.

## Orquestación

```mermaid
flowchart TD
 A[01 Inicio] --> B[02 Ingesta] --> C[03 Bronze] --> D[04 Calidad Bronze] --> E[05 Silver] --> F[06 Geografía] --> G[07 Calidad Silver]
 G --> H[08 Dimensiones]
 G --> I[09 SCD2]
 H --> J[10 Fact]
 I --> J
 J --> K[11 Calidad Gold] --> L[12 Calidad Views] --> M[13 Resumen global] --> N[14 Finalización]
 X[Fallo de cualquiera de las 14 tareas] -.-> Y[15 Registro de fallo]
```

El Job usa Serverless, cola habilitada y performance STANDARD. El run_id correlaciona controles y auditoría. Las tareas de calidad bloquean el avance ante fallos críticos. DDL, vistas y backfill son pasos de preparación, no tareas semanales. El manejador registra fallos, pero no revierte transacciones ya confirmadas ni garantiza aislamiento de publicación. La programación semanal está configurada; falta observar su primera ejecución automática.
