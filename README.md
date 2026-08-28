Rafael Santiago Moreno Velasquez

Sebastian Castillejo Angulo

## Laboratorio #4 – REST API Blueprints (Java 21 / Spring Boot 3.3.x)
# Escuela Colombiana de Ingeniería – Arquitecturas de Software  

---

## 📋 Requisitos
- Java 21
- Maven 3.9+
- Docker (para la base de datos PostgreSQL)

## ▶️ Ejecución del proyecto
```bash
docker compose up -d          # base de datos (ver seccion PostgreSQL)
mvn clean package
mvn spring-boot:run
```
Probar con `curl` (el path base es `/api/v1/blueprints`):
```bash
curl -s http://localhost:8080/api/v1/blueprints | jq
curl -s http://localhost:8080/api/v1/blueprints/john | jq
curl -s http://localhost:8080/api/v1/blueprints/john/house | jq
curl -i -X POST http://localhost:8080/api/v1/blueprints -H 'Content-Type: application/json' -d '{ "author":"john","name":"kitchen","points":[{"x":1,"y":1},{"x":2,"y":2}] }'
curl -i -X PUT  http://localhost:8080/api/v1/blueprints/john/kitchen/points -H 'Content-Type: application/json' -d '{ "x":3,"y":3 }'
```

### Pruebas
```bash
mvn clean test      # 19 pruebas; NO requieren la base de datos levantada
```

---

