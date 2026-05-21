# 🏗️ Proyecto: Mini Data Lake Local — Aprende AWS con Python y Docker

## Objetivo

Construir un **pipeline de datos completo** en tu máquina que replique la arquitectura real de un Data Lake en AWS. Cada fase introduce un servicio nuevo, su concepto en AWS y cómo simularlo en local.

**Stack:** Python 3.11+ · Docker Compose · LocalStack · boto3

---

## Caso de uso

Simularás una **plataforma de análisis de eventos de una tienda online**. Los datos llegan como ficheros JSON (pedidos, clics, devoluciones), pasan por un pipeline de ingestión → transformación → consulta, y al final puedes responder preguntas como:

- ¿Cuáles son los productos más vendidos esta semana?
- ¿Qué porcentaje de pedidos acaba en devolución?
- ¿Cuál es el valor medio del carrito por categoría?

---

## Arquitectura General

```
Generador de datos (Python)
        │
        ▼
   ┌─────────┐      ┌──────────┐      ┌──────────┐
   │  S3 Raw  │─────▶│  Lambda  │─────▶│S3 Processed│
   │ (MinIO)  │      │(LocalSt.)│      │  (MinIO)   │
   └─────────┘      └──────────┘      └──────────┘
                                             │
                         ┌───────────────────┤
                         ▼                   ▼
                  ┌────────────┐     ┌─────────────┐
                  │ DynamoDB   │     │ S3 Curated   │
                  │ (metadatos)│     │  (Parquet)   │
                  └────────────┘     └─────────────┘
                                             │
                                             ▼
                                     ┌─────────────┐
                                     │   Athena     │
                                     │  (consultas) │
                                     └─────────────┘

    Orquestado por: Step Functions (LocalStack)
    Infraestructura: CloudFormation / Terraform
```

---

## Estructura del proyecto

```
aws-mini-datalake/
├── docker-compose.yml          # LocalStack + MinIO
├── .env                        # Variables de entorno
├── requirements.txt            # Dependencias Python
├── Makefile                    # Comandos útiles
│
├── src/
│   ├── generator/              # Fase 1: generador de datos fake
│   │   └── generate_events.py
│   │
│   ├── storage/                # Fase 2: interacción con S3
│   │   └── s3_client.py
│   │
│   ├── lambdas/                # Fase 3: funciones Lambda
│   │   ├── ingest/
│   │   │   └── handler.py
│   │   └── transform/
│   │       └── handler.py
│   │
│   ├── etl/                    # Fase 4: transformaciones
│   │   └── transform.py
│   │
│   ├── metadata/               # Fase 5: DynamoDB
│   │   └── dynamo_client.py
│   │
│   ├── query/                  # Fase 6: Athena
│   │   └── athena_client.py
│   │
│   └── orchestration/          # Fase 7: Step Functions
│       └── state_machine.json
│
├── infra/                      # Fase 8: IaC
│   ├── cloudformation/
│   │   └── template.yml
│   └── terraform/
│       └── main.tf
│
├── tests/                      # Tests por fase
│   ├── test_s3.py
│   ├── test_lambda.py
│   └── ...
│
└── docs/
    └── conceptos/              # Tu cuaderno de aprendizaje
        ├── 01-s3.md
        ├── 02-lambda.md
        └── ...
```

---

## Fases del proyecto

---

### FASE 1 — Fundamentos: Docker + Generador de datos
**Duración estimada:** 1–2 días
**Servicios AWS que aprenderás:** Ninguno aún — preparamos el terreno

#### Qué vas a hacer
1. Crear el `docker-compose.yml` con LocalStack (imagen `localstack/localstack`)
2. Escribir un script en Python que genere datos fake de pedidos con `faker`
3. Los datos se guardan como ficheros JSON en una carpeta local

#### Conceptos clave
- **LocalStack**: emulador de AWS que expone los mismos endpoints que el cloud real, pero todo corre en Docker. Tu código usa boto3 apuntando a `http://localhost:4566` en vez de a AWS
- **Endpoint override**: en boto3 se configura con `endpoint_url="http://localhost:4566"`

#### Entregable
- `docker-compose.yml` funcional
- Script que genera N ficheros JSON con datos de pedidos (producto, cantidad, precio, timestamp, usuario)

#### 🧠 Checkpoint de aprendizaje
Antes de pasar a la Fase 2, deberías poder responder:
- ¿Qué es LocalStack y por qué no necesitas cuenta de AWS para este proyecto?
- ¿Qué hace `endpoint_url` en boto3?

---

### FASE 2 — S3: Tu almacenamiento por capas
**Duración estimada:** 2–3 días
**Servicio AWS:** Amazon S3 (Simple Storage Service)

