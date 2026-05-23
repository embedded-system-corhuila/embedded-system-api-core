# embedded-system-api-core

> Primary Python API for operational data processing and workflow orchestration in the Embedded Hardware-Software System.  
> *API principal en Python para el procesamiento de datos operativos y orquestación de flujos de trabajo del Sistema Embebido Hardware-Software.*

---

## Language / Idioma

- [English Documentation](#en--english)
- [Documentación en Español](#es--español)

---

## EN | English

### Overview

This repository implements the Core API, the central processing layer of the system. It subscribes to the MQTT broker to ingest device telemetry, applies business logic and validation rules, and persists structured operational data to PostgreSQL. It also exposes a REST API consumed by the web portal and other internal services.

### Role in the Ecosystem

The Core API is the primary orchestrator of operational data flows. It bridges the messaging layer (MQTT broker) with the relational storage layer (PostgreSQL) and exposes processed data upward to the portal and the AI API. It does not perform machine learning inference; that responsibility belongs exclusively to `embedded-system-api-ai`.

### Technology Stack

| Component | Technology |
|:---|:---|
| Language | Python 3.11+ |
| Web Framework | FastAPI |
| MQTT Client | paho-mqtt |
| ORM | SQLAlchemy 2.x |
| Database | PostgreSQL (via `embedded-system-db-postgres`) |
| Deployment | Docker / Docker Compose |
| Task Queue | Celery + Redis (optional, for async processing) |

### Prerequisites

- Python 3.11+
- Docker 24+ and Docker Compose v2+
- Running instance of `embedded-system-broker-mqtt`
- Running instance of `embedded-system-db-postgres`

### Project Structure

```
embedded-system-api-core/
├── app/
│   ├── api/               # Route definitions and endpoint handlers
│   ├── core/              # Application configuration and startup
│   ├── models/            # SQLAlchemy ORM models
│   ├── schemas/           # Pydantic request/response schemas
│   ├── services/          # Business logic and data processing
│   └── mqtt/              # MQTT subscriber client and message handlers
├── tests/                 # Unit and integration tests
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

### Environment Variables

| Variable | Description | Example |
|:---|:---|:---|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql://user:pass@db:5432/embedded` |
| `MQTT_BROKER_HOST` | MQTT broker hostname or IP | `broker` |
| `MQTT_BROKER_PORT` | MQTT broker port | `1883` |
| `MQTT_TOPIC_SUBSCRIBE` | Topic pattern to subscribe | `embedded/+/telemetry` |
| `SECRET_KEY` | API secret key for JWT signing | `changeme` |
| `DEBUG` | Enable debug mode | `false` |

### Setup and Deployment

```bash
# Start the service
docker compose up -d

# View application logs
docker compose logs -f api

# Run tests
docker compose run --rm api pytest

# Stop the service
docker compose down
```

### API Reference

The interactive API documentation is available at `http://localhost:8000/docs` (Swagger UI) once the service is running.

---

## ES | Español

### Descripción General

Este repositorio implementa la API Core, la capa de procesamiento central del sistema. Se suscribe al broker MQTT para ingerir telemetría de los dispositivos, aplica lógica de negocio y reglas de validación, y persiste los datos operativos estructurados en PostgreSQL. También expone una API REST consumida por el portal web y otros servicios internos.

### Rol en el Ecosistema

La API Core es el orquestador principal de los flujos de datos operativos. Conecta la capa de mensajería (broker MQTT) con la capa de almacenamiento relacional (PostgreSQL) y expone los datos procesados hacia el portal y la API de IA. No realiza inferencia de aprendizaje automático; esa responsabilidad pertenece exclusivamente a `embedded-system-api-ai`.

### Stack Tecnológico

| Componente | Tecnología |
|:---|:---|
| Lenguaje | Python 3.11+ |
| Framework Web | FastAPI |
| Cliente MQTT | paho-mqtt |
| ORM | SQLAlchemy 2.x |
| Base de Datos | PostgreSQL (vía `embedded-system-db-postgres`) |
| Despliegue | Docker / Docker Compose |
| Cola de Tareas | Celery + Redis (opcional, para procesamiento asíncrono) |

### Prerequisitos

- Python 3.11+
- Docker 24+ y Docker Compose v2+
- Instancia activa de `embedded-system-broker-mqtt`
- Instancia activa de `embedded-system-db-postgres`

### Estructura del Proyecto

```
embedded-system-api-core/
├── app/
│   ├── api/               # Definición de rutas y manejadores de endpoints
│   ├── core/              # Configuración y arranque de la aplicación
│   ├── models/            # Modelos ORM de SQLAlchemy
│   ├── schemas/           # Esquemas Pydantic de solicitud/respuesta
│   ├── services/          # Lógica de negocio y procesamiento de datos
│   └── mqtt/              # Cliente suscriptor MQTT y manejadores de mensajes
├── tests/                 # Pruebas unitarias e integración
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

### Variables de Entorno

| Variable | Descripción | Ejemplo |
|:---|:---|:---|
| `DATABASE_URL` | Cadena de conexión a PostgreSQL | `postgresql://user:pass@db:5432/embedded` |
| `MQTT_BROKER_HOST` | Hostname o IP del broker MQTT | `broker` |
| `MQTT_BROKER_PORT` | Puerto del broker MQTT | `1883` |
| `MQTT_TOPIC_SUBSCRIBE` | Patrón de tópico a suscribir | `embedded/+/telemetry` |
| `SECRET_KEY` | Clave secreta de la API para firma JWT | `changeme` |
| `DEBUG` | Activar modo debug | `false` |

### Configuración y Despliegue

```bash
# Iniciar el servicio
docker compose up -d

# Ver logs de la aplicación
docker compose logs -f api

# Ejecutar pruebas
docker compose run --rm api pytest

# Detener el servicio
docker compose down
```

### Referencia de API

La documentación interactiva de la API está disponible en `http://localhost:8000/docs` (Swagger UI) una vez que el servicio esté en ejecución.
