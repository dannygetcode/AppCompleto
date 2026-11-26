# Bike Rental — API REST de alquiler de bicicletas

Aplicación web de alquiler de bicicletas construida con **Spring Boot 2.7** en el marco de **MisionTIC 2022**. Expone una API REST para gestionar clientes, bicicletas, categorías, mensajes y reservaciones, genera reportes sobre las reservas e incluye un frontend estático (HTML + jQuery + Bootstrap) que consume la API. El inicio de sesión se hace con **OAuth2 a través de GitHub**.

![Java](https://img.shields.io/badge/Java-11-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.4-6DB33F?logo=springboot&logoColor=white)
![Spring Data JPA](https://img.shields.io/badge/Spring%20Data-JPA-6DB33F?logo=spring&logoColor=white)
![H2](https://img.shields.io/badge/DB-H2%20en%20memoria-1E5B9C)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)
![OAuth2](https://img.shields.io/badge/Auth-OAuth2%20GitHub-181717?logo=github)

---

## Tabla de contenido

1. [Características](#características)
2. [Stack tecnológico](#stack-tecnológico)
3. [Arquitectura](#arquitectura)
4. [Diagramas UML](#diagramas-uml)
   - [Casos de uso](#41-diagrama-de-casos-de-uso)
   - [Componentes](#42-diagrama-de-componentes)
   - [Clases del dominio](#43-diagrama-de-clases-del-dominio)
   - [Clases por capas](#44-diagrama-de-clases-por-capas)
   - [Entidad–relación](#45-modelo-entidadrelación)
   - [Secuencia: CRUD](#46-diagrama-de-secuencia-crear-una-reservación)
   - [Secuencia: login OAuth2](#47-diagrama-de-secuencia-inicio-de-sesión-con-github)
   - [Secuencia: reporte](#48-diagrama-de-secuencia-reporte-de-reservas-por-fechas)
   - [Estados de la reservación](#49-diagrama-de-estados-de-una-reservación)
   - [Despliegue](#410-diagrama-de-despliegue)
5. [Estructura del proyecto](#estructura-del-proyecto)
6. [Referencia de la API](#referencia-de-la-api)
7. [Instalación y ejecución](#instalación-y-ejecución)
8. [Configuración](#configuración)
9. [Pruebas](#pruebas)
10. [Limitaciones conocidas](#limitaciones-conocidas)
11. [Mejoras propuestas](#mejoras-propuestas)

---

## Características

- CRUD completo de **Clientes**, **Bicicletas**, **Categorías**, **Mensajes** y **Reservaciones**.
- **Reportes** de reservas:
  - cantidad de reservas completadas frente a canceladas;
  - reservas iniciadas dentro de un rango de fechas;
  - clientes ordenados por número de reservas.
- **Autenticación OAuth2 con GitHub** para la página de inicio (`/user` devuelve solo el nombre del usuario autenticado).
- Actualizaciones **parciales**: en los `PUT` solo se modifican los campos que llegan con valor.
- Base de datos **H2 en memoria** con el esquema generado automáticamente por Hibernate.
- Frontend estático servido por el mismo Spring Boot.

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Lenguaje | Java 11 |
| Framework | Spring Boot 2.7.4 (Web, Data JPA, Security, OAuth2 Client) |
| Persistencia | Hibernate / JPA sobre H2 (en memoria) |
| Serialización | Jackson (`@JsonIgnoreProperties` para cortar referencias cíclicas) |
| Frontend | HTML5, jQuery 3.6, Bootstrap 5 (WebJars y CDN) |
| Build | Maven (con Maven Wrapper `mvnw`) |
| Pruebas | JUnit 5 + Spring Boot Test |

## Arquitectura

El backend sigue una **arquitectura en capas** clásica de Spring. Cada entidad del dominio tiene su propio controlador, servicio y repositorio, y cada capa solo conoce a la que tiene debajo:

| Capa | Paquete | Responsabilidad |
|---|---|---|
| Presentación | `controller` | Recibe las peticiones HTTP, mapea rutas y códigos de estado. |
| Negocio | `service` | Reglas de guardado y actualización, armado de reportes. |
| Acceso a datos | `repository` | Fachada sobre los repositorios de Spring Data. |
| Spring Data | `repository.crud` | Interfaces `CrudRepository` y consultas derivadas o JPQL. |
| Dominio | `model` | Entidades JPA. |
| DTOs de reporte | `reportes` | Objetos de respuesta de los reportes (`StatusReservas`, `ContadorClientes`). |
| Seguridad | `security` | Configuración de Spring Security y OAuth2. |

---

## Diagramas UML

> Los diagramas están escritos en [Mermaid](https://mermaid.js.org/), así que GitHub los muestra directamente sin imágenes externas.

### 4.1 Diagrama de casos de uso

```mermaid
flowchart LR
    U(["👤 Usuario / Cliente"])
    A(["👤 Administrador"])
    GH(["🌐 GitHub OAuth"])

    subgraph SYS["Sistema Bike Rental"]
        direction TB
        UC1(["Iniciar sesión con GitHub"])
        UC2(["Gestionar clientes"])
        UC3(["Gestionar bicicletas"])
        UC4(["Gestionar categorías"])
        UC5(["Enviar / gestionar mensajes"])
        UC6(["Crear y gestionar reservaciones"])
        UC7(["Consultar reporte de estados"])
        UC8(["Consultar reservas por fechas"])
        UC9(["Consultar ranking de clientes"])
    end

    U --- UC1
    U --- UC5
    U --- UC6
    A --- UC2
    A --- UC3
    A --- UC4
    A --- UC7
    A --- UC8
    A --- UC9
    UC1 -. "«include»" .-> GH
```

### 4.2 Diagrama de componentes

```mermaid
flowchart TB
    subgraph Cliente["Navegador"]
        IDX["index.html<br/>(login OAuth2)"]
        BK["bike.html + funciones.js<br/>(CRUD con jQuery AJAX)"]
    end

    subgraph App["Spring Boot · BikeApplication"]
        SEC["«component»<br/>SecurityAdapter<br/>Spring Security + OAuth2"]
        subgraph C["«layer» controller"]
            CB[ControllerBike]
            CC[ControllerClient]
            CCa[ControllerCategory]
            CM[ControllerMessage]
            CR[ControllerReservation]
            CU[ControllerUser]
        end
        subgraph S["«layer» service"]
            SB[ServiceBike]
            SC[ServiceClient]
            SCa[ServiceCategory]
            SM[ServiceMessage]
            SR[ServiceReservation]
        end
        subgraph R["«layer» repository"]
            RB[RepositoryBike]
            RC[RepositoryClient]
            RCa[RepositoryCategory]
            RM[RepositoryMessage]
            RR[RepositoryReservation]
        end
        JPA["«framework»<br/>Spring Data JPA / Hibernate"]
    end

    DB[("H2 en memoria<br/>jdbc:h2:mem:testdb1")]
    GH["GitHub<br/>OAuth2 Provider"]

    IDX -- "GET /user" --> SEC
    BK -- "REST JSON /api/**" --> SEC
    SEC --> C
    SEC <-. "OAuth2 Authorization Code" .-> GH
    CB --> SB --> RB
    CC --> SC --> RC
    CCa --> SCa --> RCa
    CM --> SM --> RM
    CR --> SR --> RR
    R --> JPA --> DB
```

### 4.3 Diagrama de clases del dominio

Entidades JPA del paquete `model` y sus asociaciones, con la multiplicidad que define el mapeo.

```mermaid
classDiagram
    direction LR

    class Category {
        <<Entity>>
        -Integer id
        -String name
        -String description
        -List~Bike~ bikes
    }

    class Bike {
        <<Entity>>
        -Integer id
        -String name
        -String brand
        -Integer year
        -String description
        -Category category
        -List~Message~ messages
        -List~Reservation~ reservations
    }

    class Client {
        <<Entity>>
        -Integer idClient
        -String email
        -String password
        -String name
        -Integer age
        -List~Message~ messages
        -List~Reservation~ reservations
    }

    class Message {
        <<Entity>>
        -Integer idMessage
        -String messageText
        -Bike bike
        -Client client
    }

    class Reservation {
        <<Entity>>
        -Integer idReservation
        -Date startDate
        -Date devolutionDate
        -String status
        -Bike bike
        -Client client
        -Score score
    }

    class Score {
        <<Entity>>
        -Integer idScore
        -String messageText
        -Integer stars
        -Reservation reservation
    }

    class Admin {
        <<Entity>>
        -Integer idAdmin
        -String email
        -String password
        -String name
    }

    Category "1" --> "0..*" Bike : clasifica
    Bike "1" --> "0..*" Message : recibe
    Bike "1" --> "0..*" Reservation : se reserva en
    Client "1" --> "0..*" Message : escribe
    Client "1" --> "0..*" Reservation : realiza
    Reservation "1" -- "0..1" Score : calificada con
```

### 4.4 Diagrama de clases por capas

Ejemplo con el módulo **Reservation**, que es el más completo (CRUD y reportes). Los demás módulos (`Bike`, `Client`, `Category`, `Message`) siguen la misma estructura, sin los métodos de reporte.

```mermaid
classDiagram
    direction TB

    class ControllerReservation {
        <<RestController>>
        +getAll() List~Reservation~
        +getReservation(int id) Optional~Reservation~
        +save(Reservation r) Reservation
        +update(Reservation r) Reservation
        +delete(int id) void
        +getStatusReservas() StatusReservas
        +getReservasTiempo(String d1, String d2) List~Reservation~
        +getClientes() List~ContadorClientes~
    }

    class ServiceReservation {
        <<Service>>
        +getAll() List~Reservation~
        +getReservation(int id) Optional~Reservation~
        +save(Reservation r) Reservation
        +update(Reservation r) Reservation
        +deleteReservation(int id) boolean
        +ReservacionStatus() StatusReservas
        +ReservacionTiempo(String d1, String d2) List~Reservation~
        +reporteClientes() List~ContadorClientes~
    }

    class RepositoryReservation {
        <<Repository>>
        +getAll() List~Reservation~
        +getReservation(int id) Optional~Reservation~
        +save(Reservation r) Reservation
        +delete(Reservation r) void
        +ReservacionStatus(String status) List~Reservation~
        +ReservacionTiempo(Date d1, Date d2) List~Reservation~
        +reporteClientes() List~Object~
    }

    class CrudRepositoryReservation {
        <<interface>>
        +findAllByStatus(String status) List~Reservation~
        +findAllByStartDateAfterAndStartDateBefore(Date a, Date b) List~Reservation~
        +reporteClientes() List~Object~
    }

    class CrudRepository~T~ {
        <<interface>>
        +findAll() Iterable~T~
        +findById(Integer id) Optional~T~
        +save(T entity) T
        +delete(T entity) void
    }

    class StatusReservas {
        <<DTO>>
        -int completed
        -int cancelled
    }

    class ContadorClientes {
        <<DTO>>
        -Long total
        -Client client
    }

    ControllerReservation --> ServiceReservation : @Autowired
    ServiceReservation --> RepositoryReservation : @Autowired
    RepositoryReservation --> CrudRepositoryReservation : @Autowired
    CrudRepositoryReservation --|> CrudRepository : extends
    ServiceReservation ..> StatusReservas : «create»
    ServiceReservation ..> ContadorClientes : «create»
```

### 4.5 Modelo entidad–relación

Esquema que Hibernate genera en H2 (`ddl-auto=create`) a partir de las entidades.

```mermaid
erDiagram
    CATEGORY ||--o{ BIKE : "categoryId"
    BIKE ||--o{ MESSAGE : "bikeId"
    CLIENT ||--o{ MESSAGE : "clientId"
    BIKE ||--o{ RESERVATION : "bikeId"
    CLIENT ||--o{ RESERVATION : "clientId"
    RESERVATION ||--o| SCORE : "reservation_id_reservation"

    CATEGORY {
        int id PK
        varchar name
        varchar description
    }
    BIKE {
        int id PK
        varchar name
        varchar brand
        int year
        varchar description
        int categoryId FK
    }
    CLIENT {
        int idClient PK
        varchar email
        varchar password
        varchar name
        int age
    }
    MESSAGE {
        int idMessage PK
        varchar messageText
        int bikeId FK
        int clientId FK
    }
    RESERVATION {
        int idReservation PK
        timestamp startDate
        timestamp devolutionDate
        varchar status
        int bikeId FK
        int clientId FK
    }
    SCORE {
        int idScore PK
        varchar messageText
        int stars
        int reservation_id_reservation FK
    }
    ADMIN {
        int idAdmin PK
        varchar email
        varchar password
        varchar name
    }
```

### 4.6 Diagrama de secuencia: crear una reservación

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant FE as bike.html / funciones.js
    participant SEC as Spring Security
    participant C as ControllerReservation
    participant S as ServiceReservation
    participant R as RepositoryReservation
    participant CR as CrudRepositoryReservation
    participant DB as H2

    U->>FE: Completa el formulario y pulsa "Crear"
    FE->>SEC: POST /api/Reservation/save (JSON)
    SEC->>C: /api/** permitAll
    C->>S: save(reservation)
    alt idReservation == null
        S->>R: save(reservation)
    else idReservation existe
        S->>R: getReservation(id)
        R->>CR: findById(id)
        CR->>DB: SELECT
        DB-->>CR: fila o vacío
        alt no existe en BD
            S->>R: save(reservation)
        else ya existe
            S-->>C: devuelve la reservación sin cambios
        end
    end
    R->>CR: save(reservation)
    CR->>DB: INSERT
    DB-->>CR: OK
    CR-->>S: Reservation persistida
    S-->>C: Reservation
    C-->>FE: 201 Created + JSON
    FE->>FE: Vuelve a consultar GET /api/Reservation/all
    FE-->>U: Tabla actualizada
```

### 4.7 Diagrama de secuencia: inicio de sesión con GitHub

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario
    participant B as Navegador (index.html)
    participant APP as Spring Security (OAuth2 Client)
    participant GH as GitHub
    participant CU as ControllerUser

    U->>B: Abre "/"
    B->>CU: GET /user
    CU-->>B: 401 Unauthorized (HttpStatusEntryPoint)
    B-->>U: Muestra el enlace "Iniciar sesión con GitHub"
    U->>B: Clic en el enlace
    B->>APP: GET /oauth2/authorization/github
    APP-->>B: 302 → github.com/login/oauth/authorize
    B->>GH: Autoriza la aplicación
    GH-->>B: 302 → /login/oauth2/code/github?code=...
    B->>APP: Callback con el código
    APP->>GH: Intercambia el código por un access token
    GH-->>APP: access_token
    APP->>GH: GET /user (perfil)
    GH-->>APP: Atributos del usuario
    APP-->>B: Sesión creada · 302 → "/"
    B->>CU: GET /user
    CU-->>B: { "name": "..." }
    B-->>U: "Autenticado como ..." + enlace a bike.html
```

### 4.8 Diagrama de secuencia: reporte de reservas por fechas

```mermaid
sequenceDiagram
    autonumber
    participant Cli as Cliente HTTP
    participant C as ControllerReservation
    participant S as ServiceReservation
    participant R as RepositoryReservation
    participant CR as CrudRepositoryReservation

    Cli->>C: GET /api/Reservation/report-dates/{dateOne}/{dateTwo}
    C->>S: ReservacionTiempo(dateOne, dateTwo)
    S->>S: Parsea las fechas con formato yyyy-MM-dd
    alt dateOne es anterior a dateTwo
        S->>R: ReservacionTiempo(fechaUno, fechaDos)
        R->>CR: findAllByStartDateAfterAndStartDateBefore()
        CR-->>R: lista de Reservation
        R-->>S: lista de Reservation
        S-->>C: lista de Reservation
    else rango inválido
        S-->>C: lista vacía
    end
    C-->>Cli: 200 OK + JSON
```

### 4.9 Diagrama de estados de una reservación

El campo `status` es un `String` que vale `"created"` por defecto. Los reportes cuentan los valores `"completed"` y `"cancelled"`, que se asignan con `PUT /api/Reservation/update`.

```mermaid
stateDiagram-v2
    [*] --> created : POST /save
    created --> completed : PUT /update status completed
    created --> cancelled : PUT /update status cancelled
    completed --> [*]
    cancelled --> [*]
    created --> [*] : DELETE /{id}
```

### 4.10 Diagrama de despliegue

```mermaid
flowchart LR
    subgraph PC["«device» Equipo del usuario"]
        BR["«execution environment»<br/>Navegador web"]
    end

    subgraph SRV["«device» Servidor (local)"]
        subgraph JVM["«execution environment» JVM · Java 11"]
            JAR["«artifact»<br/>bike-0.0.1-SNAPSHOT.jar<br/>Tomcat embebido · puerto 81"]
            H2[("«database»<br/>H2 en memoria")]
        end
    end

    GH["«external system»<br/>GitHub OAuth2"]

    BR -- "HTTP :81" --> JAR
    JAR -- "JDBC" --> H2
    JAR -- "HTTPS" --> GH
    BR -- "HTTPS (redirección de login)" --> GH
```

---

## Estructura del proyecto

```text
AppCompleto/
├── pom.xml                         # Dependencias y build de Maven
├── mvnw / mvnw.cmd                 # Maven Wrapper
└── src/
    ├── main/
    │   ├── java/com/example/mintic/bike/
    │   │   ├── BikeApplication.java          # Punto de entrada (@SpringBootApplication)
    │   │   ├── controller/                   # Controladores REST
    │   │   │   ├── ControllerBike.java
    │   │   │   ├── ControllerCategory.java
    │   │   │   ├── ControllerClient.java
    │   │   │   ├── ControllerMessage.java
    │   │   │   ├── ControllerReservation.java
    │   │   │   ├── ControllerUser.java       # GET /user (OAuth2)
    │   │   │   ├── ControllerAdmin.java      # Sin endpoints todavía
    │   │   │   └── ControllerScore.java      # Sin endpoints todavía
    │   │   ├── model/                        # Entidades JPA
    │   │   │   ├── Admin.java  Bike.java  Category.java  Client.java
    │   │   │   └── Message.java  Reservation.java  Score.java
    │   │   ├── reportes/                     # DTOs de reportes
    │   │   │   ├── ContadorClientes.java
    │   │   │   └── StatusReservas.java
    │   │   ├── repository/                   # Fachadas de acceso a datos
    │   │   │   └── crud/                     # Interfaces CrudRepository
    │   │   ├── security/
    │   │   │   └── SecurityAdapter.java      # Spring Security + OAuth2 Login
    │   │   └── service/                      # Lógica de negocio
    │   └── resources/
    │       ├── application.properties        # Configuración (H2, puerto, OAuth2)
    │       └── static/                       # Frontend
    │           ├── index.html                # Login con GitHub
    │           ├── bike.html                 # Panel CRUD
    │           ├── funciones.js              # Llamadas AJAX a la API
    │           ├── style.css
    │           └── imagespng.png
    └── test/java/com/example/mintic/bike/
        └── BikeApplicationTests.java         # Prueba de carga de contexto
```

---

## Referencia de la API

URL base: `http://localhost:81`

Todos los recursos (`Bike`, `Client`, `Category`, `Message`, `Reservation`) exponen el mismo conjunto de operaciones CRUD:

| Método | Ruta | Descripción | Respuesta |
|---|---|---|---|
| `GET` | `/api/{Recurso}/all` | Lista todos los registros | `200 OK` |
| `GET` | `/api/{Recurso}/{id}` | Busca un registro por id | `200 OK` (o `null`) |
| `POST` | `/api/{Recurso}/save` | Crea un registro | `201 Created` |
| `PUT` | `/api/{Recurso}/update` | Actualiza los campos enviados (parcial) | `201 Created` |
| `DELETE` | `/api/{Recurso}/{id}` | Elimina un registro | `204 No Content` |

### Reportes (`/api/Reservation`)

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/Reservation/report-status` | Cuenta las reservas `completed` y `cancelled`. |
| `GET` | `/api/Reservation/report-dates/{dateOne}/{dateTwo}` | Reservas con `startDate` entre dos fechas (`yyyy-MM-dd`). |
| `GET` | `/api/Reservation/report-clients` | Clientes ordenados de mayor a menor número de reservas. |

### Autenticación

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/oauth2/authorization/github` | Inicia el login con GitHub. |
| `GET` | `/user` | Devuelve `{ "name": ... }` del usuario autenticado (`401` si no hay sesión). |

### Ejemplos de uso

**Crear una categoría**

```bash
curl -X POST http://localhost:81/api/Category/save \
  -H "Content-Type: application/json" \
  -d '{"name":"Montaña","description":"Bicicletas todo terreno"}'
```

**Crear una bicicleta asociada a una categoría**

```bash
curl -X POST http://localhost:81/api/Bike/save \
  -H "Content-Type: application/json" \
  -d '{"name":"Trek X1","brand":"Trek","year":2022,"description":"MTB 29\"","category":{"id":1}}'
```

**Crear un cliente**

```bash
curl -X POST http://localhost:81/api/Client/save \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana","email":"ana@correo.com","password":"secreto","age":25}'
```

**Crear una reservación**

```bash
curl -X POST http://localhost:81/api/Reservation/save \
  -H "Content-Type: application/json" \
  -d '{"startDate":"2022-10-20","devolutionDate":"2022-10-25","bike":{"id":1},"client":{"idClient":1}}'
```

**Respuesta de `report-status`**

```json
{ "completed": 3, "cancelled": 1 }
```

**Respuesta de `report-clients`**

```json
[
  { "total": 4, "client": { "idClient": 1, "name": "Ana", "email": "ana@correo.com", "age": 25 } }
]
```

---

## Instalación y ejecución

### Requisitos

- JDK 11 o superior
- No hace falta instalar Maven: el proyecto incluye Maven Wrapper.

### Pasos

```bash
# 1. Clonar el repositorio
git clone https://github.com/dannygetcode/AppCompleto.git
cd AppCompleto

# 2. Compilar y ejecutar
./mvnw spring-boot:run          # Linux / macOS
mvnw.cmd spring-boot:run        # Windows
```

La aplicación queda disponible en:

- Inicio (login): <http://localhost:81/>
- Panel CRUD: <http://localhost:81/bike.html>
- API: <http://localhost:81/api/...>

> En Linux y macOS, los puertos menores a 1024 piden privilegios de administrador. Si ese es el caso, cambia `server.port` (ver [Configuración](#configuración)).

### Generar el JAR

```bash
./mvnw clean package
java -jar target/bike-0.0.1-SNAPSHOT.jar
```

---

## Configuración

Archivo: `src/main/resources/application.properties`

| Propiedad | Valor actual | Descripción |
|---|---|---|
| `spring.datasource.url` | `jdbc:h2:mem:testdb1` | Base de datos H2 en memoria; los datos se pierden al reiniciar. |
| `spring.jpa.hibernate.ddl-auto` | `create` | Vuelve a crear el esquema en cada arranque. |
| `server.port` | `81` | Puerto HTTP del servidor. |
| `spring.security.oauth2.client.registration.github.clientId` | — | Client ID de la OAuth App de GitHub. |
| `spring.security.oauth2.client.registration.github.clientSecret` | — | Client Secret de la OAuth App de GitHub. |

**Configurar OAuth con GitHub**

1. Crea una OAuth App en *GitHub → Settings → Developer settings → OAuth Apps*.
2. Usa como *Authorization callback URL*: `http://localhost:81/login/oauth2/code/github`.
3. Pasa las credenciales por variables de entorno en lugar de escribirlas en el archivo:

```properties
spring.security.oauth2.client.registration.github.clientId=${GITHUB_CLIENT_ID}
spring.security.oauth2.client.registration.github.clientSecret=${GITHUB_CLIENT_SECRET}
```

---

## Pruebas

```bash
./mvnw test
```

Hoy solo existe `BikeApplicationTests.contextLoads()`, que comprueba que el contexto de Spring arranca.

---

## Limitaciones conocidas

Estado del código en la versión actual:

| # | Observación | Ubicación |
|---|---|---|
| 1 | `funciones.js` llama a `http://localhost:8080`, pero el servidor escucha en el puerto **81**. | `static/funciones.js`, `application.properties` |
| 2 | El frontend usa la ruta `/api/Boat/...`, mientras que el backend expone `/api/Bike/...`. | `static/funciones.js` |
| 3 | `Admin` y `Score` tienen entidad, repositorio y servicio, pero sus controladores no exponen endpoints. | `ControllerAdmin`, `ControllerScore` |
| 4 | El `clientSecret` de OAuth está escrito en el repositorio. Conviene revocarlo y moverlo a variables de entorno. | `application.properties` |
| 5 | Las contraseñas de `Client` y `Admin` se guardan en texto plano y la API las devuelve en el JSON. | `model/Client`, `model/Admin` |
| 6 | `/api/**` está abierto (`permitAll`) y CSRF está deshabilitado. | `SecurityAdapter` |
| 7 | `GET /{id}` devuelve `200` con `null` cuando el registro no existe, en lugar de `404`. | Controladores |
| 8 | `index.html` referencia `primeracapa.css`, que no está en el proyecto. | `static/index.html` |
| 9 | `WebSecurityConfigurerAdapter` está obsoleto desde Spring Security 5.7. | `SecurityAdapter` |

## Mejoras propuestas

- Unificar puerto y rutas entre el frontend y el backend (usar rutas relativas como `/api/Bike/...`).
- Exponer los endpoints de `Score` y `Admin`.
- Cifrar contraseñas con `BCryptPasswordEncoder` y excluirlas de las respuestas (`@JsonProperty(access = WRITE_ONLY)`).
- Usar DTOs y validación (`@Valid`, `@NotNull`) en lugar de exponer directamente las entidades.
- Devolver `ResponseEntity` con códigos de estado correctos (`404`, `400`).
- Modelar `status` como `enum` (`CREATED`, `COMPLETED`, `CANCELLED`).
- Migrar a `SecurityFilterChain` y proteger `/api/**`.
- Pasar a una base de datos persistente (MySQL o PostgreSQL) mediante perfiles de Spring.
- Agregar pruebas unitarias de servicios y pruebas de integración de los controladores con `MockMvc`.
- Documentar la API con OpenAPI / Swagger (`springdoc-openapi`).

---

Proyecto académico desarrollado en el programa **MisionTIC 2022**.
