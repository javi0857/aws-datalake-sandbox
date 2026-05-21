---
name: s3-partitioning
description: Use when designing S3 raw/processed/curated buckets and date-based key partitioning.
---

# S3 Partitioning

Usar cuando:
- Se disena almacenamiento por capas.
- Se suben objetos a S3 con estructura de particiones.

Convencion recomendada:
- Buckets: `datalake-raw`, `datalake-processed`, `datalake-curated`
- Keys: `year=YYYY/month=MM/day=DD/<archivo>.json`

Checklist:
1. Crear buckets requeridos.
2. Implementar upload/list/download.
3. Aplicar particionado por fecha en la key.
4. Validar listado de objetos por prefijo.

Definition of done:
- Objetos en `raw` con particiones correctas.
- Funciones basicas S3 operativas.
