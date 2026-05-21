---
name: lambda-validation
description: Use when implementing Lambda ingestion validation and routing valid/invalid files across buckets.
---

# Lambda Validation

Usar cuando:
- Se procesa evento S3 en Lambda.
- Se valida JSON de entrada y se enruta por resultado.

Patron:
1. Leer evento (bucket/key).
2. Descargar y validar campos obligatorios.
3. Si OK -> mover/copiar a `processed`.
4. Si ERROR -> mover/copiar a `errors`.
5. Registrar resultado (log estructurado).

Definition of done:
- Lambda procesa evento real de S3.
- Archivos validos e invalidos terminan en destino correcto.
- Errores quedan trazables en logs.