#### Concepto AWS
S3 es el almacenamiento de objetos de AWS. Piensa en él como un sistema de ficheros infinito organizado en **buckets** (contenedores) y **keys** (rutas). En un Data Lake, se suelen crear capas:

| Capa | Propósito | Formato |
|------|-----------|---------|
| **raw** | Datos tal cual llegan | JSON, CSV |
| **processed** | Datos limpios y validados | JSON, Parquet |
| **curated** | Datos agregados, listos para consultar | Parquet |

#### Qué vas a hacer
1. Crear 3 buckets en LocalStack: `datalake-raw`, `datalake-processed`, `datalake-curated`
2. Escribir `s3_client.py` con funciones: `upload_file()`, `list_objects()`, `download_file()`
3. Subir los JSON generados en Fase 1 al bucket `raw`
4. Organizar los objetos con un esquema de particionado: `year=2025/month=05/day=21/orders_001.json`

#### Conceptos clave
- **Bucket**: contenedor de nivel superior (nombre globalmente único en AWS real)
- **Key**: la "ruta" del objeto dentro del bucket
- **Particionado**: organizar datos por fecha/categoría para que las consultas sean eficientes
- **Versionado**: S3 puede guardar versiones anteriores de un objeto
- **Lifecycle policies**: reglas para mover o borrar datos automáticamente

#### Entregable
- 3 buckets creados programáticamente
- Datos de Fase 1 subidos al bucket raw con particionado por fecha
- Script que lista y descarga objetos

#### 🧠 Checkpoint de aprendizaje
- ¿Qué diferencia hay entre almacenamiento de objetos (S3) y un sistema de ficheros (EFS/EBS)?
- ¿Por qué se particiona por fecha en un Data Lake?
- ¿Qué es una S3 key y en qué se diferencia de una ruta de fichero?

---

### FASE 3 — Lambda: Código que reacciona a eventos
**Duración estimada:** 3–4 días
**Servicio AWS:** AWS Lambda

#### Concepto AWS
Lambda es el servicio serverless de AWS. Subes una función (Python, Node, Java…) y AWS la ejecuta cuando ocurre un evento — sin que tú gestiones servidores. Pagas solo por el tiempo de ejecución. En un Data Lake, Lambda suele usarse para:
- Validar un fichero cuando aterriza en S3
- Disparar una transformación ligera
- Notificar si algo falla

#### Qué vas a hacer
1. Escribir una Lambda de ingestión: se dispara cuando llega un JSON al bucket `raw`, lo valida (schema correcto, campos obligatorios) y lo mueve a `processed` si es válido
2. Escribir una Lambda de transformación ligera: enriquece los datos (calcula total = precio × cantidad, añade categoría)
3. Configurar un **S3 event notification** en LocalStack para que la Lambda se dispare automáticamente
4. Manejar errores: si el JSON es inválido, moverlo a un bucket `errors`

#### Conceptos clave
- **Trigger / Event source**: qué dispara tu Lambda (S3, SQS, API Gateway, etc.)
- **Handler**: la función de entrada (`def handler(event, context)`)
- **Event object**: el JSON que recibe tu Lambda con info del evento (qué bucket, qué key, etc.)
- **Cold start**: la primera invocación tarda más porque AWS prepara el entorno
- **Timeout y memoria**: tu Lambda tiene límites configurables
- **IAM Role**: la Lambda necesita permisos para acceder a S3, DynamoDB, etc.

#### Entregable
- Lambda de validación funcionando en LocalStack
- Lambda de transformación funcionando
- Al subir un JSON a `raw`, automáticamente aparece procesado en `processed`
- Los JSON inválidos van a un bucket `errors`

#### 🧠 Checkpoint de aprendizaje
- ¿Qué diferencia hay entre Lambda y EC2?
- ¿Qué es un cold start y cómo afecta al rendimiento?
- ¿Por qué Lambda necesita un IAM Role?

---

### FASE 4 — ETL y formato Parquet
**Duración estimada:** 2–3 días
**Servicio AWS:** AWS Glue (concepto) + pandas/pyarrow (implementación)

#### Concepto AWS
AWS Glue es el servicio de ETL gestionado de AWS. Ejecuta jobs de PySpark o Python que leen datos de una fuente, los transforman y los escriben en un destino. Incluye un **Glue Catalog** (metastore) que registra las tablas y sus esquemas para que otros servicios (Athena, Redshift) las encuentren.

En local no vamos a levantar Spark (sería overkill para aprender), pero sí vamos a replicar el patrón de ETL con pandas + pyarrow.

#### Qué vas a hacer
1. Leer los JSON procesados del bucket `processed`
2. Transformar con pandas: limpiar nulos, enriquecer, agregar
3. Escribir el resultado en formato **Parquet** al bucket `curated`
4. Crear un script que simule un "Glue Crawler": lee los Parquet y genera un esquema (columnas, tipos)

