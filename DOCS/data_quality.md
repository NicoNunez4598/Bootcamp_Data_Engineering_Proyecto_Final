# Data Quality y validación

El framework registra cada evaluación por run_id, regla, capa, severidad, cantidad evaluada y fallida, valor esperado y real. Los errores críticos detienen el flujo. Existe una tabla de cuarentena para registros rechazados; no se afirma haber probado una cuarentena real con datos corruptos.

| Capa | Reglas | Controles |
|---|---:|---|
| Bronze | 4 | BR001 duplicados; BR002 obligatorios; BR003 reconciliación con log; BR004 jurisdicciones y estaciones por snapshot |
| Silver | 12 | SL001 unicidad; SL002 coordenadas; SL003 tipos y claves; SL004 jurisdicción; SL005 marca; SL006 operador; SL007A–F cobertura de seis combustibles |
| Gold | 16 | GL001A–D claves dimensionales; GL002A–D referencias; GL003 grano fact; GL004 una versión actual; GL005 intervalos; GL006 continuidad; GL007 referencia temporal; GL008 seis combustibles; GL009 medidas; GL010 reconciliación Silver–Gold |
| Views | 8 | VW001–VW008 reconciliación de las ocho vistas con sus fuentes |
| Total | 40 | 40 PASS en ejecución integral |

Umbrales de cobertura Silver: marca 95%, operador 75%; combustibles 95 octanos 65%, 98 octanos 60%, diésel 60%, diésel G2 20%, GNC 35%, GLP 1%. Son umbrales de información, no disponibilidad comercial.

## Evidencia de ejecución

Run integral manual del 01/12/2026: SUCCESS, 40 aprobados, 0 fallidos, 0 advertencias, 0 rechazados. Duración registrada en control: 8m37,715s; duración total observada del Job: 12m18s. La prueba manual controlada de fallo registró TEST_FAILED ante un timeout simulado; no equivale a un fallo real de extremo a extremo.

## Idempotencia Gold

Se reprocesaron los tres notebooks Gold sin nueva ingesta. Se comparó cada tabla contra su versión Delta 2 mediante `exceptAll` en ambos sentidos, incluyendo auditoría.

| Tabla | Antes | Después | Diferencias |
|---|---:|---:|---:|
| dim_province | 25 | 25 | 0 |
| dim_date | 2557 | 2557 | 0 |
| dim_fuel | 6 | 6 | 0 |
| dim_station | 11566 | 11566 | 0 |
| fact_station_fuel_snapshot | 213576 | 213576 | 0 |

Total: 227.730 filas comparadas, cinco tablas PASS. Después del reprocesamiento, Gold obtuvo nuevamente 16/16 PASS, sin errores ni advertencias. Esta prueba demuestra idempotencia para la entrada evaluada, no para todas las posibles correcciones históricas o ejecuciones concurrentes.
