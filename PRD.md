# PRD — Product Requirements Document
## Aplicación Web FIWARE NGSIv2 — Retail Store Manager

**Versión**: 1.0  
**Fecha**: 17 de marzo de 2026  
**Estado**: Borrador  

---

## Tabla de Contenidos

1. [Resumen Ejecutivo](#1-resumen-ejecutivo)
2. [Objetivos Funcionales](#2-objetivos-funcionales)
3. [Casos de Uso](#3-casos-de-uso)
4. [Requisitos Funcionales](#4-requisitos-funcionales)
5. [Requisitos No Funcionales](#5-requisitos-no-funcionales)
6. [Restricciones y Suposiciones](#6-restricciones-y-suposiciones)
7. [Glosario](#7-glosario)

---

## 1. Resumen Ejecutivo

**Retail Store Manager** es una aplicación web que permite gestionar en tiempo real el inventario, el personal y las condiciones ambientales de una cadena de tiendas minoristas. La aplicación se apoya en el ecosistema **FIWARE** utilizando el **Orion Context Broker (v2)** como fuente de verdad para todas las entidades del sistema, y expone una interfaz web moderna y responsiva construida sobre **Flask** (backend) y **HTML/CSS/JS** (frontend).

La plataforma consume datos de dos tipos de **Context Providers**: sensores IoT instalados en las tiendas (temperatura y humedad) y una API meteorológica externa (OpenWeatherMap), permitiendo correlacionar condiciones ambientales internas con el clima exterior.

Las actualizaciones de datos se propagan al navegador en tiempo real mediante **WebSockets** (Flask-SocketIO), alimentados por el sistema de suscripciones y notificaciones de Orion Context Broker.

### Alcance

| En alcance | Fuera de alcance |
|---|---|
| CRUD de Products, Stores, Employees, Shelves, InventoryItems | Gestión de pedidos / facturación |
| Visualización de inventario por tienda | Integración con TPV / punto de venta |
| Notificaciones en tiempo real vía WebSocket | Autenticación y control de acceso (modelado, no implementado) |
| Integración con Context Providers IoT + meteoro | Despliegue en producción con HTTPS/TLS |
| Interfaz en español e inglés (i18n) | Aplicación móvil nativa |
| Tema visual dark/light | Analítica avanzada / BI |

---

## 2. Objetivos Funcionales

1. **Gestión centralizada de entidades**: proporcionar una interfaz CRUD completa para Products, Stores, Employees, Shelves e InventoryItems, mapeados como entidades NGSIv2 en Orion Context Broker.
2. **Visibilidad del inventario en tiempo real**: mostrar el stock actual (`stockCount`) y la cantidad en estanterías (`shelfCount`) de cada producto en cada tienda, actualizándose automáticamente sin recargar la página.
3. **Monitorización ambiental**: integrar lecturas de temperatura y humedad relativa provenientes de sensores IoT (context providers registrados en Orion) y del clima exterior (OpenWeatherMap), asociados a cada entidad `Store`.
4. **Notificaciones reactivas**: recibir notificaciones push de Orion ante cambios en el contexto y reenviarlas al frontend vía WebSocket, eliminando la necesidad de polling.
5. **Experiencia de usuario internacionalizada**: soportar español (ES) e inglés (EN) con traducción completa de la interfaz, sin recarga de página.
6. **Adaptabilidad visual**: permitir al usuario alternar entre modo oscuro y claro, con la preferencia persistida en `localStorage`.

---

## 3. Casos de Uso

### UC-01: Gestión de Products

| Campo | Valor |
|---|---|
| **Actor principal** | Empleado / Administrador |
| **Descripción** | El usuario puede listar, crear, editar y eliminar productos del catálogo. |
| **Precondición** | Orion Context Broker accesible en `localhost:1026`. |
| **Flujo principal** | 1. El usuario navega a la sección *Productos*. <br>2. Se muestra la lista de productos existentes (nombre, tamaño, precio, color). <br>3. El usuario selecciona *Nuevo Producto* y rellena el formulario. <br>4. El frontend envía `POST /api/products` al backend Flask. <br>5. Flask crea la entidad `urn:ngsi-ld:Product:{id}` en Orion vía `POST /v2/entities`. <br>6. La lista se actualiza automáticamente. |
| **Flujo alternativo** | Editar (PATCH) o eliminar (DELETE) un producto existente seleccionándolo en la lista. |
| **Postcondición** | La entidad Product existe (o ha sido modificada/eliminada) en Orion CB. |

### UC-02: Gestión de Stores

| Campo | Valor |
|---|---|
| **Actor principal** | Administrador |
| **Descripción** | El administrador puede crear, editar y eliminar tiendas, y visualizar sus datos ambientales en tiempo real. |
| **Precondición** | Orion CB accesible; context providers de sensores IoT registrados. |
| **Flujo principal** | 1. El administrador navega a *Tiendas*. <br>2. Se muestran las tiendas con sus datos: dirección, teléfono, temperatura, humedad. <br>3. Los valores de temperatura/humedad se actualizan en tiempo real vía WebSocket. <br>4. El administrador puede crear una nueva tienda con todos sus atributos. <br>5. Flask crea la entidad `urn:ngsi-ld:Store:{id}` en Orion. |
| **Flujo alternativo** | El administrador edita la capacidad (`capacity`) o descripción de una tienda existente. |
| **Postcondición** | La entidad Store existe/está actualizada en Orion CB; los dashboards muestran datos actualizados. |

### UC-03: Gestión de Employees

| Campo | Valor |
|---|---|
| **Actor principal** | Administrador |
| **Descripción** | El administrador gestiona el personal: alta, baja y modificación de empleados, con asignación a tiendas. |
| **Precondición** | Existe al menos una Store en el sistema. |
| **Flujo principal** | 1. El administrador navega a *Empleados*. <br>2. Se lista el personal con nombre, email, tienda asignada y habilidades. <br>3. Al crear un empleado se rellena: email, fecha de contrato, skills, username, password (se almacena hasheado), storeId. <br>4. Flask crea `urn:ngsi-ld:Employee:{id}` en Orion. <br>5. Los usuarios conectados reciben una notificación WebSocket de alta de empleado. |
| **Flujo alternativo** | Baja de empleado: DELETE en Orion + notificación WebSocket "baja de empleado". |
| **Postcondición** | Entidad Employee creada/modificada/eliminada en Orion; todos los clientes conectados notificados. |

### UC-04: Gestión de Shelves

| Campo | Valor |
|---|---|
| **Actor principal** | Empleado / Administrador |
| **Descripción** | Gestión de estanterías físicas en cada tienda. |
| **Precondición** | Existe al menos una Store en el sistema. |
| **Flujo principal** | 1. El usuario navega a *Estanterías*. <br>2. Selecciona una tienda para ver sus estanterías. <br>3. Puede crear nuevas estanterías asignadas a esa tienda (nombre, capacidad máxima, localización GPS). <br>4. Al activar/desactivar una estantería (cambio de estado), los usuarios conectados reciben una notificación WebSocket. |
| **Postcondición** | Las entidades Shelf están sincronizadas en Orion; cambios de estado notificados en tiempo real. |

### UC-05: Visualización del Inventario

| Campo | Valor |
|---|---|
| **Actor principal** | Empleado / Administrador |
| **Descripción** | Panel de inventario que cruza tiendas, estanterías y productos mostrando niveles de stock. |
| **Precondición** | Existen entidades Store, Shelf, Product e InventoryItem en Orion. |
| **Flujo principal** | 1. El usuario navega a *Inventario*. <br>2. Puede filtrar por tienda y/o por producto. <br>3. Se presenta una tabla/grid con columnas: Producto, Tienda, Estantería, Stock Total, Stock en Estantería. <br>4. Cuando Orion notifica un cambio de stock, la fila correspondiente se actualiza en tiempo real vía WebSocket. |
| **Postcondición** | El usuario visualiza el inventario actualizado sin recargar la página. |

### UC-06: Notificaciones en Tiempo Real

| Campo | Valor |
|---|---|
| **Actor principal** | Sistema (Orion CB) / Cualquier usuario conectado |
| **Descripción** | El sistema emite notificaciones push al frontend ante eventos de contexto. |
| **Precondición** | Suscripciones Orion registradas al arrancar Flask; conexión WebSocket establecida en el navegador. |
| **Flujo principal** | 1. Se produce un cambio de contexto en Orion (stock, temperatura, alta/baja empleado, estado estantería). <br>2. Orion envía `POST /notify` al backend Flask. <br>3. Flask procesa la notificación y hace broadcast via `flask_socketio.emit()`. <br>4. El front actualiza la vista correspondiente sin recargar la página. |
| **Tipos de eventos** | `inventory_update`, `env_update` (temperatura/humedad), `employee_event` (alta/baja), `shelf_status` |

---

## 4. Requisitos Funcionales

### RF-01: CRUD de Products

| ID | Requisito |
|---|---|
| RF-01.1 | El sistema debe listar todos los productos almacenados en Orion CB. |
| RF-01.2 | El usuario debe poder crear un producto con los atributos: `name` (Text), `size` (Text: S/M/L), `price` (Number), `color` (Text, formato hexadecimal `#RRGGBB`). |
| RF-01.3 | El usuario debe poder editar cualquier atributo de un producto existente mediante un formulario de edición en línea o modal. |
| RF-01.4 | El usuario debe poder eliminar un producto. El sistema debe mostrar una confirmación antes de ejecutar el DELETE. |
| RF-01.5 | El campo `color` debe mostrarse en la UI como un selector de color (`<input type="color">`) con previsualización del valor hexadecimal. |

### RF-02: CRUD de Stores

| ID | Requisito |
|---|---|
| RF-02.1 | El sistema debe listar todas las tiendas con sus atributos principales (nombre, dirección, teléfono, capacidad). |
| RF-02.2 | El usuario debe poder crear una tienda con: `name`, `url`, `telephone`, `countryCode`, `capacity`, `description`, `address` (streetAddress, addressLocality, addressRegion). |
| RF-02.3 | Los atributos `temperature` y `relativeHumidity` de una Store se obtienen de los context providers registrados y se muestran en la tarjeta/detalle de la tienda. |
| RF-02.4 | El usuario debe poder editar los atributos estáticos de una tienda (no los dinámicos de sensores). |
| RF-02.5 | El usuario debe poder eliminar una tienda (con confirmación previa). |
| RF-02.6 | La vista de detalle de tienda debe incluir un widget de temperatura/humedad que se actualice en tiempo real. |

### RF-03: CRUD de Employees

| ID | Requisito |
|---|---|
| RF-03.1 | El sistema debe listar todos los empleados con: nombre/username, email, tienda asignada y habilidades. |
| RF-03.2 | Al crear un empleado se deben recoger los campos: `email`, `dateOfContract` (Date), `skills` (lista de texto), `username`, `password` (almacenado hasheado, fuera del alcance de NGSIv2), `storeId` (referencia a Store). |
| RF-03.3 | El administrador debe poder editar los `skills` y la tienda asignada (`storeId`) de un empleado. |
| RF-03.4 | El administrador debe poder eliminar un empleado con confirmación previa. |
| RF-03.5 | Al crear o eliminar un empleado, todos los usuarios conectados deben recibir una notificación WebSocket de tipo `employee_event`. |

### RF-04: CRUD de Shelves

| ID | Requisito |
|---|---|
| RF-04.1 | El sistema debe listar las estanterías, filtrables por tienda. |
| RF-04.2 | El usuario debe poder crear una estantería con: `name`, `maxCapacity` (Number), `location` (coordenadas GeoJSON), `refStore` (referencia a Store). |
| RF-04.3 | El usuario debe poder editar el nombre y la capacidad máxima de una estantería. |
| RF-04.4 | El usuario debe poder cambiar el estado de una estantería (activa / inactiva / en mantenimiento). Dicho cambio debe disparar una notificación WebSocket de tipo `shelf_status`. |
| RF-04.5 | El usuario debe poder eliminar una estantería con confirmación previa. |

### RF-05: CRUD de InventoryItems

| ID | Requisito |
|---|---|
| RF-05.1 | El sistema debe poder crear un InventoryItem con referencias a Store, Shelf y Product, y valores iniciales de `stockCount` y `shelfCount`. |
| RF-05.2 | El usuario debe poder actualizar `stockCount` y `shelfCount` desde la interfaz. |
| RF-05.3 | El sistema debe poder eliminar un InventoryItem con confirmación previa. |
| RF-05.4 | Cualquier cambio en `stockCount` o `shelfCount` debe disparar una notificación WebSocket de tipo `inventory_update` a todos los clientes conectados. |

### RF-06: Panel de Inventario

| ID | Requisito |
|---|---|
| RF-06.1 | El panel debe presentar una tabla con columnas: Producto, Tienda, Estantería, Stock Total (`stockCount`), Stock en Estantería (`shelfCount`). |
| RF-06.2 | El panel debe incluir filtros por tienda y por producto (dropdowns con los datos de Orion). |
| RF-06.3 | Las filas deben actualizarse en tiempo real cuando llegue un evento `inventory_update` vía WebSocket, resaltando visualmente la fila modificada. |
| RF-06.4 | Se debe mostrar una indicación visual (badge de color) cuando el `stockCount` cae por debajo de un umbral configurable (p.ej. < 5 unidades). |

### RF-07: Integración con Orion Context Broker

| ID | Requisito |
|---|---|
| RF-07.1 | Toda la persistencia de datos debe realizarse exclusivamente a través de la API NGSIv2 de Orion CB. No se usará una base de datos propia en el backend Flask. |
| RF-07.2 | El backend debe implementar un módulo `orion_client.py` que encapsule todas las llamadas HTTP a Orion (GET entities, POST entity, PATCH entity, DELETE entity, GET/POST/DELETE subscriptions). |
| RF-07.3 | Las peticiones a Orion deben incluir las cabeceras `Content-Type: application/json` y, cuando corresponda, `Fiware-Service` y `Fiware-ServicePath`. |
| RF-07.4 | Los errores de Orion (4xx / 5xx) deben capturarse y devolverse al frontend con un mensaje descriptivo en el idioma activo. |

### RF-08: Suscripciones y Registro de Context Providers

| ID | Requisito |
|---|---|
| RF-08.1 | Al arrancar la aplicación Flask (`app.py`), el módulo `subscriptions.py` debe registrar automáticamente las siguientes suscripciones en Orion: <br>• Cambios en `stockCount`/`shelfCount` de entidades `InventoryItem` → POST a `/notify`. <br>• Cambios en `temperature`/`relativeHumidity` de entidades `Store` → POST a `/notify`. <br>• Creación/eliminación de entidades `Employee` → POST a `/notify`. <br>• Cambios en el atributo `status` de entidades `Shelf` → POST a `/notify`. |
| RF-08.2 | El módulo debe comprobar si una suscripción equivalente ya existe antes de crearla (idempotencia). |
| RF-08.3 | El registro de Context Providers IoT (temperatura/humedad) debe realizarse con `POST /v2/registrations` apuntando a la URL del simulador de sensores. |
| RF-08.4 | La URL base de notificación (callback de Orion) debe ser configurable vía variable de entorno `NOTIFICATION_URL` (por defecto `http://localhost:3000/notify`). |

### RF-09: Endpoint de Notificaciones

| ID | Requisito |
|---|---|
| RF-09.1 | Flask debe exponer el endpoint `POST /notify` accesible por Orion CB. |
| RF-09.2 | El endpoint debe parsear el payload NGSIv2 de la notificación, identificar el tipo de entidad y el tipo de cambio, y hacer `socketio.emit()` con el evento correspondiente y los datos relevantes. |
| RF-09.3 | El endpoint debe responder `200 OK` a Orion inmediatamente, antes de procesar la notificación, para evitar reintentos. |
| RF-09.4 | Los eventos WebSocket emitidos deben tener el formato: `{ "event": "<tipo>", "entityId": "<id>", "data": { ... } }`. |

### RF-10: Context Providers Externos

| ID | Requisito |
|---|---|
| RF-10.1 | El backend debe integrar un **Context Provider de sensores IoT** registrado en Orion vía `POST /v2/registrations`. Orion redirigirá las consultas de `temperature`/`relativeHumidity` de las Stores a este proveedor. |
| RF-10.2 | El backend debe integrar la **API de OpenWeatherMap** para obtener el clima exterior de la ciudad de cada tienda (basándose en `countryCode` y `addressLocality`). |
| RF-10.3 | Los datos de clima exterior deben ser accesibles a través del endpoint `GET /api/context-providers/weather?storeId=<id>`. |
| RF-10.4 | Las llamadas a OpenWeatherMap deben cachearse por un mínimo de 10 minutos para evitar exceder el límite de peticiones gratuitas. |

---

## 5. Requisitos No Funcionales

### RNF-01: Rendimiento

| ID | Requisito |
|---|---|
| RNF-01.1 | El tiempo de respuesta del backend a peticiones CRUD debe ser inferior a **500 ms en el percentil 95** en condiciones normales de carga. |
| RNF-01.2 | La carga inicial de la aplicación (primera página) debe completarse en menos de **2 segundos** en una conexión de 20 Mbps. |
| RNF-01.3 | El frontend debe implementar caché local (objeto JS o `sessionStorage`) de las entidades listadas para evitar peticiones redundantes a Orion mientras no haya cambios de contexto. |
| RNF-01.4 | Las llamadas a la API de OpenWeatherMap deben cachearse **10 minutos** en el backend (p.ej. con `cachetools.TTLCache`). |

### RNF-02: Usabilidad

| ID | Requisito |
|---|---|
| RNF-02.1 | La interfaz debe ser **responsive**: adaptarse correctamente a resoluciones de 375 px (móvil), 768 px (tablet) y 1280 px+ (escritorio) sin pérdida de funcionalidad. |
| RNF-02.2 | El diseño debe cumplir los criterios de accesibilidad **WCAG 2.1 nivel AA**: contraste suficiente, etiquetas ARIA en formularios, navegación por teclado. |
| RNF-02.3 | Todas las operaciones destructivas (DELETE) deben requerir una confirmación explícita del usuario (modal de confirmación). |
| RNF-02.4 | El sistema debe proporcionar **feedback visual** inmediato (spinner, toast de éxito/error) para todas las operaciones asíncronas. |
| RNF-02.5 | La aplicación debe funcionar en los últimos dos releases de Chrome, Firefox, Edge y Safari. |

### RNF-03: Internacionalización (i18n)

| ID | Requisito |
|---|---|
| RNF-03.1 | La interfaz debe soportar dos idiomas: **Español (ES)** e **Inglés (EN)**. |
| RNF-03.2 | Los textos de la interfaz deben almacenarse en archivos JSON de traducción (`/static/i18n/es.json`, `/static/i18n/en.json`). |
| RNF-03.3 | El cambio de idioma debe realizarse **sin recargar la página**, actualizando dinámicamente todos los textos del DOM mediante un módulo JS de i18n. |
| RNF-03.4 | La preferencia de idioma del usuario debe persistirse en `localStorage` y aplicarse automáticamente al cargar la aplicación. |
| RNF-03.5 | Los mensajes de error y notificación del backend también deben estar internacionalizados. |

### RNF-04: Tema Visual Dark / Light

| ID | Requisito |
|---|---|
| RNF-04.1 | La aplicación debe ofrecer un toggle visible (botón en la barra de navegación) para alternar entre modo **oscuro** y **claro**. |
| RNF-04.2 | Los temas deben implementarse exclusivamente mediante **variables CSS** (`--color-bg`, `--color-text`, `--color-primary`, etc.) y la clase `.dark` en el elemento `<html>`. |
| RNF-04.3 | La preferencia de tema debe persistirse en `localStorage` bajo la clave `theme`. |
| RNF-04.4 | Al cargar la página, si el usuario no tiene preferencia guardada, se debe respetar la preferencia del sistema operativo (`prefers-color-scheme`). |
| RNF-04.5 | El cambio de tema debe ser instantáneo, sin parpadeo ni FOUC (*Flash of Unstyled Content*). |

### RNF-05: Seguridad

| ID | Requisito |
|---|---|
| RNF-05.1 | Los passwords de empleados **no deben almacenarse en texto plano** en Orion; deben hashearse con bcrypt o Argon2 antes de persistirse. |
| RNF-05.2 | En entornos de producción, la comunicación entre el navegador y el backend debe realizarse sobre **HTTPS**. |
| RNF-05.3 | El endpoint `POST /notify` debe validar que la petición proviene de Orion CB (p.ej. comprobando la IP de origen o un token secreto configurable). |
| RNF-05.4 | Las claves de API externas (OpenWeatherMap) deben cargarse desde **variables de entorno**, nunca desde el código fuente. |
| RNF-05.5 | El frontend no debe exponer datos sensibles (passwords) en el DOM ni en los payloads WebSocket. |

---

## 6. Restricciones y Suposiciones

### Restricciones técnicas
- El sistema requiere **Orion Context Broker v2 (≥ 4.1.0)** y **MongoDB 6.0** ejecutándose (configurados en `docker-compose.yml`).
- El backend Flask se ejecuta localmente en el puerto **3000** (configurable vía `TUTORIAL_APP_PORT`).
- Se utiliza **NGSIv2** (no NGSI-LD) para todas las operaciones con Orion CB en esta versión.
- Los identificadores de entidad siguen el patrón `urn:ngsi-ld:{Type}:{id}` para facilitar la migración futura a NGSI-LD.

### Suposiciones
- Se asume que los sensores IoT están simulados mediante un Context Provider configurable en la URL `SENSOR_PROVIDER_URL` (variable de entorno).
- Se asume que el usuario tiene una API key de OpenWeatherMap válida, configurada en `OPENWEATHERMAP_API_KEY`.
- La autenticación de usuarios (login/logout) está **fuera del alcance de esta versión**; el sistema asume que todos los usuarios de la UI tienen acceso completo.

---

## 7. Glosario

| Término | Definición |
|---|---|
| **Orion Context Broker** | Componente FIWARE que gestiona información de contexto (entidades) y envía notificaciones cuando los valores cambian. |
| **NGSIv2** | API RESTful estándar para la gestión de información de contexto, definida por FIWARE Foundation. |
| **Context Provider** | Servicio externo registrado en Orion que proporciona valores de atributos que Orion no gestiona directamente. |
| **Entity** | Unidad de información en NGSIv2. Tiene un `id`, un `type` y un conjunto de atributos clave-valor. |
| **Subscription** | Configuración en Orion que define un webhook al que se envían notificaciones cuando cambian atributos de ciertas entidades. |
| **SocketIO** | Protocolo de comunicación bidireccional en tiempo real basado en WebSockets, usado para propagar notificaciones al frontend. |
| **CRUD** | Create, Read, Update, Delete — operaciones básicas sobre entidades. |
| **InventoryItem** | Entidad NGSIv2 que representa la presencia de un producto en una estantería de una tienda concreta, con conteo de stock. |
| **i18n** | Internacionalización: preparación de una aplicación para soportar múltiples idiomas. |
| **FOUC** | Flash of Unstyled Content — parpadeo visual que ocurre cuando el CSS se aplica después del renderizado inicial del HTML. |