Abrir en navegador:  
- Swagger UI: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)  
- OpenAPI JSON: [http://localhost:8080/v3/api-docs](http://localhost:8080/v3/api-docs)  

---

## 🔁 Cómo reproducir la evidencia

Secuencia completa para verificar de cero las actividades 2 y 3. Se usan dos terminales:
**T1** para la aplicación y **T2** para los comandos de Docker y Maven.

**1. Base de datos desde cero**

```bash
# T2
docker compose down -v      # -v borra el volumen: obliga a reejecutar schema.sql
docker compose up -d
docker exec blueprints-db psql -U blueprints -d blueprintsdb -c "\dt"
```

Deben aparecer las tablas `blueprint` y `blueprint_point`, creadas sin haber corrido ningún
script a mano.

**2. Arrancar la aplicación con PostgreSQL**

```bash
# T1
mvn spring-boot:run
```

En el log debe leerse `The following 1 profile is active: "postgres"`.

**3. Crear un blueprint desde Swagger UI**

En <http://localhost:8080/swagger-ui.html>, endpoint `POST /api/v1/blueprints`:

```json
{ "author": "sebas", "name": "kaiser", "points": [{"x":1,"y":2},{"x":3,"y":4}] }
```

Responde `201 Created` con la cabecera `Location`.

**4. Comprobar que llegó a la base**

```bash
# T2
docker exec blueprints-db psql -U blueprints -d blueprintsdb -c "SELECT * FROM blueprint;"
```

**5. Guardar la respuesta de referencia**

`GET /api/v1/blueprints/john/house` desde Swagger. Esta respuesta se compara más adelante con
la del perfil en memoria.

**6. Reiniciar solo la aplicación**

`Ctrl+C` en T1 y volver a arrancar con `mvn spring-boot:run`. **El contenedor no se toca.**

```bash
# T1
mvn spring-boot:run
```

`GET /api/v1/blueprints/sebas/kaiser` sigue devolviendo `200`: el dato sobrevivió al reinicio.

**7. Cambiar a la implementación en memoria**

```bash
# T1  ·  Linux / macOS / Git Bash
mvn spring-boot:run -Dspring-boot.run.profiles=default
```

```powershell
# T1  ·  PowerShell (las comillas son obligatorias)
mvn spring-boot:run "-Dspring-boot.run.profiles=default"
```

> En PowerShell, sin las comillas el argumento se divide y Maven falla con
> *Unknown lifecycle phase ".run.profiles=default"*.

En el log debe leerse `The following 1 profile is active: "default"`.

**8. Comparar**

| Petición | Resultado esperado |
|----------|--------------------|
| `GET /api/v1/blueprints/john/house` | El mismo JSON del paso 5 |
| `GET /api/v1/blueprints/sebas/kaiser` | `404 Not Found` |

El `404` es el comportamiento correcto: ese blueprint se creó en PostgreSQL y la implementación
en memoria no lo conoce. Confirma a la vez que el dato quedó realmente en la base y que el
cambio de perfil sustituyó el almacenamiento.

**9. Pruebas automatizadas**

```bash
# T2
mvn test
```

No requieren la base de datos levantada: las pruebas declaran `@ActiveProfiles("default")`.

---

> **`psql` consulta la base de datos; Swagger y `curl` consultan la aplicación.** Solo lo que
> responde la aplicación depende del perfil activo. Por eso un blueprint creado con el perfil
> `postgres` sigue apareciendo en `psql` aunque la aplicación esté corriendo en memoria: son dos
> almacenamientos distintos, y `psql` nunca pasa por la aplicación.

---

## 🐘 Persistencia en PostgreSQL

### 1. Levantar la base de datos
```bash
docker compose up -d
docker compose logs -f db      # esperar "database system is ready to accept connections"
```
El archivo `src/main/resources/db/schema.sql` se ejecuta automáticamente en el
**primer** arranque del contenedor. Para volver a aplicarlo desde cero:
```bash
docker compose down -v && docker compose up -d
```

### 2. Ejecutar la aplicación
```bash
mvn clean package
java -jar target/SpringBoot_REST_API_Blueprints-1.0.0.jar          # perfil postgres (por defecto)
java -jar target/SpringBoot_REST_API_Blueprints-1.0.0.jar --spring.profiles.active=default   # InMemory
```

### 3. Selección de la implementación (perfiles de Spring)
Ambos repositorios implementan la misma interfaz `BlueprintPersistence`, y el
perfil activo decide cuál se instancia. `BlueprintsServices` y el controlador
no cambian en absoluto:

| Perfil | Bean activo | Almacenamiento |
|--------|-------------|----------------|
| `postgres` (por defecto) | `PostgresBlueprintPersistence` | PostgreSQL |
| `default` | `InMemoryBlueprintPersistence` | `ConcurrentHashMap` (RAM) |

Las pruebas usan `@ActiveProfiles("default")`, así que `mvn test` **no** requiere
la base de datos levantada.

### 4. Esquema
| Tabla | Descripción |
|-------|-------------|
| `blueprint` | PK compuesta `(author, name)` |
| `blueprint_point` | Puntos con FK `ON DELETE CASCADE` y columna `ordinal` |

La columna `ordinal` preserva el **orden** de los puntos: SQL no garantiza el
orden de las filas, y los filtros de redundancia y *undersampling* dependen de
que la secuencia se mantenga. Se llama `blueprint_point` y no `point` porque
`point` es un tipo geométrico nativo de PostgreSQL.

### 5. Evidencia en la base de datos
```bash
docker exec blueprints-db psql -U blueprints -d blueprintsdb \
  -c "SELECT author, bp_name, ordinal, x, y FROM blueprint_point ORDER BY author, bp_name, ordinal;"
```
Para comprobar que la persistencia es real: crear un blueprint con `POST`,
**reiniciar la aplicación** y volver a consultarlo con `GET`. Con la versión en
memoria el dato desaparecía; con PostgreSQL sobrevive.

### 6. Variables de entorno
La conexión admite sobreescritura sin recompilar (útil al desplegar en Docker,
donde el host es `db` y no `localhost`):

| Variable | Valor por defecto |
|----------|-------------------|
| `DB_HOST` | `localhost` |
| `DB_PORT` | `5432` |
| `DB_NAME` | `blueprintsdb` |
| `DB_USER` | `blueprints` |
| `DB_PASSWORD` | `blueprints123` |

> Las credenciales del `docker-compose.yml` son de laboratorio. En un entorno
> real irían en variables de entorno o en un gestor de secretos, nunca en el
> repositorio.


---

## 🎯 Diseño de la API (buenas prácticas REST)

### Versionamiento
Todos los endpoints cuelgan de `/api/v1/blueprints`. El prefijo `v1` permite
publicar en el futuro una `v2` con un contrato distinto sin romper a los
clientes que ya consumen la versión actual.

### Respuesta uniforme `ApiResponse<T>`
Toda respuesta —de éxito o de error— usa la misma envoltura
(`edu.eci.arsw.blueprints.dto.ApiResponse`):
```json
{ "code": 200, "message": "execute ok", "data": { "author": "john", "name": "house", "points": [] } }
```
El campo `data` vale `null` en los errores, y en los fallos de validación
contiene el mapa `campo -> motivo`.

### Códigos HTTP

| Situación | Código | Endpoint |
|-----------|--------|----------|
| Consulta exitosa | `200 OK` | todos los `GET` |
| Blueprint creado | `201 Created` + cabecera `Location` | `POST` |
| Punto agregado | `202 Accepted` | `PUT .../points` |
| Autor o nombre en blanco | `400 Bad Request` | `POST` |
| Cuerpo JSON mal formado | `400 Bad Request` | `POST`, `PUT` |
| Blueprint o autor inexistente | `404 Not Found` | `GET`, `PUT` |
| Ruta que no existe | `404 Not Found` | cualquiera |
| Verbo no soportado | `405 Method Not Allowed` | cualquiera |
| Blueprint ya existente | `409 Conflict` | `POST` |
| Error no previsto | `500 Internal Server Error` | cualquiera |

> `409 Conflict` es el código correcto para "el recurso ya existe". El código
> base usaba `403 Forbidden`, que significa "no tienes permiso" y describe una
> situación distinta.

### Manejo centralizado de errores
`GlobalExceptionHandler` (`@RestControllerAdvice`) traduce cada excepción al
código HTTP correspondiente. Gracias a eso el controlador no repite `try/catch`
y todos los errores salen con el mismo formato.

---

## 📘 OpenAPI / Swagger

- Swagger UI: <http://localhost:8080/swagger-ui.html>
- OpenAPI JSON: <http://localhost:8080/v3/api-docs>

Cada endpoint está anotado con `@Operation` (resumen y descripción) y con
`@ApiResponse` por cada código que puede devolver; los parámetros de ruta llevan
`@Parameter` con ejemplos.

> **Cuidado con el nombre**: el DTO propio se llama `ApiResponse` y la anotación
> de OpenAPI también (`io.swagger.v3.oas.annotations.responses.ApiResponse`).
> Como Java no admite alias en los `import`, en el controlador se importa el DTO
> y la anotación se escribe con su nombre completo.

---

## 🔍 Filtros de puntos

Los tres filtros implementan `BlueprintsFilter` y se seleccionan por perfil.
`BlueprintsServices` los aplica en `getBlueprint(...)`.

| Perfil | Filtro | Efecto |
|--------|--------|--------|
| *(ninguno)* | `IdentityFilter` | devuelve el plano sin cambios |
| `redundancy` | `RedundancyFilter` | elimina puntos duplicados **consecutivos** |
| `undersampling` | `UndersamplingFilter` | conserva 1 de cada 2 puntos (índices pares) |

```bash
java -jar target/SpringBoot_REST_API_Blueprints-1.0.0.jar --spring.profiles.active=postgres,redundancy
java -jar target/SpringBoot_REST_API_Blueprints-1.0.0.jar --spring.profiles.active=postgres,undersampling
```

Dos detalles importantes:

1. Los perfiles de filtro **se combinan** con el de persistencia separándolos por
   coma. Si se activa solo `redundancy`, el perfil `postgres` deja de estar
   activo y la aplicación vuelve a la persistencia en memoria.
2. `IdentityFilter` lleva `@Profile("!redundancy & !undersampling")`. Sin esa
   condición habría dos beans de tipo `BlueprintsFilter` al activar cualquiera de
   los otros perfiles, y el arranque fallaría con
   `NoUniqueBeanDefinitionException`.

---

## 🗂️ Estructura de carpetas (arquitectura)

```
src/main/java/edu/eci/arsw/blueprints
  ├── model/         # Entidades de dominio: Blueprint, Point
  ├── dto/           # ApiResponse<T>: envoltura uniforme de respuestas
  ├── persistence/   # Interfaz BlueprintPersistence + InMemoryBlueprintPersistence
  │    └── impl/     # PostgresBlueprintPersistence
  ├── services/      # Lógica de negocio y orquestación
  ├── filters/       # Identity, Redundancy, Undersampling
  ├── controllers/   # BlueprintsAPIController + GlobalExceptionHandler
  └── config/        # Configuración (Swagger/OpenAPI, etc.)

src/main/resources
  ├── application.properties   # perfiles y conexión a PostgreSQL
  └── db/schema.sql            # esquema + datos de ejemplo
```

> Esta separación sigue el patrón **capas lógicas** (modelo, persistencia, servicios, controladores), facilitando la extensión hacia nuevas tecnologías o fuentes de datos.

---

## 📖 Actividades del laboratorio

### 1. Familiarización con el código base

Lo primero fue revisar cómo está armado el proyecto. Hay cuatro capas: modelo,
persistencia, servicios y controladores. Si se cambia el almacén o el filtro, el
controlador no hay que tocarlo.

En `model` están `Blueprint` y `Point`. Un blueprint es el autor, el nombre y la
lista de puntos. `Point` es un record con `x` y `y`; no es una tabla, solo un
punto del dibujo.

<img width="604" height="852" alt="Clases Blueprint y Point" src="https://github.com/user-attachments/assets/8442fd66-87e9-4c78-81e4-eb4dc70243bd" />

En persistencia, `InMemoryBlueprintPersistence` guarda todo en un
`ConcurrentHashMap`. Al arrancar carga tres planos de ejemplo: `john/house`,
`john/garage` y `jane/garden`. Si uno ya existe, `save` falla; si no está, el
`get` también falla. Eso es el contrato de `BlueprintPersistence`.

<img width="1319" height="816" alt="InMemoryBlueprintPersistence" src="https://github.com/user-attachments/assets/4510410a-70e9-41ee-a732-73e0bb48d3b0" />

`BlueprintsServices` no usa la clase concreta: le inyectan la interfaz
`BlueprintPersistence` y un `BlueprintsFilter`. El controlador solo llama a los
servicios. Por eso en el punto 2 no hubo que cambiar `BlueprintsServices`.

<img width="1064" height="783" alt="BlueprintsServices" src="https://github.com/user-attachments/assets/1a272265-57f8-4708-a6dd-0c660cc2c592" />

El controlador con el path nuevo está en el punto 3 (`image-6.png`).

# 2. Migración a persistencia en PostgreSQL

#### Configuración de la base de datos (Docker)

La base se levanta como un contenedor definido en docker-compose.yml, de modo que no hay
que instalar PostgreSQL en la máquina

![docker-compose.yml](image-1.png)

- **`image: postgres:16-alpine`** imagen oficial, variante ligera. Las credenciales crean   la base y el usuario en el
  primer arranque.
- **`pgdata:/var/lib/postgresql/data`** volumen nombrado donde PostgreSQL guarda sus
  archivos. Gracias a él **los datos sobreviven aunque el contenedor se destruya**.


```bash
docker compose up -d          # levanta la base
docker compose logs -f db     # esperar "database system is ready to accept connections"
```

> Como el script solo corre con el volumen vacío, para reaplicarlo desde cero hay que borrar
> el volumen: `docker compose down -v && docker compose up -d`.

#### Esquema relacional

![schema.sql](image-2.png)

El modelo de objetos Blueprint con una List<Point>` adentro no se puede guardar tal cual:
en un modelo relacional **una columna no puede contener una lista**. Se traduce entonces a una
relación **uno a muchos** con dos tablas:

#### Dependencias

![Dependencias del pom.xml](image-4.png)

1. El modelo son dos tablas JPA es maquinaria pesada para eso.
2. Con SQL explícito se ve exactamente qué consulta se ejecuta, sin comportamiento oculto.
3. Blueprint y Point no son entidades JPA. Point es un record
   inmutable y Blueprint es un POJO sin @Entity, sin @Id y sin constructor vacío. Usar
   JPA obligaría a modificar el modelo del dominio, que es justamente lo que el enunciado
   pide evitar

#### Conexión y selección de implementación

![application.properties](image-5.png)

- **`spring.profiles.active=postgres`** — decide qué implementación se instancia. Es
  **configuración, no código**: se puede sobreescribir al arrancar
  (`--spring.profiles.active=default`) sin recompilar ni volver a empaquetar. El mismo `.jar`
  sirve para ambos modos.

#### El contrato que no se modifica

Lo primero fue revisar los métodos que expone BlueprintPersistence, ya que el enunciado exige
mantener la interfaz intacta:

![Interfaz BlueprintPersistence](image.png)

saveBlueprint falla si el blueprint ya existe, y los get fallan si no
existe. La versión de PostgreSQL debe reproducir esa semántica aunque el mecanismo interno sea
completamente distinto.

Además se anotó InMemoryBlueprintPersistence con `@Profile("!postgres")`. fue el único
cambio en esa clase. Sin esa anotación
Spring encontraría dos beans candidatos para inyectar y la aplicación ni siquiera
arrancaría (`NoUniqueBeanDefinitionException`).

#### La nueva implementación

Teniendo claro el contrato, se creó PostgresBlueprintPersistence:

![PostgresBlueprintPersistence](image-3.png)

**Anotaciones de clase**

- `@Repository` — registra el bean y traduce los errores JDBC a la jerarquía
  `DataAccessException` de Spring.
- `@Profile("postgres")` — la otra mitad del interruptor. Junto con el `!postgres` del
  repositorio en memoria, garantiza que **exactamente uno** de los dos exista en cada arranque.

**Acceso a datos**

`JdbcTemplate` se recibe por **inyección de dependencias en el constructor**; Spring lo
construye con los datos de conexión de `application.properties`. Se usan tres operaciones:
`update` para escribir, `query` para leer varias filas y `queryForObject` para leer un valor.

Todos los parámetros van como marcadores `?` en lugar de concatenar cadenas, lo que evita
**inyección SQL**: el driver los trata como datos, nunca como código ejecutable.

**Detalles de implementación**

- **`saveBlueprint`** inserta la cabecera y luego los puntos en lote (`batchUpdate`),
  numerándolos `0, 1, 2…` en `ordinal`. No pregunta si el blueprint ya existe: deja que la
  **llave primaria** lo rechace y convierte la `DuplicateKeyException` en
  `BlueprintPersistenceException`. Ese `catch` es el equivalente exacto del `containsKey()` de
  la versión en memoria.
- **`@Transactional`** — guardar son dos operaciones (cabecera + puntos). Sin transacción, un
  fallo a mitad de camino dejaría un blueprint huérfano sin puntos. Es todo o nada.
- **`LEFT JOIN`** (no `INNER JOIN`) — con un `INNER JOIN`, un blueprint recién creado **sin
  puntos** desaparecería de las consultas. Con `LEFT JOIN` aparece con `x`/`y` en `NULL`. Por
  eso el `RowMapper` usa `rs.wasNull()`: `getInt()` devuelve `0` ante un `NULL`, y `0` es una
  coordenada perfectamente válida, así que sin esa verificación aparecería un punto fantasma en
  `(0,0)`.
- **`group()`** — resuelve el desfase objeto-relacional. El `JOIN` devuelve filas *planas* con
  la cabecera repetida (`john/house` sale 4 veces, una por punto) y este método las reagrupa en
  objetos `Blueprint` con su lista de puntos. Se hace en **una sola consulta** en lugar de una
  por blueprint, evitando el problema **N+1**. Usa `LinkedHashMap`/`LinkedHashSet` y no
  `HashMap`, porque estos últimos **no conservan el orden** y se perdería la secuencia que el
  `ORDER BY p.ordinal` acaba de establecer.

#### Verificación del contrato

El contrato se mantuvo: `BlueprintsServices` y `BlueprintsAPIController` **no requirieron ningún
cambio** para esta migración. La razón no son los perfiles, sino que ambos dependen únicamente
de la **interfaz** `BlueprintPersistence` y nunca de una clase concreta — esto es **inversión de
dependencias**. Los perfiles solo deciden *cuál* implementación se inyecta; la interfaz es la
que hace que a las capas superiores les dé igual cuál sea.

```bash
git status --short src/main/java/edu/eci/arsw/blueprints/
```

`BlueprintsServices.java` **no aparece** en la lista de archivos modificados: esa ausencia es la
evidencia de que el contrato se respetó.

#### Evidencia — persistencia en PostgreSQL

Se realizaron cuatro verificaciones sobre la migración. El procedimiento completo está en la
sección [Cómo reproducir la evidencia](#-cómo-reproducir-la-evidencia).

**a) El esquema se aplica automáticamente al levantar la base**

Partiendo de un volumen vacío (`docker compose down -v`), tras ejecutar `docker compose up -d` y
sin correr ningún script de forma manual, el contenedor ya contiene las dos tablas:

```
$ docker compose ps
NAME             IMAGE                STATUS         PORTS
blueprints-db    postgres:16-alpine   Up             0.0.0.0:5432->5432/tcp

$ docker exec blueprints-db psql -U blueprints -d blueprintsdb -c "\dt"
            List of relations
 Schema |      Name       | Type  |   Owner
--------+-----------------+-------+------------
 public | blueprint       | table | blueprints
 public | blueprint_point | table | blueprints
```

![Las tablas blueprint y blueprint_point creadas automáticamente](image-10.png)

Esto confirma que el montaje de `schema.sql` en `/docker-entrypoint-initdb.d/` funcionó: la
imagen oficial de PostgreSQL ejecuta ese script en el primer arranque con el volumen vacío. El
borrado del volumen es necesario justamente porque, si el contenedor ya tiene datos, el script
no vuelve a ejecutarse.

**b) La persistencia sobrevive al reinicio de la aplicación**

Es la verificación central de la migración. Se siguieron cuatro pasos:

1. Se creó desde Swagger un blueprint que no forma parte de los datos semilla
   (`POST /api/v1/blueprints` con `sebas/kaiser`), y la API respondió `201 Created` con la
   cabecera `Location`.
2. Se consultó la base directamente y el registro ya estaba almacenado, con sus puntos
   numerados en la columna `ordinal`:
   ```
   $ docker exec blueprints-db psql -U blueprints -d blueprintsdb \
       -c "SELECT author, bp_name, ordinal, x, y FROM blueprint_point ORDER BY author, bp_name, ordinal;"
   ```
3. Se detuvo por completo la aplicación con `Ctrl+C` y se volvió a arrancar. **El contenedor de
   PostgreSQL no se detuvo en ningún momento**: lo que se reinicia es el proceso Java, que es
   precisamente donde vivía el estado en la versión anterior.
4. Se consultó de nuevo el mismo blueprint con `GET` y siguió existiendo, con los mismos puntos
   y en el mismo orden.

Paso 1 — la creación responde `201` y la cabecera `location` apunta al recurso recién creado,
tal como indica la especificación HTTP:

![POST desde Swagger: 201 Created con la cabecera location](image-15.png)

Paso 2 — la cabecera del blueprint quedó registrada en la base:

![La fila sebas/kaiser en la tabla blueprint](image-14.png)

y sus puntos se numeraron en `ordinal`, a continuación de los datos semilla:

![Los puntos de sebas/kaiser con ordinal 0 y 1](image-12.png)

Paso 3 — `Ctrl+C` en la app y otra vez `mvn spring-boot:run`. Docker se dejó
corriendo. En el log tiene que salir el perfil; con postgres aparece
`The following 1 profile is active: "postgres"`. Así se ve la consola al
arrancar (en esta captura el perfil es `default`):

![Consola de Maven al arrancar la aplicación](image-13.png)

Paso 4 — tras reiniciar, el blueprint sigue siendo consultable desde la API:

![Consulta del blueprint creado tras reiniciar la aplicación](image-11.png)

El paso 3 es el que demuestra la migración. Con `InMemoryBlueprintPersistence` el
`ConcurrentHashMap` vivía en el heap de la JVM, de modo que el dato desaparecía al terminar el
proceso. Con `PostgresBlueprintPersistence` el estado reside fuera de la aplicación y sobrevive
a su reinicio.

**c) Ambas implementaciones producen la misma respuesta**

Se arrancó la aplicación dos veces, cambiando únicamente el perfil activo y sin recompilar:

```bash
mvn spring-boot:run                                      # PostgresBlueprintPersistence
mvn spring-boot:run -Dspring-boot.run.profiles=default   # InMemoryBlueprintPersistence
```

> En PowerShell el argumento debe ir entrecomillado —
> `mvn spring-boot:run "-Dspring-boot.run.profiles=default"`— o el intérprete lo divide y Maven
> falla con *Unknown lifecycle phase*.

El cambio de implementación se observa en el propio arranque, sin recompilar ni modificar ningún
archivo:

![Arranque con el perfil default: InMemoryBlueprintPersistence](image-13.png)

Con ese perfil activo, la consulta de los datos semilla responde exactamente igual que con
PostgreSQL: mismos campos, mismos puntos y en el mismo orden.

![Consulta de los blueprints de un autor con la implementación en memoria](image-16.png)

Que la respuesta no cambie es la evidencia de que el contrato de `BlueprintPersistence` se
respetó: se sustituyó por completo el motor de almacenamiento y el cliente de la API no percibió
ninguna diferencia.

El contraste se aprecia mejor con el blueprint creado en la prueba anterior. Consultando por el
autor `sebas`, la implementación en memoria responde `404`:

![Con el perfil default el autor sebas no existe: 404](image-17.png)

mientras que ese mismo blueprint sigue en PostgreSQL, como muestra la consulta con `psql` de más
arriba y como lo devolvía la propia API con el perfil `postgres`.

Ambos resultados son correctos y no se contradicen. `psql` consulta PostgreSQL directamente,
sin pasar por la aplicación, mientras que Swagger consulta la implementación activa. Las dos
implementaciones son almacenes independientes: el enunciado pide *reemplazar* la persistencia y
mantener el contrato de la interfaz, no sincronizar los datos entre ambas. Que los datos semilla
(`john/house` y demás) coincidan es deliberado: `schema.sql` se cargó con los mismos valores que
inicializan la versión en memoria, precisamente para poder compararlas.

**Nota sobre el orden del listado.** `GET /api/v1/blueprints` devuelve los mismos blueprints en
ambos perfiles, pero en distinto orden: la interfaz declara `Set<Blueprint>`, y un conjunto no
garantiza orden. La versión en memoria conserva el orden de inserción del mapa y la de
PostgreSQL el del `ORDER BY b.author, b.name`. El orden que sí está garantizado —y que importa,
porque los puntos son los vértices de un dibujo— es el de los puntos dentro de cada blueprint,
asegurado por la columna `ordinal`.

**d) Pruebas automatizadas**

La suite completa se ejecuta sin necesidad de tener la base de datos levantada, porque las
pruebas declaran `@ActiveProfiles("default")`:

```
$ mvn test
Tests run: 19, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

![Suite completa: 19 pruebas, 0 fallas](image-18.png)

# 3. Buenas prácticas de API REST

#### Versionamiento del path

El path base pasó de `/blueprints` a `/api/v1/blueprints`:

![Path base versionado en el controlador](image-6.png)

El prefijo `v1` permite publicar más adelante una `v2` con un contrato distinto sin romper a
los clientes que ya consumen la versión actual: ambas pueden convivir mientras los consumidores
migran.

En la misma imagen se ve otro cambio: el tipo de retorno dejó de ser `ResponseEntity<?>` y ahora
es `ResponseEntity<ApiResponse<Set<Blueprint>>>`. Con el comodín `?` el compilador no verificaba
nada y Swagger no podía documentar la forma de la respuesta; con el tipo explícito la firma del
método es a la vez el contrato.

#### Códigos HTTP

Los códigos se reparten en dos lugares según el camino que tome la petición.

Los de éxito los define cada endpoint en el controlador, porque solo él sabe si su operación
devuelve 200, 201 o 202:

![Códigos de éxito en el controlador](image-7.png)

- `200 OK` en las tres consultas `GET`.
- `201 Created` en el `POST`, acompañado de la cabecera `Location` con la URL del recurso
  recién creado, tal como indica la especificación HTTP. El código original devolvía el 201 con
  el cuerpo vacío; ahora también retorna el blueprint, así el cliente no necesita hacer un `GET`
  adicional.
- `202 Accepted` al agregar un punto.

Los de error están centralizados en `GlobalExceptionHandler`, anotado con
`@RestControllerAdvice`, que intercepta las excepciones de todos los controladores y las traduce
a respuestas HTTP:

![Manejo centralizado de errores](image-8.png)

| Excepción | Código |
|-----------|--------|
| `BlueprintNotFoundException` | `404 Not Found` |
| `BlueprintPersistenceException` | `409 Conflict` |
| `MethodArgumentNotValidException` | `400` con el mapa `campo → motivo` |
| `HttpMessageNotReadableException` | `400 Bad Request` |
| `NoResourceFoundException` | `404` para rutas inexistentes |
| `HttpRequestMethodNotSupportedException` | `405 Method Not Allowed` |
| `Exception` | `500`, registrado en el log |

Gracias a esto el controlador ya no repite un `try/catch` por método: declara
`throws BlueprintNotFoundException` y deja subir la excepción. Spring escoge siempre el
manejador más específico, de modo que el handler genérico de `Exception` solo atiende lo que
ningún otro cubre.

Dos decisiones que vale la pena señalar:

- El código base devolvía `403 Forbidden` cuando el blueprint ya existía. `403` significa "no
  tienes permiso", que describe una situación distinta; el código correcto para un choque con
  el estado actual del servidor es `409 Conflict`.
- El manejador de `Exception` registra la traza completa en el servidor pero responde solo
  `"internal server error"`. Devolver el stack trace al cliente sería una fuga de información.

#### Respuesta uniforme `ApiResponse<T>`

![Clase ApiResponse](image-9.png)

Antes, un éxito devolvía el objeto pelado y un error devolvía `Map.of("error", ...)`: dos formas
distintas que obligaban al cliente a tratar cada caso por separado. Ahora toda respuesta usa la
misma envoltura:

```json
{
  "code": 200,
  "message": "execute ok",
  "data": { "author": "john", "name": "house", "points": [] }
}
```

El parámetro genérico `<T>` permite reusar la clase con cualquier carga útil:
`ApiResponse<Blueprint>`, `ApiResponse<Set<Blueprint>>` o `ApiResponse<Map<String,String>>` para
el detalle de los errores de validación.

Los métodos estáticos `ok`, `created`, `accepted` y `error` funcionan como fábricas: cada
endpoint no tiene que recordar qué número ni qué mensaje corresponde, así que los textos salen
consistentes en toda la API. Los tres primeros llevan datos y los usa el controlador; `error`
deja `data` en `null`, llena `message` y lo usa el manejador de excepciones.

El campo `code` repite dentro del cuerpo el estado que ya viaja en la cabecera HTTP. Es
redundancia intencional: hay clientes que no inspeccionan cabeceras con facilidad y pueden
decidir leyendo únicamente el JSON.

#### Validación de la entrada

El `POST` no recibe un `Blueprint` sino el DTO `NewBlueprintRequest`, para no acoplar el modelo
del dominio al formato de la petición HTTP. Sus campos llevan `@NotBlank` y `@NotNull` con
mensajes propios, y el parámetro va anotado con `@Valid`, de modo que Spring valida antes de
entrar al método. Si algo falla lanza `MethodArgumentNotValidException`, que el manejador
convierte en un `400` con el detalle campo por campo, sin escribir un solo `if`.

#### Evidencia — API REST

Las peticiones se ejecutaron desde Swagger UI, que muestra en la misma pantalla el código de
estado, el cuerpo de la respuesta y las cabeceras.

**Consulta exitosa — `200 OK`.** La respuesta llega envuelta en `ApiResponse`: los campos `code`
y `message` acompañan siempre a `data`, que aquí contiene la lista de blueprints del autor.

![GET de los blueprints de un autor: 200 con la envoltura ApiResponse](image-16.png)

**Creación — `201 Created`.** Además del código correcto, la respuesta incluye la cabecera
`location` con la URL del recurso recién creado y devuelve el blueprint completo, de modo que el
cliente no necesita una segunda petición para conocerlo.

![POST de un blueprint nuevo: 201 Created con la cabecera location](image-15.png)

**Recurso inexistente — `404 Not Found`.** El error lo produce `GlobalExceptionHandler` al
interceptar `BlueprintNotFoundException`, y sale con **la misma envoltura** que las respuestas
correctas: `code` con el estado, `message` con la causa y `data` en `null`.

![Consulta de un autor inexistente: 404 con el mismo formato de respuesta](image-17.png)

Esa uniformidad es el objetivo del punto: el cliente parsea siempre la misma estructura, sin
importar si la operación tuvo éxito o falló.

Los demás códigos definidos (`202` al agregar un punto, `400` por validación, `409` por duplicado
y `405` por verbo no soportado) están cubiertos por las pruebas automatizadas de
`BlueprintsAPIControllerTest`, que verifican tanto el estado HTTP como el contenido de la
respuesta.


# 4. OpenAPI / Swagger

En el `pom.xml` está `springdoc-openapi-starter-webmvc-ui`. Con eso Spring arma
Swagger solo, no hay que escribir un YAML.

`OpenApiConfig` pone el título, la versión `v1` y una descripción corta. Se abre
en:

- Swagger UI: <http://localhost:8080/swagger-ui.html>
- OpenAPI JSON: <http://localhost:8080/v3/api-docs>

En cada endpoint pusimos `@Operation` y un `@ApiResponse` por código. Los
`@Parameter` llevan ejemplos (`john`, `house`) para no tener que recordar los
nombres al probar.

Ojo: el DTO también se llama `ApiResponse`. Java no deja importar las dos clases
a la vez, así que en el controlador el DTO va por import y la anotación de
Swagger con el nombre largo.

#### Evidencia — Swagger

Probamos todo desde Swagger. Ahí se ve el path, el código HTTP, las cabeceras y
el JSON.

Path y anotaciones:

![Path /api/v1/blueprints en el controlador](image-6.png)

GET de un autor (`200`):

![GET desde Swagger](image-16.png)

POST de un blueprint nuevo (`201` y cabecera `Location`):

![POST desde Swagger](image-15.png)

Autor que no existe (`404`):

![404 desde Swagger](image-17.png)

# 5. Filtros de *Blueprints*

Hay tres filtros, todos implementan `BlueprintsFilter`. El servicio los usa
solo en `getBlueprint` (cuando se pide un plano por autor y nombre). Si se listan
todos o los de un autor, salen los puntos como están guardados.

| Perfil | Qué hace | `john/house` |
|--------|----------|--------------|
| *(ninguno)* | `IdentityFilter`, no toca nada | 4 puntos |
| `redundancy` | quita duplicados seguidos | igual, porque house no tiene repetidos juntos |
| `undersampling` | deja 1 de cada 2 (posiciones 0, 2, 4…) | 2 puntos: `(0,0)` y `(10,10)` |

`RedundancyFilter` solo borra si el punto es igual al de al lado. Si va
`(1,1), (2,2), (1,1)` se quedan los tres. Para verlo hay que crear uno con
puntos repetidos, tipo `[{"x":1,"y":1},{"x":1,"y":1},{"x":2,"y":2}]`.

El perfil del filtro se pone junto con el de la base, separados por coma. Si se
pone solo `redundancy`, se apaga `postgres` y vuelve a memoria:

```bash
# Linux / macOS / Git Bash
mvn spring-boot:run -Dspring-boot.run.profiles=postgres,undersampling
mvn spring-boot:run -Dspring-boot.run.profiles=postgres,redundancy
```

```powershell
# PowerShell (van las comillas)
mvn spring-boot:run "-Dspring-boot.run.profiles=postgres,undersampling"
mvn spring-boot:run "-Dspring-boot.run.profiles=postgres,redundancy"
```

`IdentityFilter` está con `@Profile("!redundancy & !undersampling")`. Si no, al
activar otro filtro quedarían dos beans y Spring no arranca.

#### Evidencia — filtros

Los casos de los filtros están en `BlueprintsFilterTest` y salen en las 19
pruebas:

![mvn test: 19 pruebas](image-18.png)

Sin filtro, el GET de `john` trae `house` con los 4 puntos. Con
`undersampling` deberían quedar 2.

![GET de john sin filtro](image-16.png)

---


## ✅ Entregables

1. Repositorio en GitHub con:  
   - Código fuente actualizado.  
   - Configuración PostgreSQL (`application.yml` o script SQL).  
   - Swagger/OpenAPI habilitado.  
   - Clase `ApiResponse<T>` implementada.  

2. Documentación:  
   - Informe de laboratorio con instrucciones claras.  
   - Evidencia de consultas en Swagger UI y evidencia de mensajes en la base de datos.  
   - Breve explicación de buenas prácticas aplicadas.  

---

## 📊 Criterios de evaluación

| Criterio | Peso |
|----------|------|
| Diseño de API (versionamiento, DTOs, ApiResponse) | 25% |
| Migración a PostgreSQL (repositorio y persistencia correcta) | 25% |
| Uso correcto de códigos HTTP y control de errores | 20% |
| Documentación con OpenAPI/Swagger + README | 15% |
| Pruebas básicas (unitarias o de integración) | 15% |

**Bonus**:  

- Imagen de contenedor (`spring-boot:build-image`).  
- Métricas con Actuator.