#### Conceptos clave
- **ETL vs ELT**: Extract-Transform-Load vs Extract-Load-Transform. En un Data Lake moderno es más ELT
- **Parquet**: formato columnar, comprimido y tipado. Perfecto para análisis porque solo lees las columnas que necesitas
- **Glue Crawler**: inspecciona los datos y genera automáticamente el esquema en el catálogo
- **Glue Catalog**: el "índice" central que sabe qué tablas existen, dónde están y qué columnas tienen

#### Entregable
- Script ETL que transforma JSON → Parquet
- Datos Parquet en el bucket `curated` con particionado
- Script "crawler" que imprime el esquema detectado

#### 🧠 Checkpoint de aprendizaje
- ¿Por qué Parquet es mejor que CSV para un Data Lake?
- ¿Qué ventaja tiene el formato columnar frente al formato por filas?
- ¿Cuál es el papel del Glue Catalog en la arquitectura?

---

### FASE 5 — DynamoDB: Metadatos del pipeline
**Duración estimada:** 2–3 días
**Servicio AWS:** Amazon DynamoDB

#### Concepto AWS
DynamoDB es la base de datos NoSQL gestionada de AWS. Es clave-valor y documento, con latencia de milisegundos. En un Data Lake se usa para:
- Registrar qué ficheros se han procesado
- Guardar el estado de cada ejecución del pipeline
- Control de duplicados

#### Qué vas a hacer
1. Crear una tabla `pipeline-metadata` con partition key = `file_id` y sort key = `timestamp`
2. Cada vez que la Lambda procesa un fichero, escribir un registro con: file_id, estado (OK/ERROR), timestamp, detalles
3. Consultar: "¿este fichero ya se procesó?" antes de procesarlo (idempotencia)
4. Crear un script de monitoreo que consulte los últimos N registros y muestre estadísticas

#### Conceptos clave
- **Partition key vs Sort key**: cómo DynamoDB distribuye y ordena los datos
- **Modelo de datos NoSQL**: no hay JOINs, piensas en patrones de acceso
- **Capacidad provisionada vs on-demand**: cómo se cobra en AWS real
- **GSI (Global Secondary Index)**: índice secundario para consultas por otros campos
- **Idempotencia**: procesar el mismo dato dos veces no cambia el resultado

#### Entregable
- Tabla DynamoDB creada en LocalStack
- Lambdas de Fase 3 actualizadas para escribir metadatos
- Script de consulta y monitoreo

#### 🧠 Checkpoint de aprendizaje
- ¿Cuándo usarías DynamoDB vs RDS (SQL)?
- ¿Qué es la partition key y por qué es importante para el rendimiento?
- ¿Qué significa idempotencia y por qué es crítica en un pipeline de datos?

---

### FASE 6 — Athena: SQL sobre tu Data Lake
**Duración estimada:** 2–3 días
**Servicio AWS:** Amazon Athena

#### Concepto AWS
Athena te permite ejecutar consultas SQL directamente sobre ficheros en S3 (Parquet, CSV, JSON) sin montar una base de datos. Usa Presto/Trino por debajo. Pagas por TB escaneado, por eso el particionado y Parquet importan: reduces lo que Athena tiene que leer.

LocalStack soporta Athena de forma limitada en la versión gratuita, así que complementaremos con **DuckDB** (motor SQL embebido que lee Parquet directamente).

#### Qué vas a hacer
1. Intentar queries básicas con Athena en LocalStack (CREATE TABLE, SELECT)
2. Usar DuckDB como alternativa local más robusta
3. Crear las consultas de negocio: top productos, tasa de devolución, ticket medio
4. Comparar rendimiento JSON vs Parquet

#### Conceptos clave
- **Schema-on-read**: defines el esquema al consultar, no al escribir
- **Coste por TB escaneado**: por qué el particionado y la compresión importan
- **External table**: la tabla apunta a un path de S3, no tiene datos propios
- **SQL sobre S3**: Athena, Redshift Spectrum, y alternativas (Trino, DuckDB)

#### Entregable
- Consultas SQL funcionando sobre los Parquet del bucket `curated`
- Comparativa de rendimiento JSON vs Parquet
- Dashboard simple (puede ser un script que imprime tablas en consola)

#### 🧠 Checkpoint de aprendizaje
- ¿Qué significa "schema-on-read" vs "schema-on-write"?
- ¿Por qué Athena cobra por datos escaneados y qué puedes hacer para reducir costes?
- ¿En qué se diferencia Athena de una base de datos tradicional?

---

### FASE 7 — Step Functions: Orquestación
**Duración estimada:** 3–4 días
**Servicio AWS:** AWS Step Functions

