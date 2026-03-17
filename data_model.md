# Data Model — Modelo de Datos NGSIv2
## Aplicación Web FIWARE NGSIv2 — Retail Store Manager

**Versión**: 1.0  
**Fecha**: 17 de marzo de 2026  

---

## Tabla de Contenidos

1. [Introducción al Formato NGSIv2](#1-introducción-al-formato-ngsiv2)
2. [Entidad: Employee](#2-entidad-employee)
3. [Entidad: Store](#3-entidad-store)
4. [Entidad: Product](#4-entidad-product)
5. [Entidad: Shelf](#5-entidad-shelf)
6. [Entidad: InventoryItem](#6-entidad-inventoryitem)
7. [Relaciones entre Entidades](#7-relaciones-entre-entidades)
8. [Diagrama UML](#8-diagrama-uml)
9. [Ejemplos JSON Completos](#9-ejemplos-json-completos)

---

## 1. Introducción al Formato NGSIv2

Todas las entidades de la aplicación se representan según el estándar **NGSIv2** y se persisten en **Orion Context Broker**. Cada entidad tiene la siguiente estructura base:

```json
{
  "id":   "<URN>",
  "type": "<EntityType>",
  "<atributo>": {
    "type":  "<NGSIv2Type>",
    "value": <valor>,
    "metadata": {}
  }
}
```

### Convenciones de nomenclatura

| Aspecto | Convención | Ejemplo |
|---|---|---|
| **ID de entidad** | `urn:ngsi-ld:{Type}:{identificador}` | `urn:ngsi-ld:Store:001` |
| **Tipo de entidad** | PascalCase, en inglés | `InventoryItem` |
| **Nombre de atributo** | camelCase | `stockCount`, `relativeHumidity` |
| **Atributos de referencia** | prefijo `ref` + tipo referenciado | `refStore`, `refProduct` |
| **Tipos NGSIv2 usados** | `Text`, `Number`, `Integer`, `Float`, `DateTime`, `Array`, `StructuredValue`, `geo:json` | — |

### Nota sobre passwords
El atributo `password` del `Employee` se almacena como `Text` en Orion, pero la implementación del backend **debe hashear** el valor con bcrypt o Argon2 antes de persistirlo. Nunca se debe almacenar en texto plano.

---

## 2. Entidad: Employee

Representa a un empleado de la cadena de tiendas.

### Esquema de atributos

| Atributo | Tipo NGSIv2 | Descripción | Obligatorio | Ejemplo |
|---|---|---|---|---|
| `id` | — (URN) | Identificador único | Sí | `urn:ngsi-ld:Employee:emp001` |
| `type` | — | Siempre `"Employee"` | Sí | `"Employee"` |
| `username` | `Text` | Nombre de usuario para login | Sí | `"jsmith"` |
| `email` | `Text` | Correo electrónico corporativo | Sí | `"j.smith@retail.de"` |
| `password` | `Text` | Hash bcrypt del password | Sí | `"$2b$12$abc..."` |
| `dateOfContract` | `DateTime` | Fecha de alta en la empresa (ISO 8601) | Sí | `"2024-03-15T00:00:00Z"` |
| `skills` | `Array` | Lista de habilidades del empleado | No | `["ventas", "logística"]` |
| `storeId` | `Text` | ID de la tienda asignada (referencia a Store) | Sí | `"urn:ngsi-ld:Store:001"` |

### Definición completa

```json
{
  "id": "urn:ngsi-ld:Employee:emp001",
  "type": "Employee",
  "username":        { "type": "Text",     "value": "jsmith" },
  "email":           { "type": "Text",     "value": "j.smith@retail.de" },
  "password":        { "type": "Text",     "value": "$2b$12$abc..." },
  "dateOfContract":  { "type": "DateTime", "value": "2024-03-15T00:00:00Z" },
  "skills":          { "type": "Array",    "value": ["ventas", "logística"] },
  "storeId":         { "type": "Text",     "value": "urn:ngsi-ld:Store:001" }
}
```

---

## 3. Entidad: Store

Representa una tienda física de la cadena. Incluye atributos estáticos (dirección, contacto) y atributos dinámicos proporcionados por sensores IoT (temperatura, humedad).

### Esquema de atributos

| Atributo | Tipo NGSIv2 | Descripción | Obligatorio | Ejemplo |
|---|---|---|---|---|
| `id` | — (URN) | Identificador único | Sí | `urn:ngsi-ld:Store:001` |
| `type` | — | Siempre `"Store"` | Sí | `"Store"` |
| `name` | `Text` | Nombre comercial de la tienda | Sí | `"Bösebrücke Einkauf"` |
| `url` | `Text` | URL de la web de la tienda | No | `"http://www.bose-einkauf.de"` |
| `telephone` | `Text` | Número de teléfono | No | `"+49 30 1234567"` |
| `countryCode` | `Text` | Código de país ISO 3166-1 alpha-2 | Sí | `"DE"` |
| `capacity` | `Integer` | Capacidad máxima en personas | Sí | `50` |
| `description` | `Text` | Descripción de la tienda | No | `"Tienda del vecindario"` |
| `address` | `StructuredValue` | Dirección postal (objeto embebido) | Sí | Ver abajo |
| `temperature` | `Float` | Temperatura interior en °C (de sensor IoT) | No (dinámico) | `21.5` |
| `relativeHumidity` | `Float` | Humedad relativa interior en % (de sensor IoT) | No (dinámico) | `58.3` |

#### Sub-estructura de `address`

```json
{
  "type": "StructuredValue",
  "value": {
    "streetAddress":   "Bösebrückestraße 12",
    "addressLocality": "Berlin",
    "addressRegion":   "Prenzlauer Berg"
  }
}
```

### Definición completa

```json
{
  "id": "urn:ngsi-ld:Store:001",
  "type": "Store",
  "name":             { "type": "Text",            "value": "Bösebrücke Einkauf" },
  "url":              { "type": "Text",            "value": "http://www.bose-einkauf.de" },
  "telephone":        { "type": "Text",            "value": "+49 30 1234567" },
  "countryCode":      { "type": "Text",            "value": "DE" },
  "capacity":         { "type": "Integer",         "value": 50 },
  "description":      { "type": "Text",            "value": "Tienda del vecindario en Prenzlauer Berg" },
  "address": {
    "type": "StructuredValue",
    "value": {
      "streetAddress":   "Bösebrückestraße 12",
      "addressLocality": "Berlin",
      "addressRegion":   "Prenzlauer Berg"
    }
  },
  "temperature":        { "type": "Float", "value": 21.5 },
  "relativeHumidity":   { "type": "Float", "value": 58.3 }
}
```

> **Nota**: `temperature` y `relativeHumidity` son atributos dinámicos. Su valor real es proporcionado por el Context Provider de sensores IoT registrado en Orion; Orion los reenvía en la respuesta al consultar la entidad.

---

## 4. Entidad: Product

Representa un artículo del catálogo de productos.

### Esquema de atributos

| Atributo | Tipo NGSIv2 | Descripción | Obligatorio | Ejemplo |
|---|---|---|---|---|
| `id` | — (URN) | Identificador único | Sí | `urn:ngsi-ld:Product:001` |
| `type` | — | Siempre `"Product"` | Sí | `"Product"` |
| `name` | `Text` | Nombre del producto | Sí | `"Apples"` |
| `size` | `Text` | Talla / tamaño (valores: `S`, `M`, `L`) | Sí | `"M"` |
| `price` | `Number` | Precio en euros | Sí | `1.99` |
| `color` | `Text` | Color identificativo en hexadecimal `#RRGGBB` | Sí | `"#FF0000"` |

### Definición completa

```json
{
  "id": "urn:ngsi-ld:Product:001",
  "type": "Product",
  "name":  { "type": "Text",   "value": "Apples" },
  "size":  { "type": "Text",   "value": "M" },
  "price": { "type": "Number", "value": 1.99 },
  "color": { "type": "Text",   "value": "#FF0000" }
}
```

> **Validación del campo `color`**: el backend debe validar que el valor sigue el patrón `^#[0-9A-Fa-f]{6}$` antes de persistirlo en Orion.

---

## 5. Entidad: Shelf

Representa una estantería física dentro de una tienda.

### Esquema de atributos

| Atributo | Tipo NGSIv2 | Descripción | Obligatorio | Ejemplo |
|---|---|---|---|---|
| `id` | — (URN) | Identificador único | Sí | `urn:ngsi-ld:Shelf:unit001` |
| `type` | — | Siempre `"Shelf"` | Sí | `"Shelf"` |
| `name` | `Text` | Nombre o etiqueta de la estantería | Sí | `"Corner Unit"` |
| `maxCapacity` | `Integer` | Número máximo de unidades que puede almacenar | Sí | `50` |
| `location` | `geo:json` | Coordenadas geográficas (punto GeoJSON) | No | Ver abajo |
| `refStore` | `Text` | ID del Store al que pertenece | Sí | `"urn:ngsi-ld:Store:001"` |
| `status` | `Text` | Estado operativo: `active`, `inactive`, `maintenance` | Sí | `"active"` |

#### Sub-estructura de `location`

```json
{
  "type": "geo:json",
  "value": {
    "type": "Point",
    "coordinates": [13.3986, 52.5547]
  }
}
```

### Definición completa

```json
{
  "id": "urn:ngsi-ld:Shelf:unit001",
  "type": "Shelf",
  "name":        { "type": "Text",    "value": "Corner Unit" },
  "maxCapacity": { "type": "Integer", "value": 50 },
  "location": {
    "type": "geo:json",
    "value": { "type": "Point", "coordinates": [13.3986, 52.5547] }
  },
  "refStore":    { "type": "Text",    "value": "urn:ngsi-ld:Store:001" },
  "status":      { "type": "Text",    "value": "active" }
}
```

---

## 6. Entidad: InventoryItem

Representa la presencia de un Product concreto en una Shelf de una Store. Es la entidad que vincula las tres entidades anteriores y contiene los contadores de stock.

### Esquema de atributos

| Atributo | Tipo NGSIv2 | Descripción | Obligatorio | Ejemplo |
|---|---|---|---|---|
| `id` | — (URN) | Identificador único | Sí | `urn:ngsi-ld:InventoryItem:001` |
| `type` | — | Siempre `"InventoryItem"` | Sí | `"InventoryItem"` |
| `refStore` | `Text` | ID del Store | Sí | `"urn:ngsi-ld:Store:001"` |
| `refShelf` | `Text` | ID de la Shelf donde está el producto | Sí | `"urn:ngsi-ld:Shelf:unit001"` |
| `refProduct` | `Text` | ID del Product | Sí | `"urn:ngsi-ld:Product:001"` |
| `stockCount` | `Integer` | Cantidad total en stock en la tienda | Sí | `10` |
| `shelfCount` | `Integer` | Cantidad actualmente en la estantería | Sí | `5` |

### Definición completa

```json
{
  "id": "urn:ngsi-ld:InventoryItem:001",
  "type": "InventoryItem",
  "refStore":   { "type": "Text",    "value": "urn:ngsi-ld:Store:001" },
  "refShelf":   { "type": "Text",    "value": "urn:ngsi-ld:Shelf:unit001" },
  "refProduct": { "type": "Text",    "value": "urn:ngsi-ld:Product:001" },
  "stockCount": { "type": "Integer", "value": 10 },
  "shelfCount": { "type": "Integer", "value": 5 }
}
```

> **Invariante**: `shelfCount <= stockCount`. El backend debe validar esta restricción en los endpoints `POST /api/inventory` y `PATCH /api/inventory/<id>`.

---

## 7. Relaciones entre Entidades

Las relaciones se implementan mediante atributos de referencia (tipo `Text` con el URN de la entidad destino), siguiendo la convención NGSIv2 para **entidades relacionadas**.

| Relación | Cardinalidad | Atributo de referencia | Descripción |
|---|---|---|---|
| `Employee` → `Store` | N : 1 | `Employee.storeId` | Un empleado está asignado a exactamente una tienda. Una tienda puede tener múltiples empleados. |
| `Shelf` → `Store` | N : 1 | `Shelf.refStore` | Una estantería pertenece a exactamente una tienda. Una tienda puede tener múltiples estanterías. |
| `InventoryItem` → `Store` | N : 1 | `InventoryItem.refStore` | Un ítem de inventario pertenece a una tienda concreta. |
| `InventoryItem` → `Shelf` | N : 1 | `InventoryItem.refShelf` | Un ítem de inventario está colocado en una estantería concreta. |
| `InventoryItem` → `Product` | N : 1 | `InventoryItem.refProduct` | Un ítem de inventario representa un producto concreto. |

### Navegabilidad

- Para obtener todos los productos de una tienda: `GET /v2/entities?type=InventoryItem&q=refStore==urn:ngsi-ld:Store:001`
- Para obtener todos los empleados de una tienda: `GET /v2/entities?type=Employee&q=storeId==urn:ngsi-ld:Store:001`
- Para obtener todas las estanterías de una tienda: `GET /v2/entities?type=Shelf&q=refStore==urn:ngsi-ld:Store:001`

---

## 8. Diagrama UML

```mermaid
classDiagram
    direction LR

    class Employee {
        +String id
        +String type
        +String username
        +String email
        +String password
        +DateTime dateOfContract
        +Array~String~ skills
        +String storeId
    }

    class Store {
        +String id
        +String type
        +String name
        +String url
        +String telephone
        +String countryCode
        +Integer capacity
        +String description
        +StructuredValue address
        +Float temperature
        +Float relativeHumidity
    }

    class Product {
        +String id
        +String type
        +String name
        +String size
        +Number price
        +String color
    }

    class Shelf {
        +String id
        +String type
        +String name
        +Integer maxCapacity
        +GeoJSON location
        +String refStore
        +String status
    }

    class InventoryItem {
        +String id
        +String type
        +String refStore
        +String refShelf
        +String refProduct
        +Integer stockCount
        +Integer shelfCount
    }

    %% Relaciones
    Employee "N" --> "1" Store : storeId
    Shelf    "N" --> "1" Store : refStore
    InventoryItem "N" --> "1" Store   : refStore
    InventoryItem "N" --> "1" Shelf   : refShelf
    InventoryItem "N" --> "1" Product : refProduct
```

---

## 9. Ejemplos JSON Completos

Los siguientes ejemplos están basados en los datos de prueba del script `import-data` (tiendas reales de Berlín, productos de frutas). Representan el formato exacto que devuelve Orion CB al consultar las entidades.

### 9.1 Store — Bösebrücke Einkauf (Store:001)

```json
{
  "id":   "urn:ngsi-ld:Store:001",
  "type": "Store",
  "name": {
    "type":  "Text",
    "value": "Bösebrücke Einkauf"
  },
  "address": {
    "type": "StructuredValue",
    "value": {
      "streetAddress":   "Bösebrückestraße 12",
      "addressLocality": "Berlin",
      "addressRegion":   "Prenzlauer Berg"
    }
  },
  "url": {
    "type":  "Text",
    "value": "http://www.bose-einkauf.de"
  },
  "telephone": {
    "type":  "Text",
    "value": "+49 30 1234567"
  },
  "countryCode": {
    "type":  "Text",
    "value": "DE"
  },
  "capacity": {
    "type":  "Integer",
    "value": 50
  },
  "description": {
    "type":  "Text",
    "value": "Tienda de barrio en Prenzlauer Berg, especializada en productos frescos."
  },
  "temperature": {
    "type":  "Float",
    "value": 21.5,
    "metadata": { "unitCode": { "type": "Text", "value": "CEL" } }
  },
  "relativeHumidity": {
    "type":  "Float",
    "value": 58.3,
    "metadata": { "unitCode": { "type": "Text", "value": "P1" } }
  }
}
```

### 9.2 Store — Checkpoint Markt (Store:002)

```json
{
  "id":   "urn:ngsi-ld:Store:002",
  "type": "Store",
  "name": { "type": "Text", "value": "Checkpoint Markt" },
  "address": {
    "type": "StructuredValue",
    "value": {
      "streetAddress":   "Friedrichstraße 44",
      "addressLocality": "Berlin",
      "addressRegion":   "Kreuzberg"
    }
  },
  "url":         { "type": "Text",    "value": "http://www.checkpoint-markt.de" },
  "telephone":   { "type": "Text",    "value": "+49 30 9876543" },
  "countryCode": { "type": "Text",    "value": "DE" },
  "capacity":    { "type": "Integer", "value": 60 },
  "description": { "type": "Text",    "value": "Mercado central en Kreuzberg." },
  "temperature":       { "type": "Float", "value": 19.8 },
  "relativeHumidity":  { "type": "Float", "value": 62.1 }
}
```

### 9.3 Store — East Side Galleria (Store:003)

```json
{
  "id":   "urn:ngsi-ld:Store:003",
  "type": "Store",
  "name": { "type": "Text", "value": "East Side Galleria" },
  "address": {
    "type": "StructuredValue",
    "value": {
      "streetAddress":   "Mühlenstraße 78",
      "addressLocality": "Berlin",
      "addressRegion":   "Friedrichshain"
    }
  },
  "url":         { "type": "Text",    "value": "http://www.eastsidegalleria.de" },
  "telephone":   { "type": "Text",    "value": "+49 30 5551234" },
  "countryCode": { "type": "Text",    "value": "DE" },
  "capacity":    { "type": "Integer", "value": 80 },
  "description": { "type": "Text",    "value": "Gran superficie en Friedrichshain junto al East Side Gallery." },
  "temperature":       { "type": "Float", "value": 20.2 },
  "relativeHumidity":  { "type": "Float", "value": 55.7 }
}
```

### 9.4 Store — Tower Trödelmarkt (Store:004)

```json
{
  "id":   "urn:ngsi-ld:Store:004",
  "type": "Store",
  "name": { "type": "Text", "value": "Tower Trödelmarkt" },
  "address": {
    "type": "StructuredValue",
    "value": {
      "streetAddress":   "Turmstraße 1",
      "addressLocality": "Berlin",
      "addressRegion":   "Mitte"
    }
  },
  "url":         { "type": "Text",    "value": "http://www.tower-troedelmarkt.de" },
  "telephone":   { "type": "Text",    "value": "+49 30 1112233" },
  "countryCode": { "type": "Text",    "value": "DE" },
  "capacity":    { "type": "Integer", "value": 45 },
  "description": { "type": "Text",    "value": "Mercadillo en el corazón de Berlín Mitte." },
  "temperature":       { "type": "Float", "value": 22.0 },
  "relativeHumidity":  { "type": "Float", "value": 50.0 }
}
```

### 9.5 Products (frutas del catálogo)

```json
[
  { "id": "urn:ngsi-ld:Product:001", "type": "Product",
    "name": { "type": "Text",   "value": "Apples" },
    "size": { "type": "Text",   "value": "M" },
    "price":{ "type": "Number", "value": 1.99 },
    "color":{ "type": "Text",   "value": "#FF0000" } },

  { "id": "urn:ngsi-ld:Product:002", "type": "Product",
    "name": { "type": "Text",   "value": "Bananas" },
    "size": { "type": "Text",   "value": "L" },
    "price":{ "type": "Number", "value": 1.55 },
    "color":{ "type": "Text",   "value": "#FFE135" } },

  { "id": "urn:ngsi-ld:Product:003", "type": "Product",
    "name": { "type": "Text",   "value": "Coconuts" },
    "size": { "type": "Text",   "value": "M" },
    "price":{ "type": "Number", "value": 3.49 },
    "color":{ "type": "Text",   "value": "#8B5E3C" } },

  { "id": "urn:ngsi-ld:Product:004", "type": "Product",
    "name": { "type": "Text",   "value": "Melons" },
    "size": { "type": "Text",   "value": "L" },
    "price":{ "type": "Number", "value": 2.99 },
    "color":{ "type": "Text",   "value": "#90EE90" } },

  { "id": "urn:ngsi-ld:Product:005", "type": "Product",
    "name": { "type": "Text",   "value": "Kiwi Fruits" },
    "size": { "type": "Text",   "value": "S" },
    "price":{ "type": "Number", "value": 1.25 },
    "color":{ "type": "Text",   "value": "#4D7C0F" } },

  { "id": "urn:ngsi-ld:Product:006", "type": "Product",
    "name": { "type": "Text",   "value": "Strawberries" },
    "size": { "type": "Text",   "value": "S" },
    "price":{ "type": "Number", "value": 2.50 },
    "color":{ "type": "Text",   "value": "#FC5A8D" } },

  { "id": "urn:ngsi-ld:Product:007", "type": "Product",
    "name": { "type": "Text",   "value": "Raspberries" },
    "size": { "type": "Text",   "value": "S" },
    "price":{ "type": "Number", "value": 3.00 },
    "color":{ "type": "Text",   "value": "#E30B5C" } },

  { "id": "urn:ngsi-ld:Product:008", "type": "Product",
    "name": { "type": "Text",   "value": "Pineapples" },
    "size": { "type": "Text",   "value": "L" },
    "price":{ "type": "Number", "value": 3.75 },
    "color":{ "type": "Text",   "value": "#FFCB05" } },

  { "id": "urn:ngsi-ld:Product:009", "type": "Product",
    "name": { "type": "Text",   "value": "Oranges" },
    "size": { "type": "Text",   "value": "M" },
    "price":{ "type": "Number", "value": 1.75 },
    "color":{ "type": "Text",   "value": "#FF8C00" } }
]
```

### 9.6 Shelf — unit001 (en Store:001)

```json
{
  "id":   "urn:ngsi-ld:Shelf:unit001",
  "type": "Shelf",
  "name":        { "type": "Text",    "value": "Corner Unit" },
  "maxCapacity": { "type": "Integer", "value": 50 },
  "location": {
    "type": "geo:json",
    "value": { "type": "Point", "coordinates": [13.3986, 52.5547] }
  },
  "refStore": { "type": "Text", "value": "urn:ngsi-ld:Store:001" },
  "status":   { "type": "Text", "value": "active" }
}
```

### 9.7 InventoryItem — Apples en Store:001

```json
{
  "id":   "urn:ngsi-ld:InventoryItem:001",
  "type": "InventoryItem",
  "refStore":   { "type": "Text",    "value": "urn:ngsi-ld:Store:001" },
  "refShelf":   { "type": "Text",    "value": "urn:ngsi-ld:Shelf:unit001" },
  "refProduct": { "type": "Text",    "value": "urn:ngsi-ld:Product:001" },
  "stockCount": { "type": "Integer", "value": 10 },
  "shelfCount": { "type": "Integer", "value": 5 }
}
```

### 9.8 Employee — John Smith

```json
{
  "id":   "urn:ngsi-ld:Employee:emp001",
  "type": "Employee",
  "username":       { "type": "Text",     "value": "jsmith" },
  "email":          { "type": "Text",     "value": "j.smith@retail.de" },
  "password":       { "type": "Text",     "value": "$2b$12$hashed_value_here..." },
  "dateOfContract": { "type": "DateTime", "value": "2024-03-15T00:00:00Z" },
  "skills":         { "type": "Array",    "value": ["ventas", "logística", "atención al cliente"] },
  "storeId":        { "type": "Text",     "value": "urn:ngsi-ld:Store:001" }
}
```
