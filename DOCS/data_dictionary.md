# Diccionario de datos

Catálogo: `argentina_fuel`. Tipos Spark SQL. Las claves indicadas son lógicas, verificadas mediante controles de calidad, no restricciones físicas de integridad referencial.

## Bronze y Silver

| Tabla | Grano | Campos principales |
|---|---|---|
| bronze.osm_elements | archivo + tipo + ID | osm_type, osm_id, osm_version, osm_changeset, osm_timestamp, latitude, longitude, center_latitude, center_longitude, tags, raw_json (STRING); snapshot_date, snapshot_timestamp, snapshot_type, extraction_scope, extraction_province, source_timestamp, source_file, run_id, source_system (STRING); ingestion_timestamp (TIMESTAMP), ingestion_date (STRING) |
| bronze.ingestion_log | intento de ingesta por archivo | run_id, dataset_name, source_file, target_table, status, error_message (STRING); execution_start/end (TIMESTAMP); records_read/written/rejected (BIGINT) |
| silver.osm_elements | osm_key + snapshot_timestamp | osm_key, osm_type, entity_type, snapshot_type (STRING); osm_id, osm_version, osm_changeset (BIGINT); osm_updated_at, snapshot_timestamp (TIMESTAMP); snapshot_date (DATE) |

Campos adicionales de Silver:

| Grupo | Campos | Tipo |
|---|---|---|
| Identidad comercial | station_name, brand_original, brand_normalized, operator_original, operator_normalized | STRING |
| Coordenadas | latitude, longitude | DOUBLE |
| Ubicación | province_code, province_name, province_assignment_method, city, street, house_number, postal_code | STRING |
| Combustibles | fuel_octane_95, fuel_octane_98, fuel_diesel, fuel_diesel_g2, fuel_cng, fuel_lpg | BOOLEAN nullable |
| Servicios | self_service, compressed_air, payment_credit_cards, payment_debit_cards, payment_cash | BOOLEAN nullable |
| Horarios y administración | opening_hours, iso3166_2 | STRING |
| Nivel administrativo | admin_level | INT |
| Tags | tags | MAP<STRING,STRING> |
| Calidad | is_valid_coordinates, is_brand_informed, is_operator_informed, is_province_assigned, is_potential_duplicate | BOOLEAN |
| Linaje | extraction_scope, extraction_province, source_file, source_system, run_id | STRING |
| Auditoría | source_timestamp, ingestion_timestamp, silver_processed_at | TIMESTAMP |
| Fecha de ingesta | ingestion_date | DATE |

## Gold: modelo estrella

| Tabla | Clave lógica | Grano | Filas validadas |
|---|---|---|---:|
| dim_province | province_sk | jurisdicción (incluye desconocida) | 25 |
| dim_date | date_sk | día calendario | 2.557 |
| dim_fuel | fuel_sk | tipo de combustible | 6 |
| dim_station | station_sk | versión de objeto OSM | 11.566 |
| fact_station_fuel_snapshot | osm_key + snapshot_date + fuel_sk | objeto, día de snapshot y combustible | 213.576 |

### Dimensiones

- `dim_province`: province_sk BIGINT; province_code, province_name STRING; created_at, updated_at TIMESTAMP.
- `dim_date`: date_sk INT; full_date DATE; year, quarter, month, day, day_of_week INT; month_name, day_name STRING; is_weekend BOOLEAN.
- `dim_fuel`: fuel_sk BIGINT; fuel_code, fuel_name, fuel_category, osm_tag STRING; created_at, updated_at TIMESTAMP.
- `dim_station`: station_sk, osm_id BIGINT; osm_key, osm_type, station_name, brand_normalized, operator_normalized, city, street, house_number, postal_code, opening_hours, attribute_hash STRING; latitude, longitude DOUBLE; valid_from, valid_to, created_at, updated_at TIMESTAMP; is_current BOOLEAN.

### Tabla de hechos

| Campo | Tipo | Significado |
|---|---|---|
| station_sk | BIGINT | FK a versión histórica de estación |
| province_sk | BIGINT | FK a jurisdicción |
| date_sk | INT | FK a fecha |
| fuel_sk | BIGINT | FK a combustible |
| osm_key | STRING | Identificador natural tipo:id |
| snapshot_date | DATE | Fecha de observación |
| snapshot_timestamp | TIMESTAMP | Instante de observación |
| snapshot_type | STRING | Tipo de snapshot |
| fuel_available | INT nullable | 1 sí, 0 no explícito, NULL desconocido |
| is_availability_informed | BOOLEAN | Disponibilidad informada |
| province_assignment_method | STRING | Método de asignación territorial |
| created_at, updated_at | TIMESTAMP | Auditoría |

## Vistas

`vw_station_snapshot`, `vw_market_overview`, `vw_brand_presence`, `vw_province_distribution`, `vw_fuel_availability`, `vw_brand_transitions`, `vw_station_geospatial`, `vw_geographic_opportunities`.

## Auditoría

`quality.quality_results`: regla, capa, tabla, run_id, métricas, estado, severidad y duración. `quality.rejected_records`: registro rechazado, motivo, origen, estado de resolución y JSON. `quality.pipeline_control`: ejecución, estado, etapa, fechas, conteos de calidad y error. El DDL del repositorio es la referencia ejecutable para los esquemas completos.
