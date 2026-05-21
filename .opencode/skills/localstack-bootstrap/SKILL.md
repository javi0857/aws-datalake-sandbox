---
name: localstack-bootstrap
description: Use ONLY when setting up Docker Compose, LocalStack endpoints, and base AWS-local environment.
---

# LocalStack Bootstrap

Usar cuando:
- Se crea el entorno base del proyecto.
- Se configuran endpoints locales para boto3.

Checklist:
1. Definir servicios base en docker-compose (LocalStack y dependencias necesarias).
2. Verificar endpoint `http://localhost:4566`.
3. Definir variables de entorno minimas para AWS local.
4. Probar conectividad con una llamada simple de boto3.

Definition of done:
- LocalStack levantado.
- Endpoint responde.
- Script Python conecta sin credenciales reales de AWS.