#### Concepto AWS
Step Functions es un orquestador visual que define flujos de trabajo como máquinas de estados en JSON (Amazon States Language). Cada paso puede invocar una Lambda, esperar, hacer retry, bifurcar, ejecutar en paralelo, etc. Es el "director de orquesta" del pipeline.

#### Qué vas a hacer
1. Definir la máquina de estados del pipeline completo:
   - Paso 1: Generar datos
   - Paso 2: Subir a S3 raw
   - Paso 3: Lambda de validación
   - Paso 4 (si OK): Lambda de transformación
   - Paso 4 (si ERROR): Notificar y parar
   - Paso 5: ETL a Parquet
   - Paso 6: Registrar metadatos en DynamoDB
2. Implementar manejo de errores con Retry y Catch
3. Añadir ejecución en paralelo para procesar múltiples ficheros

#### Conceptos clave
- **Amazon States Language (ASL)**: el JSON que define la máquina de estados
- **Task, Choice, Parallel, Wait**: los tipos de estado más comunes
- **Retry y Catch**: manejo de errores declarativo (sin código)
- **Idempotencia de nuevo**: si un paso falla y se reintenta, el resultado debe ser el mismo

#### Entregable
- `state_machine.json` con el flujo completo
- Pipeline ejecutable de punta a punta con un solo comando
- Manejo de errores con Retry y Catch

#### 🧠 Checkpoint de aprendizaje
- ¿Qué diferencia hay entre Step Functions y un script que llama funciones en secuencia?
- ¿Qué ventajas tiene el manejo de errores declarativo (Retry/Catch) sobre try/except en código?
- ¿Cuándo usarías Step Functions vs un orquestador como Airflow?

---

### FASE 8 — IaC: Infraestructura como Código
**Duración estimada:** 3–4 días
**Servicios AWS:** CloudFormation + (opcional) Terraform

#### Concepto AWS
CloudFormation es el servicio de IaC nativo de AWS. Defines toda tu infraestructura en un YAML/JSON (template) y AWS la crea, actualiza o elimina. Terraform hace lo mismo pero es multi-cloud.

#### Qué vas a hacer
1. Escribir un template de CloudFormation que cree todo: buckets S3, tabla DynamoDB, Lambdas, Step Function
2. Desplegar el template en LocalStack con un solo comando
3. (Opcional) Reescribirlo en Terraform y comparar
4. Destruir y recrear todo el entorno para verificar que la IaC es completa

#### Conceptos clave
- **Template**: el fichero YAML/JSON que describe los recursos
- **Stack**: una instancia de un template desplegado
- **Drift**: cuando alguien cambia algo manualmente y ya no coincide con el template
- **Outputs y Exports**: cómo un stack comparte valores con otros stacks
- **State (Terraform)**: fichero que registra qué recursos existen

#### Entregable
- Template CloudFormation que levanta el proyecto completo
- (Opcional) Equivalente en Terraform
- README con instrucciones: un solo `make deploy` que lo monta todo

#### 🧠 Checkpoint de aprendizaje
- ¿Por qué es mala práctica crear recursos a mano en la consola de AWS?
- ¿Qué pasa si borras un recurso del template y haces update del stack?
- ¿Cuál es la principal diferencia entre CloudFormation y Terraform?

---

## Bonus tracks (para cuando acabes las 8 fases)

| Idea | Servicio AWS | Qué aprenderías |
|------|-------------|-----------------|
| Añadir una API REST para consultar datos | API Gateway + Lambda | Diseño de APIs serverless |
| Poner un SQS entre S3 y Lambda | Amazon SQS | Colas de mensajes, desacoplamiento |
| Alertas cuando falla el pipeline | SNS + CloudWatch | Monitoreo y alertas |
| Autenticación en la API | Cognito | Identidad y acceso |
| Dashboard web con los datos | QuickSight (concepto) + Streamlit (local) | Visualización de datos |

---

## Cómo empezar ahora mismo

```bash
# 1. Crea la carpeta del proyecto
mkdir aws-mini-datalake && cd aws-mini-datalake

# 2. Crea un entorno virtual de Python
python -m venv .venv && source .venv/bin/activate

# 3. Instala dependencias base
pip install boto3 faker pandas pyarrow duckdb

# 4. Inicia LocalStack
# (necesitarás el docker-compose.yml — pídemelo y te lo genero)
docker compose up -d
```

---

## Consejo final

Crea una carpeta `docs/conceptos/` y después de cada fase escribe un mini-documento con:
1. **Qué es** el servicio (en tus propias palabras)
2. **Cuándo lo usarías** en un proyecto real
3. **Qué me sorprendió** o me costó entender
4. **Relación con otros servicios** (cómo encaja en la arquitectura)

Ese cuaderno será tu mejor recurso cuando prepares una certificación o una entrevista técnica.
