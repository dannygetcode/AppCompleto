# Bike Rental

API REST para el alquiler de bicicletas, desarrollada con Spring Boot 2.7 en el programa MisionTIC 2022. Gestiona clientes, bicicletas, categorías, mensajes y reservaciones, y genera tres reportes sobre las reservas. El mismo servidor entrega un frontend estático en HTML y jQuery que consume la API, y el inicio de sesión se hace con OAuth2 de GitHub.

![Java](https://img.shields.io/badge/Java-11-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.4-6DB33F?logo=springboot&logoColor=white)
![H2](https://img.shields.io/badge/BD-H2%20en%20memoria-1E5B9C)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven&logoColor=white)

## Contenido

1. [Funcionalidad](#funcionalidad)
2. [Tecnologías](#tecnologías)
3. [Arquitectura](#arquitectura)
4. [Modelo de dominio](#modelo-de-dominio)
5. [Comportamiento](#comportamiento)
6. [Despliegue](#despliegue)
7. [Estructura del proyecto](#estructura-del-proyecto)
8. [API](#api)
9. [Instalación y ejecución](#instalación-y-ejecución)
10. [Configuración](#configuración)
11. [Pruebas](#pruebas)
12. [Limitaciones conocidas](#limitaciones-conocidas)
13. [Trabajo pendiente](#trabajo-pendiente)

## Funcionalidad

La API tiene operaciones de consulta, creación, actualización y borrado para cinco recursos: `Category`, `Bike`, `Client`, `Message` y `Reservation`. Las actualizaciones son parciales, así que un `PUT` solo cambia los campos que llegan con valor.

Sobre las reservaciones hay tres reportes:

- cuántas reservas están completadas y cuántas canceladas;
- qué reservas empiezan dentro de un rango de fechas;
- qué clientes tienen más reservas, de mayor a menor.

La página de inicio pide iniciar sesión con GitHub. Después de autenticarse, `GET /user` devuelve solo el nombre del usuario y la página enlaza al panel `bike.html`.

Los datos viven en una base H2 en memoria. Hibernate crea el esquema en cada arranque, de modo que al reiniciar el servidor la base queda vacía.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Lenguaje | Java 11 |
| Framework | Spring Boot 2.7.4 (Web, Data JPA, Security, OAuth2 Client) |
| Persistencia | Hibernate sobre H2 en memoria |
| Serialización | Jackson, con `@JsonIgnoreProperties` para cortar referencias cíclicas |
| Frontend | HTML, jQuery 3.6 y Bootstrap 5 (WebJars y CDN) |
| Build | Maven, con Maven Wrapper |
| Pruebas | JUnit 5 y Spring Boot Test |

## Arquitectura

El backend está organizado en capas. Cada entidad tiene su controlador, su servicio y su repositorio, y cada capa solo llama a la que tiene debajo. Los repositorios del proyecto envuelven interfaces de Spring Data (`CrudRepository`), que son las que hablan con Hibernate y con H2.

| Capa | Paquete | Qué hace |
|---|---|---|
| Seguridad | `security` | Configura Spring Security y el login OAuth2. Deja `/api/**` abierto. |
| Presentación | `controller` | Mapea rutas HTTP y define los códigos de estado de respuesta. |
| Negocio | `service` | Decide cuándo guardar, aplica las actualizaciones parciales y arma los reportes. |
| Acceso a datos | `repository` y `repository.crud` | Envuelve los `CrudRepository` y declara las consultas de los reportes. |
| Dominio | `model` | Entidades JPA. |
| Reportes | `reportes` | Objetos de respuesta de los reportes (`StatusReservas`, `ContadorClientes`). |

### Diagrama de componentes

El diagrama muestra los dos subsistemas (cliente web y servidor), las cuatro capas del servidor con un componente por entidad y los dos sistemas que quedan fuera del código: la base H2 y GitHub.

![Diagrama de componentes](docs/diagramas/01-componentes.svg)

## Modelo de dominio

### Diagrama de clases del dominio

Son siete entidades JPA. `Category` agrupa bicicletas; cada `Bike` recibe mensajes y reservaciones; cada `Client` escribe mensajes y hace reservaciones; una `Reservation` puede tener un `Score`. `Admin` está definida, pero no se relaciona con nada ni tiene endpoints.

![Diagrama de clases del dominio](docs/diagramas/02-clases-dominio.svg)

Jackson serializaría estas relaciones en bucle (una bicicleta con sus reservas, cada reserva con su bicicleta, y así). Para evitarlo, cada asociación lleva `@JsonIgnoreProperties` con los campos que no debe volver a recorrer.

### Diagrama de clases por capas

El módulo de reservaciones es el más completo porque, además del CRUD, tiene los reportes. Los otros cuatro módulos siguen la misma estructura sin los métodos de reporte. A la derecha de cada operación del controlador aparece la ruta HTTP que atiende.

![Diagrama de clases por capas](docs/diagramas/03-clases-capas.svg)

## Comportamiento

### Crear una reservación

`ServiceReservation.save` solo guarda si el objeto no trae `idReservation` o si ese id no existe en la base. Si el id ya existe, devuelve el objeto recibido sin tocar la base, así que para modificar una reservación hay que usar `PUT /update`.

![Diagrama de secuencia para crear una reservación](docs/diagramas/04-secuencia-reservacion.svg)

### Iniciar sesión con GitHub

`index.html` llama a `/user` al cargar. Sin sesión, Spring Security responde 401 y la página deja visible el enlace de inicio de sesión. El resto es el flujo Authorization Code de OAuth2: GitHub devuelve un código, el servidor lo cambia por un token, pide el perfil y crea la sesión.

![Diagrama de secuencia del inicio de sesión con GitHub](docs/diagramas/05-secuencia-login-github.svg)

### Recorrido de un reporte

Este diagrama sigue una petición a `report-dates` desde la URL hasta el JSON de respuesta. Las filas del paso 5 son de ejemplo.

![Recorrido del reporte de reservas por fechas](docs/diagramas/06-recorrido-reporte.svg)

### Estados de una reservación

El campo `status` es un `String` que empieza en `"created"`. El código no valida las transiciones: cualquier `PUT /update` puede poner cualquier valor. Los reportes solo cuentan `"completed"` y `"cancelled"`.

![Diagrama de estados de una reservación](docs/diagramas/08-estados-reservacion.svg)

## Despliegue

Todo corre en un solo proceso: el JAR de Spring Boot levanta Tomcat en el puerto 81 y H2 vive dentro de la misma JVM. El navegador habla con el servidor por HTTP y con GitHub solo durante la redirección del login.

![Diagrama de despliegue](docs/diagramas/07-despliegue.svg)

## Estructura del proyecto

```text
AppCompleto/
├── pom.xml
├── mvnw, mvnw.cmd
├── docs/diagramas/                     # Diagramas UML en SVG
└── src/
    ├── main/
    │   ├── java/com/example/mintic/bike/
    │   │   ├── BikeApplication.java    # Punto de entrada
    │   │   ├── controller/             # Controladores REST y ControllerUser
    │   │   ├── model/                  # Entidades JPA
    │   │   ├── reportes/               # StatusReservas, ContadorClientes
    │   │   ├── repository/             # Repositorios del proyecto
    │   │   │   └── crud/               # Interfaces CrudRepository
    │   │   ├── security/               # SecurityAdapter
    │   │   └── service/                # Lógica de negocio
    │   └── resources/
    │       ├── application.properties
    │       └── static/                 # index.html, bike.html, funciones.js, style.css
    └── test/java/com/example/mintic/bike/
        └── BikeApplicationTests.java
```

## API

URL base: `http://localhost:81`

### CRUD

`Bike`, `Category`, `Client`, `Message` y `Reservation` exponen las mismas cinco rutas. Reemplaza `{Recurso}` por el nombre de la entidad.

| Método | Ruta | Descripción | Respuesta |
|---|---|---|---|
| `GET` | `/api/{Recurso}/all` | Lista todos los registros | `200` |
| `GET` | `/api/{Recurso}/{id}` | Busca un registro por id | `200`, con `null` si no existe |
| `POST` | `/api/{Recurso}/save` | Crea un registro | `201` |
| `PUT` | `/api/{Recurso}/update` | Cambia los campos enviados | `201` |
| `DELETE` | `/api/{Recurso}/{id}` | Borra un registro | `204` |

### Reportes

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/api/Reservation/report-status` | Número de reservas `completed` y `cancelled` |
| `GET` | `/api/Reservation/report-dates/{dateOne}/{dateTwo}` | Reservas con `startDate` entre dos fechas `yyyy-MM-dd` |
| `GET` | `/api/Reservation/report-clients` | Clientes ordenados por número de reservas |

### Autenticación

| Método | Ruta | Descripción |
|---|---|---|
| `GET` | `/oauth2/authorization/github` | Inicia el login con GitHub |
| `GET` | `/user` | Devuelve `{ "name": ... }`, o `401` si no hay sesión |

### Ejemplos

Crear una categoría y una bicicleta dentro de ella:

```bash
curl -X POST http://localhost:81/api/Category/save \
  -H "Content-Type: application/json" \
  -d '{"name":"Montaña","description":"Bicicletas todo terreno"}'

curl -X POST http://localhost:81/api/Bike/save \
  -H "Content-Type: application/json" \
  -d '{"name":"Trek X1","brand":"Trek","year":2022,"description":"MTB rodado 29","category":{"id":1}}'
```

Crear un cliente y una reservación:

```bash
curl -X POST http://localhost:81/api/Client/save \
  -H "Content-Type: application/json" \
  -d '{"name":"Ana","email":"ana@correo.com","password":"secreto","age":25}'

curl -X POST http://localhost:81/api/Reservation/save \
  -H "Content-Type: application/json" \
  -d '{"startDate":"2022-10-20","devolutionDate":"2022-10-25","bike":{"id":1},"client":{"idClient":1}}'
```

Respuesta de `report-status`:

```json
{ "completed": 3, "cancelled": 1 }
```

Respuesta de `report-clients`:

```json
[
  { "total": 4, "client": { "idClient": 1, "name": "Ana", "email": "ana@correo.com", "age": 25 } }
]
```

## Instalación y ejecución

Necesitas JDK 11 o superior. Maven no hace falta porque el proyecto trae Maven Wrapper.

```bash
git clone https://github.com/dannygetcode/AppCompleto.git
cd AppCompleto
./mvnw spring-boot:run        # Linux y macOS
mvnw.cmd spring-boot:run      # Windows
```

Con el servidor arriba:

- inicio de sesión: <http://localhost:81/>
- panel CRUD: <http://localhost:81/bike.html>
- API: `http://localhost:81/api/...`

En Linux y macOS, abrir un puerto por debajo de 1024 requiere permisos de administrador. Si no los tienes, cambia `server.port`.

Para generar y ejecutar el JAR:

```bash
./mvnw clean package
java -jar target/bike-0.0.1-SNAPSHOT.jar
```

## Configuración

Todo está en `src/main/resources/application.properties`.

| Propiedad | Valor | Para qué sirve |
|---|---|---|
| `spring.datasource.url` | `jdbc:h2:mem:testdb1` | Base H2 en memoria |
| `spring.jpa.hibernate.ddl-auto` | `create` | Recrea el esquema en cada arranque |
| `server.port` | `81` | Puerto HTTP |
| `spring.security.oauth2.client.registration.github.clientId` | | Client ID de la OAuth App |
| `spring.security.oauth2.client.registration.github.clientSecret` | | Client Secret de la OAuth App |

Para el login con GitHub, crea una OAuth App en GitHub (Settings, Developer settings, OAuth Apps) con esta URL de callback:

```text
http://localhost:81/login/oauth2/code/github
```

Las credenciales deben venir de variables de entorno y no quedar escritas en el repositorio:

```properties
spring.security.oauth2.client.registration.github.clientId=${GITHUB_CLIENT_ID}
spring.security.oauth2.client.registration.github.clientSecret=${GITHUB_CLIENT_SECRET}
```

## Pruebas

```bash
./mvnw test
```

Por ahora solo existe `BikeApplicationTests.contextLoads()`, que comprueba que el contexto de Spring arranca.

## Limitaciones conocidas

| # | Problema | Dónde |
|---|---|---|
| 1 | `funciones.js` llama a `http://localhost:8080`, pero el servidor escucha en el puerto 81. | `static/funciones.js` |
| 2 | El frontend usa `/api/Boat/...` y el backend expone `/api/Bike/...`, así que la sección de bicicletas del panel no funciona. | `static/funciones.js` |
| 3 | `Admin` y `Score` tienen entidad, repositorio y servicio, pero sus controladores están vacíos. | `ControllerAdmin`, `ControllerScore` |
| 4 | El `clientSecret` de OAuth está escrito en el repositorio. Hay que revocarlo en GitHub y moverlo a una variable de entorno. | `application.properties` |
| 5 | Las contraseñas de `Client` y `Admin` se guardan en texto plano y la API las devuelve en el JSON. | `model/Client`, `model/Admin` |
| 6 | `/api/**` no exige autenticación y CSRF está desactivado. | `SecurityAdapter` |
| 7 | `GET /{id}` responde `200` con `null` cuando el registro no existe. | Controladores |
| 8 | `index.html` carga `primeracapa.css`, un archivo que no está en el proyecto. | `static/index.html` |
| 9 | `WebSecurityConfigurerAdapter` está marcado como obsoleto desde Spring Security 5.7. | `SecurityAdapter` |

## Trabajo pendiente

- Usar rutas relativas en `funciones.js` (`/api/Bike/...`) para que el panel funcione con cualquier puerto.
- Completar los controladores de `Score` y `Admin`.
- Cifrar las contraseñas con `BCryptPasswordEncoder` y marcarlas como solo escritura en el JSON.
- Recibir y devolver DTOs validados con `@Valid` en lugar de las entidades.
- Responder `404` y `400` con `ResponseEntity` cuando corresponda.
- Cambiar `status` por un `enum` y validar las transiciones.
- Migrar la seguridad a `SecurityFilterChain` y proteger `/api/**`.
- Pasar a MySQL o PostgreSQL con perfiles de Spring.
- Escribir pruebas de servicios y pruebas de controladores con `MockMvc`.
- Documentar la API con `springdoc-openapi`.
