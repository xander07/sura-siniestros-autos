# Análisis de Riesgo de Siniestros de Autos en Colombia (Databricks Lakehouse)

Solución de Ingeniería de Datos construida sobre **Databricks Free Edition** con arquitectura **Medallion (Bronze, Silver, Gold)**, **Delta Lake** y **Unity Catalog** para analizar el riesgo de siniestros de autos en Colombia enriquecido con variables climáticas históricas.

---

## Arquitectura y Stack Tecnológico

* **Plataforma:** Databricks Free Edition (Serverless Compute + Unity Catalog + AI/BI Dashboards).
* **Procesamiento y Almacenamiento:** PySpark + Delta Lake (`MERGE INTO` para garantizar idempotencia transaccional y trazabilidad vía `DeltaTable.history(1)`).
* **Fuentes de datos:**
  * **Batch (Unity Catalog Volume):** `siniestros_autos.csv`, `polizas_autos.csv` y `talleres.csv` (datos sintéticos almacenados fuera del repositorio en `/Volumes/workspace/default/raw_datos/`).
  * **API Pública (Open-Meteo):**
    * *Geocoding API:* resolución dinámica de coordenadas (`lat`, `lon`) para ciudades de Colombia con caché persistente en `bronze.ciudades_coordenadas`.
    * *Historical Weather Archive API:* precipitación diaria, temperatura máxima y código climático por ciudad y fecha de ocurrencia, con manejo de reintentos (*exponential backoff*), *timeouts* y *rate limits* (`429`).

---

## Estructura del Repositorio

```text
sura-de-siniestros-autos/
├── notebooks/
│   ├── 00_setup.ipynb                   # Creación de schemas (bronze, silver, gold) y Volume
│   ├── 01_bronze_ingestion_batch.ipynb  # Ingesta batch idempotente de CSV con conciliación de conteos
│   ├── 02_bronze_ingestion_api.ipynb    # Geocoding dinámico + clima histórico Open-Meteo (resiliente)
│   ├── 03_silver_transformations.ipynb  # Limpieza, estandarización, late-arriving data y señales de riesgo
│   ├── 04_gold_modeling.ipynb           # Tabla de hechos (fact_siniestros) y vista analítica de negocio
│   ├── 05_test_idempotency.ipynb        # Suite automatizada: 2 ejecuciones consecutivas sin duplicados
│   └── 06_bonus_agent_prototype.ipynb   # Bonus: prototipo de Agente de Onboarding y Schema Drift (HITL)
├── docs/
│   └── ENTREGA.pdf                      # Presentación ejecutiva (máx. 5 diapositivas)
├── AI_LOG.md                            # Registro transparente de uso de IA y decisiones técnicas
├── README.md
└── .gitignore                           # Excluye explícitamente datos/ y *.csv