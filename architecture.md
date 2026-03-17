# Architecture — Arquitectura del Sistema
## Aplicación Web FIWARE NGSIv2 — Retail Store Manager

**Versión**: 1.0  
**Fecha**: 17 de marzo de 2026  

---

## Tabla de Contenidos

1. [Visión General](#1-visión-general)
2. [Diagrama de Arquitectura](#2-diagrama-de-arquitectura)
3. [Capa Frontend](#3-capa-frontend)
4. [Capa Backend — Flask](#4-capa-backend--flask)
5. [Orion Context Broker](#5-orion-context-broker)
6. [Context Providers](#6-context-providers)
7. [Flujo de Notificaciones en Tiempo Real](#7-flujo-de-notificaciones-en-tiempo-real)
8. [API REST — Endpoints Flask](#8-api-rest--endpoints-flask)
9. [Variables de Entorno y Configuración](#9-variables-de-entorno-y-configuración)
10. [Estructura de Directorios](#10-estructura-de-directorios)

---

## 1. Visión General

El sistema está organizado en **cuatro capas funcionales** que se comunican entre sí mediante protocolos HTTP/REST y WebSockets:

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| **Frontend** | HTML5, CSS3, JavaScript (ES6+), Socket.IO client | Interfaz de usuario, i18n, tema dark/light, actualizaciones en tiempo real |
| **Backend** | Python 3.11, Flask 3.x, Flask-SocketIO | API REST, proxy a Orion CB, gestión de suscripciones, broadcast WebSocket |
| **Context Broker** | Orion Context Broker v2 (FIWARE) 4.1.0 + MongoDB 6.0 | Persistencia de entidades NGSIv2, evaluación de suscripciones, notificaciones HTTP |
| **Context Providers** | Simulador IoT (sensores) + OpenWeatherMap API | Valores dinámicos de temperatura/humedad para tiendas |

### Principios de diseño
- **Orion como única fuente de verdad**: el backend Flask no usa base de datos propia; toda la persistencia pasa por Orion CB.
- **Stateless REST + Stateful WebSocket**: las operaciones CRUD son sin estado; las notificaciones usan una conexión persistente.
- **Separación frontend/backend**: el frontend es estático (servido por Flask como archivos estáticos) y se comunica con el backend exclusivamente vía `fetch()` y Socket.IO.
- **Configuración por entorno**: todos los parámetros sensibles o variables (puertos, URLs, API keys) se cargan desde variables de entorno.

---

## 2. Diagrama de Arquitectura

```mermaid
flowchart TD
    subgraph Browser["🌐 Browser (Frontend)"]
        UI["HTML/CSS/JS\n(Vistas: Products, Stores,\nEmployees, Shelves, Inventory)"]
        i18n["Módulo i18n\n(ES / EN)"]
        Theme["Toggle Dark/Light\n(CSS Variables + localStorage)"]
        SIOClient["Socket.IO Client"]
    end

    subgraph Flask["🐍 Backend — Flask (puerto 3000)"]
        direction TB
        Router["Flask Router\n(Blueprints)"]
        OrionClient["orion_client.py\n(HTTP → Orion NGSIv2)"]
        SubsModule["subscriptions.py\n(Registro de suscripciones\nal arrancar)"]
        NotifyEndpoint["POST /notify\n(Webhook Orion → SocketIO)"]
        SIOServer["Flask-SocketIO\n(WebSocket Server)"]
        WeatherCache["Weather Cache\n(TTLCache 10 min)"]
    end

    subgraph Orion["⚙️ Orion Context Broker (puerto 1026)"]
        OrionAPI["NGSIv2 REST API\n(/v2/entities, /v2/subscriptions\n/v2/registrations)"]
        Subscriptions["Motor de Suscripciones\n(evalúa cambios de contexto)"]
    end

    subgraph MongoDB["🍃 MongoDB (puerto 27017)"]
        DB["Base de Datos\n(orion)"]
    end

    subgraph ContextProviders["📡 Context Providers"]
        IoTSensor["Simulador IoT\n(temperatura / humedad\npor tienda)"]
        WeatherAPI["OpenWeatherMap API\n(clima exterior)"]
    end

    %% Flujo usuario → CRUD
    UI -->|"fetch() REST"| Router
    Router -->|"Llama a"| OrionClient
    OrionClient -->|"HTTP NGSIv2"| OrionAPI
    OrionAPI -->|"Persiste"| DB

    %% Arranque: registro de suscripciones
    SubsModule -->|"POST /v2/subscriptions\nPOST /v2/registrations"| OrionAPI

    %% Orion → notificaciones → SocketIO
    Subscriptions -->|"POST /notify\n(cambio de contexto)"| NotifyEndpoint
    NotifyEndpoint -->|"socketio.emit()"| SIOServer
    SIOServer -->|"WebSocket event"| SIOClient
    SIOClient -->|"Actualiza DOM"| UI

    %% Context Providers
    OrionAPI -->|"Forwarded query"| IoTSensor
    Router -->|"fetch (con caché)"| WeatherCache
    WeatherCache -->|"HTTPS"| WeatherAPI

    %% i18n y tema
    i18n -.->|"traduce textos"| UI
    Theme -.->|"cambia variables CSS"| UI
```

---

## 3. Capa Frontend

### 3.1 Tecnologías y librerías

| Librería | Versión | Uso |
|---|---|---|
| Socket.IO client | 4.x | Conexión WebSocket con el servidor Flask-SocketIO |
| Bootstrap | 5.3 | Grid responsive, componentes UI (modal, toast, badge) |
| — | — | Sin framework JS pesado; JS vanilla ES6+ |

### 3.2 Estructura de vistas

```
static/
├── css/
│   ├── main.css        # Variables CSS (tema dark/light), estilos globales
│   └── components.css  # Tarjetas, tablas, formularios, badges de stock
├── js/
│   ├── app.js          # Inicialización, router SPA simple, event listeners
│   ├── api.js          # Wrapper fetch() con manejo de errores y Content-Type
│   ├── socket.js       # Conexión Socket.IO, listeners de eventos WebSocket
│   ├── i18n.js         # Módulo de internacionalización (carga JSON, aplica t())
│   ├── theme.js        # Toggle dark/light, lectura de prefers-color-scheme
│   └── views/
│       ├── products.js     # Lógica de la vista Products (lista, formulario, CRUD)
│       ├── stores.js       # Lógica de la vista Stores (tarjetas, widget ambiental)
│       ├── employees.js    # Lógica de la vista Employees
│       ├── shelves.js      # Lógica de la vista Shelves
│       └── inventory.js    # Panel de inventario con filtros y actualización en tiempo real
├── i18n/
│   ├── es.json         # Diccionario español
│   └── en.json         # Diccionario inglés
└── index.html          # Shell HTML (navbar, contenedor de vistas, scripts)
```

### 3.3 i18n (Internacionalización)

El módulo `i18n.js` implementa el siguiente flujo:

1. Al cargar la app, lee `localStorage.getItem('lang')` (default: `es`).
2. Realiza `fetch('/static/i18n/{lang}.json')` y cachea el diccionario en memoria.
3. Expone la función `t(key)` que devuelve la cadena traducida.
4. Recorre el DOM buscando elementos con atributo `data-i18n="key"` y sustituye su `textContent`.
5. Al cambiar de idioma, repite los pasos 2–4 y persiste la elección en `localStorage`.

### 3.4 Tema Dark / Light

- Las variables CSS se definen en `:root` (tema claro) y `html.dark` (tema oscuro).
- `theme.js` aplica `document.documentElement.classList.toggle('dark')` y guarda en `localStorage('theme')`.
- Al cargar el `<head>` (script inline bloqueante mínimo) se aplica la clase antes del primer pintado para evitar FOUC.

### 3.5 Actualizaciones WebSocket en el frontend

```javascript
// socket.js
const socket = io();

socket.on('inventory_update', ({ entityId, data }) => {
  // Actualiza la fila correspondiente en la tabla de inventario
  inventory.updateRow(entityId, data);
});

socket.on('env_update', ({ entityId, data }) => {
  // Actualiza el widget de temperatura/humedad en la tarjeta de tienda
  stores.updateEnvWidget(entityId, data);
});

socket.on('employee_event', ({ action, entityId, data }) => {
  // 'created' o 'deleted' → toast de notificación + recarga de lista
  employees.handleEvent(action, entityId, data);
});

socket.on('shelf_status', ({ entityId, data }) => {
  // Actualiza el badge de estado de la estantería
  shelves.updateStatus(entityId, data);
});
```

---

## 4. Capa Backend — Flask

### 4.1 Tecnologías y dependencias principales

| Paquete | Versión mínima | Uso |
|---|---|---|
| Flask | 3.0 | Framework web, routing, plantillas |
| Flask-SocketIO | 5.3 | WebSocket server (eventlet o gevent) |
| requests | 2.31 | HTTP client para llamadas a Orion CB y OpenWeatherMap |
| cachetools | 5.3 | TTLCache para caché de respuestas de OpenWeatherMap |
| python-dotenv | 1.0 | Carga de variables de entorno desde `.env` |
| bcrypt | 4.1 | Hashing de passwords de empleados (preparado para implementación futura) |

### 4.2 Organización del código

```
app/
├── __init__.py             # Factory function create_app(), init socketio, registrar blueprints
├── config.py               # Configuración desde variables de entorno
├── orion_client.py         # Wrapper completo de la API NGSIv2 de Orion
├── subscriptions.py        # Registro de suscripciones y context providers al arrancar
├── routes/
│   ├── __init__.py
│   ├── products.py         # Blueprint /api/products
│   ├── stores.py           # Blueprint /api/stores
│   ├── employees.py        # Blueprint /api/employees
│   ├── shelves.py          # Blueprint /api/shelves
│   ├── inventory.py        # Blueprint /api/inventory
│   ├── notifications.py    # Blueprint POST /notify
│   └── context_providers.py # Blueprint /api/context-providers
└── static/                 # Archivos frontend (ver § 3.2)
    └── templates/
        └── index.html
```

### 4.3 `orion_client.py` — Módulo de integración NGSIv2

Este módulo es el único punto de contacto con Orion CB. Implementa:

```python
class OrionClient:
    BASE_URL: str             # http://orion:1026 o localhost:1026
    HEADERS: dict             # Content-Type, Fiware-Service, Fiware-ServicePath

    def list_entities(type: str, **filters) -> list[dict]
    def get_entity(entity_id: str) -> dict
    def create_entity(entity: dict) -> None          # POST /v2/entities
    def update_entity(entity_id: str, attrs: dict)   # PATCH /v2/entities/{id}/attrs
    def delete_entity(entity_id: str) -> None        # DELETE /v2/entities/{id}

    def list_subscriptions() -> list[dict]
    def create_subscription(sub: dict) -> str        # Devuelve subscription ID
    def delete_subscription(sub_id: str) -> None

    def create_registration(reg: dict) -> str        # POST /v2/registrations
```

### 4.4 `subscriptions.py` — Registro al arrancar

Al invocar `init_subscriptions(app, orion_client)` desde `create_app()`:

1. Obtiene las suscripciones existentes en Orion.
2. Para cada suscripción requerida (tabla a continuación), verifica si ya existe por `description`.
3. Si no existe, la crea con `POST /v2/subscriptions`.
4. Registra los context providers IoT con `POST /v2/registrations`.

| Descripción | Entidad Watch | Atributos Watch | Evento emitido |
|---|---|---|---|
| `sub-inventory-stock` | `InventoryItem` | `stockCount`, `shelfCount` | `inventory_update` |
| `sub-store-env` | `Store` | `temperature`, `relativeHumidity` | `env_update` |
| `sub-employee-changes` | `Employee` | `*` (cualquier cambio) | `employee_event` |
| `sub-shelf-status` | `Shelf` | `status` | `shelf_status` |

### 4.5 Flask-SocketIO

- La instancia global `socketio = SocketIO(app, cors_allowed_origins="*", async_mode='eventlet')` se inicializa en `__init__.py`.
- El namespace por defecto `/` se usa para todos los eventos.
- El broadcast se realiza desde `notifications.py` con `socketio.emit(event_name, data, broadcast=True)`.

---

## 5. Orion Context Broker

### 5.1 Rol en el sistema

Orion CB actúa como la **única fuente de verdad** de todas las entidades de la aplicación. El backend Flask no mantiene estado propio; todas las lecturas y escrituras de datos pasan por la API NGSIv2.

### 5.2 Endpoints NGSIv2 utilizados

| Método | Endpoint | Uso |
|---|---|---|
| `GET` | `/v2/entities?type={T}&options=keyValues` | Listar entidades por tipo |
| `GET` | `/v2/entities/{id}` | Obtener una entidad completa |
| `POST` | `/v2/entities` | Crear nueva entidad |
| `PATCH` | `/v2/entities/{id}/attrs` | Actualizar atributos de entidad |
| `DELETE` | `/v2/entities/{id}` | Eliminar entidad |
| `GET` | `/v2/subscriptions` | Listar suscripciones activas |
| `POST` | `/v2/subscriptions` | Crear suscripción |
| `DELETE` | `/v2/subscriptions/{id}` | Eliminar suscripción |
| `POST` | `/v2/registrations` | Registrar context provider |
| `GET` | `/v2/types` | Obtener tipos de entidad disponibles |

### 5.3 Formato de suscripción NGSIv2

```json
{
  "description": "sub-inventory-stock",
  "subject": {
    "entities": [{ "idPattern": ".*", "type": "InventoryItem" }],
    "condition": { "attrs": ["stockCount", "shelfCount"] }
  },
  "notification": {
    "http": { "url": "http://localhost:3000/notify" },
    "attrs": ["stockCount", "shelfCount"],
    "metadata": ["dateModified"]
  },
  "throttling": 1
}
```

### 5.4 Persistencia

Orion almacena las entidades en MongoDB en la base de datos `orion`, colección `entities`. Los índices necesarios se crean automáticamente por el script `services` al arrancar (`addDatabaseIndex()`).

---

## 6. Context Providers

### 6.1 Simulador de sensores IoT

El simulador expone una API NGSIv2-compatible que Orion consulta mediante *Context Provider Registration* cuando necesita los atributos `temperature` y `relativeHumidity` de una entidad `Store` que no los tiene almacenados localmente.

**Registro en Orion:**
```json
{
  "description": "reg-iot-sensors",
  "dataProvided": {
    "entities": [{ "idPattern": ".*", "type": "Store" }],
    "attrs": ["temperature", "relativeHumidity"]
  },
  "provider": {
    "http": { "url": "http://iot-sensor-provider:3001/v2" },
    "legacyForwarding": false
  }
}
```

El simulador puede ser un servidor Flask/Express mínimo que devuelve valores aleatorios dentro de rangos realistas (temperatura: 15–25 °C, humedad: 30–70 %).

### 6.2 API Meteorológica (OpenWeatherMap)

**Flujo de consulta:**
1. El frontend solicita `GET /api/context-providers/weather?storeId=urn:ngsi-ld:Store:001`.
2. Flask consulta Orion para obtener `addressLocality` y `countryCode` de la Store.
3. Flask construye la petición a OpenWeatherMap: `GET https://api.openweathermap.org/data/2.5/weather?q={city},{countryCode}&appid={API_KEY}&units=metric`.
4. La respuesta se cachea en `TTLCache(maxsize=100, ttl=600)` usando `storeId` como clave.
5. Flask devuelve al frontend: `{ "temp": 12.3, "humidity": 65, "description": "Partly cloudy", "icon": "..." }`.

**Variables de entorno requeridas:**
- `OPENWEATHERMAP_API_KEY`: clave de la cuenta gratuita de OpenWeatherMap.
- `SENSOR_PROVIDER_URL`: URL base del simulador IoT (default: `http://localhost:3001`).

---

## 7. Flujo de Notificaciones en Tiempo Real

A continuación se describe el ciclo completo de una notificación desde el origen (cambio de contexto) hasta la actualización del DOM en el navegador:

```
1. CAMBIO DE CONTEXTO
   └─ Un proceso externo (sensor IoT, script, usuario) actualiza un atributo
      en Orion CB (p.ej. PATCH /v2/entities/urn:ngsi-ld:InventoryItem:001/attrs
      con { "stockCount": { "value": 3 } })

2. EVALUACIÓN EN ORION
   └─ Orion evalúa sus suscripciones activas y detecta que "sub-inventory-stock"
      coincide con la entidad y atributo modificados.

3. NOTIFICACIÓN HTTP (ORION → FLASK)
   └─ Orion envía POST http://localhost:3000/notify con payload:
      {
        "subscriptionId": "...",
        "data": [{
          "id": "urn:ngsi-ld:InventoryItem:001",
          "type": "InventoryItem",
          "stockCount": { "type": "Integer", "value": 3, "metadata": {} },
          "shelfCount": { "type": "Integer", "value": 2, "metadata": {} }
        }]
      }

4. RECEPCIÓN EN FLASK (POST /notify)
   └─ Flask parsea el payload, identifica el tipo de entidad ("InventoryItem")
      y responde 200 OK a Orion inmediatamente.

5. DETERMINACIÓN DEL EVENTO WEBSOCKET
   └─ Flask mapea el tipo de entidad al nombre del evento SocketIO:
      "InventoryItem" → "inventory_update"

6. BROADCAST VIA SOCKETIO
   └─ socketio.emit("inventory_update", {
        "entityId": "urn:ngsi-ld:InventoryItem:001",
        "data": { "stockCount": 3, "shelfCount": 2 }
      }, broadcast=True)

7. RECEPCIÓN EN EL NAVEGADOR
   └─ El listener socket.on("inventory_update", handler) en socket.js
      recibe el evento.

8. ACTUALIZACIÓN DEL DOM
   └─ inventory.updateRow("urn:ngsi-ld:InventoryItem:001", { stockCount: 3, shelfCount: 2 })
      localiza la fila de la tabla por data-entity-id y actualiza los valores,
      aplicando una animación de resaltado temporal (clase CSS .updated).

9. ALERTA VISUAL DE STOCK BAJO
   └─ Si stockCount < umbral (configurable, default 5), se aplica la clase
      .badge-warning a la celda de stock.
```

---

## 8. API REST — Endpoints Flask

### 8.1 Products

| Método | Endpoint | Descripción | Cuerpo (JSON) | Respuesta |
|---|---|---|---|---|
| `GET` | `/api/products` | Listar todos los productos | — | `200` `[{ id, name, size, price, color }]` |
| `GET` | `/api/products/<id>` | Obtener un producto | — | `200` `{ id, name, size, price, color }` |
| `POST` | `/api/products` | Crear producto | `{ name, size, price, color }` | `201` `{ id }` |
| `PATCH` | `/api/products/<id>` | Editar producto | `{ name?, size?, price?, color? }` | `200` `{ ok: true }` |
| `DELETE` | `/api/products/<id>` | Eliminar producto | — | `204` |

### 8.2 Stores

| Método | Endpoint | Descripción | Cuerpo (JSON) | Respuesta |
|---|---|---|---|---|
| `GET` | `/api/stores` | Listar todas las tiendas | — | `200` `[{ id, name, address, telephone, capacity, ... }]` |
| `GET` | `/api/stores/<id>` | Obtener una tienda | — | `200` `{ id, name, url, telephone, countryCode, capacity, description, address, temperature?, relativeHumidity? }` |
| `POST` | `/api/stores` | Crear tienda | `{ name, url, telephone, countryCode, capacity, description, address }` | `201` `{ id }` |
| `PATCH` | `/api/stores/<id>` | Editar tienda | `{ url?, telephone?, capacity?, description? }` | `200` `{ ok: true }` |
| `DELETE` | `/api/stores/<id>` | Eliminar tienda | — | `204` |

### 8.3 Employees

| Método | Endpoint | Descripción | Cuerpo (JSON) | Respuesta |
|---|---|---|---|---|
| `GET` | `/api/employees` | Listar todos los empleados | — | `200` `[{ id, username, email, storeId, skills, dateOfContract }]` |
| `GET` | `/api/employees/<id>` | Obtener un empleado | — | `200` `{ id, username, email, storeId, skills, dateOfContract }` |
| `POST` | `/api/employees` | Crear empleado | `{ email, dateOfContract, skills, username, password, storeId }` | `201` `{ id }` |
| `PATCH` | `/api/employees/<id>` | Editar empleado | `{ skills?, storeId?, email? }` | `200` `{ ok: true }` |
| `DELETE` | `/api/employees/<id>` | Eliminar empleado | — | `204` |

### 8.4 Shelves

| Método | Endpoint | Descripción | Cuerpo (JSON) | Respuesta |
|---|---|---|---|---|
| `GET` | `/api/shelves` | Listar estanterías (filtro: `?storeId=`) | — | `200` `[{ id, name, maxCapacity, location, refStore, status }]` |
| `GET` | `/api/shelves/<id>` | Obtener una estantería | — | `200` `{ id, name, maxCapacity, location, refStore, status }` |
| `POST` | `/api/shelves` | Crear estantería | `{ name, maxCapacity, location, refStore }` | `201` `{ id }` |
| `PATCH` | `/api/shelves/<id>` | Editar estantería / cambiar estado | `{ name?, maxCapacity?, status? }` | `200` `{ ok: true }` |
| `DELETE` | `/api/shelves/<id>` | Eliminar estantería | — | `204` |

### 8.5 Inventory Items

| Método | Endpoint | Descripción | Cuerpo (JSON) | Respuesta |
|---|---|---|---|---|
| `GET` | `/api/inventory` | Listar ítems (filtros: `?storeId=`, `?productId=`) | — | `200` `[{ id, refStore, refShelf, refProduct, stockCount, shelfCount }]` |
| `GET` | `/api/inventory/<id>` | Obtener un ítem de inventario | — | `200` `{ id, refStore, refShelf, refProduct, stockCount, shelfCount }` |
| `POST` | `/api/inventory` | Crear ítem de inventario | `{ refStore, refShelf, refProduct, stockCount, shelfCount }` | `201` `{ id }` |
| `PATCH` | `/api/inventory/<id>` | Actualizar stock | `{ stockCount?, shelfCount? }` | `200` `{ ok: true }` |
| `DELETE` | `/api/inventory/<id>` | Eliminar ítem de inventario | — | `204` |

### 8.6 Notificaciones (Webhook Orion)

| Método | Endpoint | Descripción | Notas |
|---|---|---|---|
| `POST` | `/notify` | Receptor de notificaciones de Orion CB | Responde `200 OK` antes de procesar. Emite evento SocketIO. |

### 8.7 Suscripciones

| Método | Endpoint | Descripción | Respuesta |
|---|---|---|---|
| `POST` | `/api/subscriptions/register` | Forzar re-registro de todas las suscripciones | `200` `{ registered: [...ids] }` |
| `GET` | `/api/subscriptions` | Listar suscripciones activas en Orion | `200` `[{ id, description, status }]` |

### 8.8 Context Providers

| Método | Endpoint | Descripción | Parámetros | Respuesta |
|---|---|---|---|---|
| `GET` | `/api/context-providers/weather` | Clima exterior de una tienda (OpenWeatherMap) | `?storeId=<urn>` | `200` `{ temp, humidity, description, icon }` |

### 8.9 Códigos de error estándar

| Código HTTP | Situación |
|---|---|
| `400 Bad Request` | Payload inválido o campos requeridos ausentes |
| `404 Not Found` | Entidad no encontrada en Orion |
| `409 Conflict` | La entidad ya existe en Orion |
| `502 Bad Gateway` | Orion no responde o devuelve error |
| `503 Service Unavailable` | OpenWeatherMap no disponible |

---

## 9. Variables de Entorno y Configuración

El archivo `.env` en la raíz del proyecto debe contener:

```dotenv
# Orion Context Broker
ORION_HOST=localhost
ORION_PORT=1026

# Flask
FLASK_PORT=3000
FLASK_DEBUG=true
SECRET_KEY=change-me-in-production

# Notificaciones (URL que Orion usará para el callback)
NOTIFICATION_URL=http://localhost:3000/notify

# Context Provider IoT
SENSOR_PROVIDER_URL=http://localhost:3001

# OpenWeatherMap
OPENWEATHERMAP_API_KEY=your_api_key_here

# MongoDB (solo para referencia, Orion lo gestiona)
MONGO_DB_PORT=27017

# Fiware Service (opcional, para multitenancy)
FIWARE_SERVICE=retail
FIWARE_SERVICEPATH=/
```

---

## 10. Estructura de Directorios

```
P2/
├── .env                        # Variables de entorno (no versionar)
├── docker-compose.yml          # Orion CB + MongoDB
├── import-data                 # Script bash: carga datos iniciales en Orion
├── services                    # Script bash: gestión del ciclo de vida Docker
├── requirements.txt            # Dependencias Python
├── run.py                      # Punto de entrada: python run.py
└── app/
    ├── __init__.py             # create_app(), init socketio, register blueprints
    ├── config.py               # Clase Config con variables de entorno
    ├── orion_client.py         # Wrapper NGSIv2
    ├── subscriptions.py        # Registro de suscripciones y context providers
    ├── routes/
    │   ├── __init__.py
    │   ├── products.py
    │   ├── stores.py
    │   ├── employees.py
    │   ├── shelves.py
    │   ├── inventory.py
    │   ├── notifications.py    # POST /notify
    │   └── context_providers.py
    ├── templates/
    │   └── index.html          # Shell HTML
    └── static/
        ├── css/
        │   ├── main.css
        │   └── components.css
        ├── js/
        │   ├── app.js
        │   ├── api.js
        │   ├── socket.js
        │   ├── i18n.js
        │   ├── theme.js
        │   └── views/
        │       ├── products.js
        │       ├── stores.js
        │       ├── employees.js
        │       ├── shelves.js
        │       └── inventory.js
        └── i18n/
            ├── es.json
            └── en.json
```
