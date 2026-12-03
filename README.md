# RastreadorHabitos

Rastreador de hábitos con metas — Programación III · TDS-007 · ITLA · 2026-C-3

## Inicio rápido (proyecto final)

Solo hace falta **Docker** (Docker Desktop abierto, o Docker Engine con Compose v2). Desde una
terminal:

```bash
git clone https://github.com/Jeyson-Dev/RastreadorHabitos.git
cd RastreadorHabitos
cp .env.example .env          # en PowerShell: Copy-Item .env.example .env
docker compose up --build
```

La primera vez tarda unos minutos. Cuando la consola muestra `Now listening on: http://[::]:8080`:

| Qué | Dirección |
|---|---|
| La aplicación web (frontend) y la API, en el mismo puerto | `http://localhost:5003` (la API va debajo de `/api`, por ejemplo `http://localhost:5003/api/estado`) |
| Los correos que envía la aplicación (Mailpit): enlace de activación, recuperación de contraseña y avisos | `http://localhost:8025` |

1. Regístrese en `http://localhost:5003` y abra el enlace de activación que llega a Mailpit.
2. Para tener un Administrador, en otra terminal y desde la raíz del repositorio:
   `docker compose exec app dotnet RastreadorHabitos.Api.dll promover-administrador <correo>`.
3. Detener: `docker compose down` (los datos se conservan; `docker compose down -v` los borra).

Las pruebas (`dotnet test` desde la raíz, con el [.NET SDK 10](https://dotnet.microsoft.com/download))
no necesitan Docker, SQL Server ni variables de entorno. El resto de este README detalla cada
práctica y cómo provocar cada criterio de aceptación.

## Estado de la Práctica 1 — Control de acceso

| Funcionalidad | Requisitos | Estado |
|---|---|---|
| Registro y activación | RF-CA-01, 02, 14, 15, 16, 17 · RF-NOT-08, 09, 12, 13 · RD-05, 07, 08, 09, 10 | ✅ Implementado |
| Sesión | RF-CA-03, 07, 18, 19 | ✅ Implementado |
| Roles y administración | RF-CA-04, 05, 06, 08, 20, 21 · RD-06 | ✅ Implementado |
| Contraseñas | RF-CA-09 a 13, 22 | ✅ Implementado |
| Máquina de estados de negocio (`Meta`) | RF-NEG-03, 04, 05 · RD-04 | ✅ Estructura declarada. En la Práctica 3 se reemplazó por la máquina de [`docs/maquina-de-estados.md`](docs/maquina-de-estados.md) |

Enunciado completo: [`docs/practica1-control-acceso.md`](docs/practica1-control-acceso.md).

## Estado de la Asignación 2 — Gestión de permisos

| Funcionalidad | Requisitos | Estado |
|---|---|---|
| Crear y consultar solicitudes | RF-GP-01, 02 · RD-06, 07, 09 | ✅ Implementado |
| Resolver solicitudes (aprobar, aplicar y rechazar) | RF-GP-03, 04, 05, 06, 07 · RD-04, 06, 07, 09 | ✅ Implementado |
| Suite de pruebas | RD-12 · RF-GP-03, 04, 06 | ✅ [Pruebas](#pruebas) |

Enunciado completo: [`docs/asignacion2-gestion-permisos.md`](docs/asignacion2-gestion-permisos.md).
Cómo provocar cada criterio: [Gestión de permisos](#gestión-de-permisos--asignación-2).

## Estado de la Práctica 2 — Una suite que detecta defectos

| Entregable | Requisitos | Estado |
|---|---|---|
| Suite sobre Gestión de permisos, con una prueba identificada por cada requisito | RF-GP-01 a 07 · RD-12 | ✅ [Pruebas](#pruebas) |
| Detección de los seis defectos de la variante A | RF-GP-02, 04, 06, 07 | ✅ [Defectos](#defectos) |
| Control de acceso sigue funcionando | Práctica 1 | ✅ Mismas instrucciones de arriba |

Enunciado completo: [`docs/practica2-suite-defectos.md`](docs/practica2-suite-defectos.md).

## Estado de la Práctica 3 — Módulo de negocio, sus pruebas y su integración

| Entregable | Requisitos | Estado |
|---|---|---|
| Módulo de negocio con siete funcionalidades separables, protegidas por Control de acceso | RF-NEG-02, 06 · RD-06, 07, 09 | ✅ [Módulo de negocio](#módulo-de-negocio--práctica-3) |
| Máquina de estados de la Meta: estados y transiciones en un solo lugar, prohibidas explícitas y estado terminal | RF-NEG-03, 04, 05, 09 · RD-04 | ✅ [`docs/maquina-de-estados.md`](docs/maquina-de-estados.md) |
| Operación que requiere un permiso de Gestión de permisos (`LIMITE_HABITOS_AMPLIADO`) | RF-GP-05 · RF-NEG-06 | ✅ [Cómo probarla](#la-operación-que-requiere-un-permiso-de-gestión-de-permisos) |
| Control de acceso y Gestión de permisos siguen funcionando | Prácticas 1 y 2 | ✅ Mismas instrucciones de arriba |

Enunciado completo: [`docs/practica3-modulo-negocio.md`](docs/practica3-modulo-negocio.md).

## Estado de la Práctica 4 — Contenedor, documentos y API externa

| Entregable | Requisitos | Estado |
|---|---|---|
| Manejador de documentos: subir, listar, descargar y eliminar (lógico), con rechazo de documentos ajenos | RF-DOC-01 a 04 · RD-06, 07 | ✅ [Manejador de documentos](#manejador-de-documentos--práctica-4) |
| El proyecto en contenedores con un solo comando (`cp .env.example .env` + `docker compose up --build`) | Práctica 4 §1.2 · RD-10 | ✅ [Contenedor](#contenedor) |
| Datos y documentos en volúmenes con nombre, que sobreviven a `docker compose down` | RF-DOC-05 · RD-09 | ✅ [Datos que sobreviven](#datos-que-sobreviven) |
| API externa (WeatherAPI.com) con su clave como secreto y rechazo controlado | Práctica 4 §1.4 · RD-07, 08, 10 | ✅ [API externa](#api-externa) |
| Control de acceso, Gestión de permisos y módulo de negocio siguen funcionando | Prácticas 1 a 3 | ✅ Mismas instrucciones, con las [equivalencias del contenedor](#equivalencias-con-el-resto-de-este-readme) |

Enunciado completo: [`docs/practica4-contenedor-documentos-api.md`](docs/practica4-contenedor-documentos-api.md).

## Estado de la Práctica 5 — Notificaciones, cola de correos y reportes

| Entregable | Requisitos | Estado |
|---|---|---|
| Archivo de contexto del agente y criterios de aceptación, escritos antes de delegar | P5 §1.1 | ✅ [`AGENTS.md`](AGENTS.md) (sección 0) y [`docs/criterios-notificaciones-reportes.md`](docs/criterios-notificaciones-reportes.md) |
| Notificaciones: solicitud creada y resuelta, evento del negocio, bandeja propia, marcar como leída, doble canal y preferencia de correo | RF-NOT-01 a 07 · RD-06 | ✅ [Notificaciones](#notificaciones) |
| Cola de correos: encolar, procesador independiente, 3 intentos y Fallido, consulta del Administrador, sin duplicados, SMTP por variables | RF-NOT-08 a 13 · RD-10 | ✅ [Cola de correos](#cola-de-correos) |
| Reportes con agregación: solicitudes por estado y mes (Core) y cumplimiento semanal (negocio), por rol y por rango de fechas | RF-REP-01 a 05 · RD-07 | ✅ [Reportes](#reportes) |
| Los seis frentes de la revisión acumulada siguen funcionando | P5 §1.5 | ✅ Mismas instrucciones de este README, desde [Contenedor](#contenedor) |

Enunciado completo: [`docs/practica5-notificaciones-reportes.md`](docs/practica5-notificaciones-reportes.md).

## Estado de la Asignación 3 — Auditoría de lo delegado

| Entregable | Requisitos | Estado |
|---|---|---|
| Auditoría de notificaciones, cola y reportes con revisores independientes: 4 hallazgos reproducidos ejecutando el proyecto | A3 §1.1 | ✅ [`docs/bitacora-asignacion-3.md`](docs/bitacora-asignacion-3.md) |
| Un commit por hallazgo, corrigiendo la causa | A3 §1.2 | ✅ `a9094a4`, `30094f5`, `1bb3606`, `39dfe60` |
| Una prueba de regresión por hallazgo, que falla antes y pasa después | A3 §1.3 | ✅ [Pruebas de regresión de la Asignación 3](#pruebas-de-regresión-de-la-asignación-3) |
| Bitácora y cambios en el contexto y en los criterios | A3 §1.4 | ✅ Bitácora, `AGENTS.md` («Reglas que salen de la auditoría») y la sección 5 de los criterios |

Enunciado completo: [`docs/asignacion3-auditoria-delegacion.md`](docs/asignacion3-auditoria-delegacion.md).

## Estado de la Asignación 4 — Historial de auditoría

| Entregable | Requisitos | Estado |
|---|---|---|
| Registro de auditoría con usuario, acción, entidad, identificador, fecha y hora, y valor anterior y nuevo, en el mismo guardado que cada cambio | RF-AUD-01 a 05 · RF-DOC-06 · RD-03 · RD-11 | ✅ [Auditoría](#auditoría) |
| Consulta solo para el Administrador, por usuario, entidad y rango de fechas; sin ninguna operación de edición ni borrado | RF-AUD-06, 07 · RD-06, 07 | ✅ [Auditoría](#auditoría) |
| Pruebas de cada evento, del rechazo al Estándar y de la inmutabilidad | A4 §1.2 · RD-12 | ✅ [Pruebas de la auditoría](#pruebas-de-la-auditoría-asignación-4) |
| Bitácora con el agente y paralelo con git | A4 §1.3 | ✅ [`docs/bitacora-asignacion-4.md`](docs/bitacora-asignacion-4.md) |

Enunciado completo: [`docs/asignacion4-historial-auditoria.md`](docs/asignacion4-historial-auditoria.md).

## Stack

- C# / ASP.NET Core Web API (.NET 10), con sesión por JWT (Bearer token)
- SQL Server 2022 con Entity Framework Core 10
- Frontend en React + Vite + Tailwind CSS (`frontend/`), servido por la API en el mismo puerto
- xUnit para las pruebas
- Docker Compose para ejecutar (API, SQL Server, enviador de la cola de correos y Mailpit)

## Requisitos previos

Solo **Docker** (Docker Desktop, o Docker Engine con Docker Compose v2). No hace falta instalar
.NET, SQL Server ni un servidor de correo: todo corre dentro de la composición (ver
[Contenedor](#contenedor)).

Para ejecutar sin Docker (alternativa, ver
[Ejecutar sin Docker](#ejecutar-sin-docker-alternativa)) hacen falta el
[.NET SDK 10](https://dotnet.microsoft.com/download), un SQL Server con permiso para crear bases
de datos y un servidor SMTP (por ejemplo Gmail con una
[contraseña de aplicación](https://myaccount.google.com/apppasswords), o
[smtp4dev](https://github.com/rnwood/smtp4dev)).

## Clonar el repositorio

```bash
git clone https://github.com/Jeyson-Dev/RastreadorHabitos.git
cd RastreadorHabitos
```

## Contenedor

Forma principal de ejecutar el proyecto. Desde la raíz de un clon limpio, en cualquier terminal:

```bash
cp .env.example .env
docker compose up --build
```

En PowerShell, el primer paso es `Copy-Item .env.example .env`. Copiar `.env.example` a `.env` es
el único paso previo: trae todas las variables con valores de ejemplo que funcionan tal cual. El
`.env` no se versiona (lo excluye `.gitignore`).

La primera vez tarda unos minutos (descarga las imágenes y compila). Está listo cuando la consola
muestra `Now listening on: http://[::]:8080`.

| Qué | Dirección |
|---|---|
| **La API** | **`http://localhost:5003`**. `http://localhost:5003/api/estado` responde `{ "aplicacion": "Rastreador de hábitos con metas", "estado": "En funcionamiento", … }`; todas las rutas de este README van debajo, por ejemplo `http://localhost:5003/api/cuentas/registro` |
| Los correos que envía la aplicación (Mailpit) | `http://localhost:8025` |

**Detener el proyecto:** `Ctrl+C` en la terminal donde corre y después `docker compose down`
(o directamente `docker compose down` desde otra terminal, en la raíz del repositorio). Los datos
se conservan: usuarios, solicitudes, hábitos, metas y documentos sobreviven a `docker compose down`
y a volver a levantar con `docker compose up` (ver [Datos que sobreviven](#datos-que-sobreviven)).
`docker compose down -v` sí borra todos los datos.

### Datos que sobreviven

Los datos viven en dos **volúmenes con nombre**, fuera de las imágenes (RF-DOC-05, RD-09):

| Volumen | Qué guarda | Montado en |
|---|---|---|
| `rastreadorhabitos_datos-sqlserver` | La carpeta de datos de SQL Server: usuarios, sesiones, solicitudes de permiso, hábitos, metas, la cola de correos y los registros de documentos | `/var/opt/mssql` del servicio `sqlserver` |
| `rastreadorhabitos_documentos` | Los archivos de los documentos subidos | `/app/documentos` del servicio `app` (`Documentos__Ruta`) |

`docker compose down` borra los contenedores pero **no** los volúmenes; solo
`docker compose down -v` los borra. Para comprobarlo:

1. Con el proyecto levantado, registrar y activar un usuario, iniciar sesión y subir un documento
   (`POST /api/documentos`, ver [Manejador de documentos](#manejador-de-documentos--práctica-4)).
   Guardar su `id`.
2. `docker compose down` (sin `-v`). `docker volume ls` sigue mostrando los dos volúmenes.
3. `docker compose up` (sin `--build` también sirve).
4. El usuario inicia sesión con su contraseña (`POST /api/sesion/iniciar` → `200`), el documento
   sigue en `GET /api/documentos` y `GET /api/documentos/{id}/descarga` devuelve el mismo archivo.

El archivo está en el volumen y no en la imagen:

```bash
docker run --rm -v rastreadorhabitos_documentos:/v --entrypoint ls rastreadorhabitos-app -l /v
docker run --rm --entrypoint ls rastreadorhabitos-app -la /app/documentos
```

(En Git Bash, anteponer `MSYS_NO_PATHCONV=1` a cada comando para que no convierta las rutas.)
El primer comando lista los archivos guardados (uno por documento, con su `id` como nombre); el
segundo muestra que la carpeta de la imagen está vacía. Un documento eliminado (borrado lógico)
también conserva su archivo en el volumen.

### Qué levanta la composición

`docker-compose.yml` define cuatro servicios, que se encuentran por nombre, nunca por `localhost`:

| Servicio | Qué es | Puerto en el equipo |
|---|---|---|
| `app` | La API (imagen del `Dockerfile`). Espera a que SQL Server esté listo (healthcheck) y al arrancar aplica las migraciones de todas las piezas: la base `RastreadorHabitos` se crea sola | `5003` |
| `sqlserver` | SQL Server 2022 | Ninguno: solo es accesible dentro de la composición |
| `enviador` | El enviador de la cola de correos (RF-NOT-09): un proceso aparte, con la misma imagen, que ejecuta `enviar-correos` cada 10 segundos | Ninguno |
| `mailpit` | Servidor de correo de captura: recibe los correos que envía el enviador y los muestra en su página | `8025` (solo su página) |

### Equivalencias con el resto de este README

El resto del README sirve igual con el contenedor. Donde dice:

- **«Ejecutar el enviador»:** el servicio `enviador` lo hace solo cada 10 segundos. Basta esperar
  unos segundos y abrir `http://localhost:8025`, donde aparece el correo con el enlace de
  activación o el código de recuperación. Para ejecutarlo a mano, con la salida que se describe en
  [Enviar los correos pendientes](#enviar-los-correos-pendientes-enviador-de-la-cola):

  ```bash
  docker compose exec app dotnet RastreadorHabitos.Api.dll enviar-correos
  ```

- **«El comando `promover-administrador`»** (crear el primer Administrador):

  ```bash
  docker compose exec app dotnet RastreadorHabitos.Api.dll promover-administrador <correo>
  ```

- **«Consulta SQL»:** se abre una consola de SQL Server dentro de su contenedor (toma la
  contraseña de la variable del propio contenedor), se escribe la consulta, después `GO` en otra
  línea, y `exit` para salir:

  ```bash
  docker compose exec sqlserver bash -c '/opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P "$MSSQL_SA_PASSWORD" -C -d RastreadorHabitos'
  ```

- **«Apagar el servidor SMTP»:** `docker compose stop mailpit`. Cada vuelta del enviador suma un
  intento fallido a cada correo pendiente y lo informa en su log (`docker compose logs enviador`).
  Un correo se intenta **como máximo 3 veces** y después queda `Fallido` (ver
  [Cola de correos](#cola-de-correos)). Con el enviador automático, eso pasa en unos 30 segundos.
  Para ver salir un correo que estaba pendiente: con `docker compose start mailpit` dentro de esos
  30 segundos sale en la siguiente vuelta, una sola vez. Para controlar cada intento a mano,
  detener antes el enviador automático (`docker compose stop enviador`) y ejecutarlo como dice el
  punto anterior.
- **«Reiniciar la aplicación»:** `docker compose restart app`, o `docker compose down` y
  `docker compose up`.

Para recibir los correos en un buzón real en lugar de Mailpit, se ponen en `.env` los datos de un
servidor SMTP real (`Smtp__Host=smtp.gmail.com`, `Smtp__Puerto=587`, `Smtp__UsarSsl=true`, la
cuenta en `Smtp__Usuario` y `Smtp__Remitente`, y su contraseña de aplicación en
`Smtp__Contrasena`) y se vuelve a levantar.

## Frontend

La interfaz web (React + Vite + Tailwind CSS) vive en `frontend/`. **No hace falta instalar nada
para usarla:** `docker compose up --build` la compila dentro de la imagen (etapa de Node del
`Dockerfile`) y la API la sirve en el mismo puerto, **`http://localhost:5003`**. Las rutas `/api/…`
siguen siendo la API; cualquier otra dirección (`/`, `/metas`, `/activar?token=…`) es una pantalla
del frontend.

| Qué | Cómo |
|---|---|
| Usarla | `http://localhost:5003` con el proyecto levantado |
| Desarrollarla con recarga en caliente | Con la API corriendo (Docker o `dotnet run`): `cd frontend`, `npm install` y `npm run dev` → `http://localhost:5173`. Vite reenvía `/api` a `http://localhost:5003` (otra dirección con la variable `VITE_URL_API`) |
| Sus pruebas | `cd frontend`, `npm install` y `npm test` (Vitest + Testing Library, sin levantar la API) |
| Compilarla fuera de Docker | `cd frontend` y `npm run build`: escribe en `src/Api/RastreadorHabitos.Api/wwwroot/`, que no se versiona |

El token de sesión se guarda en el navegador y se envía como `Authorization: Bearer`. El frontend
oculta las pantallas de administración a quien no es Administrador, pero **la autorización real la
decide la API** en cada petición.

La API responde con cabeceras de seguridad en todas las respuestas: `Content-Security-Policy` (solo
scripts propios), `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer` y
`X-Frame-Options: DENY`.

## API externa

| | |
|---|---|
| **API** | [WeatherAPI.com](https://www.weatherapi.com), operación `forecast.json` (pronóstico del día). Exige clave. |
| **Operación del proyecto que la usa** | `GET /api/habitos/hoy?ciudad=<ciudad>`, el **plan de hoy** del módulo de negocio. Requiere sesión (Estándar o Administrador). |
| **Variable de entorno** | `WeatherApi__Clave`. Se lee de la variable de entorno; nunca está en el código, el `Dockerfile`, el `docker-compose.yml`, la imagen ni el historial. Con Docker llega desde el `.env`, que no se versiona. |

El **plan de hoy** toma los hábitos del usuario programados para hoy, indica cuáles ya registró y
los cruza con el pronóstico del día en esa ciudad. Con eso dice si el día favorece hacerlos al aire
libre (probabilidad de lluvia menor al 50 % y máxima entre 10 y 33 °C) y qué se recomienda hacer
con los que faltan.

**Poner una clave real.** `.env.example` trae `WeatherApi__Clave=clave-de-ejemplo-de-weatherapi`.
Con ese valor la operación responde el rechazo controlado de la tabla de abajo y el resto del
proyecto funciona igual. Para obtener datos reales:

1. Crear una cuenta gratis en <https://www.weatherapi.com/signup.aspx> y copiar la «API Key» del
   panel.
2. Ponerla en el `.env`: `WeatherApi__Clave=<la clave>`.
3. Ejecutar `docker compose up -d`, que vuelve a crear la app con el valor nuevo
   (`docker compose restart` no relee el `.env`).

### Ejemplo real

Respuesta obtenida el 2026-11-09 con una clave real. El usuario tiene dos hábitos programados todos
los días y ya registró «Leer 20 minutos»:

```http
GET http://localhost:5003/api/habitos/hoy?ciudad=Santo Domingo
Authorization: Bearer <token>
```

```json
{
  "fecha": "2026-11-09",
  "ciudad": "Santo Domingo",
  "pais": "Dominican Republic",
  "pronostico": {
    "condicion": "Lluvia irregular en las cercanías",
    "temperaturaMaximaC": 30.1,
    "temperaturaMinimaC": 22.7,
    "probabilidadLluvia": 61
  },
  "favorableAlAireLibre": false,
  "recomendacion": "Probabilidad de lluvia del 61 %: planifique bajo techo su hábito pendiente de hoy.",
  "pendientes": 1,
  "habitos": [
    { "id": "92d70c85-3d31-445e-b95e-3f6f036e8d8c", "nombre": "Caminar 30 minutos", "registrado": false, "cumplido": null },
    { "id": "6d6cd2c8-2c13-4d78-977c-8d10db1e670b", "nombre": "Leer 20 minutos", "registrado": true, "cumplido": true }
  ]
}
```

Para obtenerla, la aplicación llamó a
`https://api.weatherapi.com/v1/forecast.json?key=<clave>&q=Santo Domingo&days=1&lang=es&aqi=no&alerts=no`
(la clave se omite aquí). De lo que respondió WeatherAPI usa estos campos:

```json
{
  "location": { "name": "Santo Domingo", "country": "Dominican Republic" },
  "forecast": {
    "forecastday": [
      {
        "date": "2026-11-09",
        "day": {
          "maxtemp_c": 30.1,
          "mintemp_c": 22.7,
          "daily_chance_of_rain": 61,
          "condition": { "text": "Lluvia irregular en las cercanías" }
        }
      }
    ]
  }
}
```

### Rechazos controlados

Si falta la clave o la API no está disponible, la operación responde un mensaje comprensible y
el resto del proyecto sigue funcionando (RD-07, RD-08). Ningún mensaje ni línea del log muestra
la clave.

| Caso | Cómo provocarlo | Respuesta |
|---|---|---|
| Clave de ejemplo o inválida | Dejar el valor de `.env.example` | `503` «El plan de hoy no está disponible: el servicio de clima rechazó la clave configurada en el servidor.» |
| Sin clave | Dejar `WeatherApi__Clave=` vacía en el `.env` y ejecutar `docker compose up -d` | `503` «El plan de hoy no está disponible: el servidor no tiene configurada la clave del servicio de clima.» |
| La API no responde (espera como máximo 5 s) | Desconectar el equipo de internet | `503` «El plan de hoy no está disponible: el servicio de clima no respondió. Intente de nuevo más tarde.» |
| Ciudad que WeatherAPI no encuentra | `?ciudad=Xyzqwvbn` | `400` «El servicio de clima no encontró la ciudad indicada.» |
| Sin `ciudad` | `GET /api/habitos/hoy` | `400` «Indique la ciudad, de hasta 100 caracteres (por ejemplo ?ciudad=Santo Domingo).» |
| Sin sesión | Sin `Authorization` | `401` |

En cualquiera de los tres `503`, `GET /api/habitos`, `GET /api/metas` y el resto de las
operaciones siguen respondiendo con normalidad.

## Variables de entorno

El repositorio no contiene cadenas de conexión ni credenciales: todo llega por variables de
entorno. Con Docker llegan desde el `.env` (copia de `.env.example`). Aquí se documenta el nombre
y el propósito de cada una, nunca un valor real.

| Variable | Obligatoria | Para qué sirve |
|---|---|---|
| `MSSQL_SA_PASSWORD` | Sí (con Docker) | Contraseña del usuario `sa` del servicio `sqlserver`: 8 caracteres o más, con mayúsculas, minúsculas y números o símbolos. La cadena de conexión de `.env.example` la reutiliza. |
| `ConnectionStrings__RastreadorHabitos` | Sí | Cadena de conexión a SQL Server. La base de datos se crea sola al arrancar. Sin esta variable la aplicación no arranca y lo indica en la consola. |
| `Jwt__Clave` | Sí (para la API) | Clave secreta, de 32 caracteres o más, con la que se firman las credenciales de sesión. Sin ella, o si es más corta, la API no arranca. El enviador de correos no la necesita. |
| `Documentos__Ruta` | Sí (para la API) | Carpeta donde se guardan los archivos de los documentos (por ejemplo `C:\RastreadorHabitos\documentos`). Se crea sola si no existe. Sin esta variable la API no arranca. En el contenedor apunta al volumen `documentos`. |
| `App__UrlBase` | No | URL pública de la aplicación, sin barra final, con la que se arman los enlaces de activación de los correos. Si no se configura, se usa `http://localhost:5003`, que es la dirección con la que arranca la aplicación. |
| `Smtp__Host` | Para enviar correos | Servidor SMTP (por ejemplo `smtp.gmail.com`). |
| `Smtp__Puerto` | Para enviar correos | Puerto del servidor SMTP (por ejemplo `587`). |
| `Smtp__Remitente` | Para enviar correos | Dirección que aparece como remitente. Con Gmail debe ser la misma cuenta. |
| `Smtp__Usuario` | Si el servidor pide autenticación | Usuario de la cuenta SMTP. |
| `Smtp__Contrasena` | Si el servidor pide autenticación | Contraseña de la cuenta SMTP (con Gmail, la contraseña de aplicación). |
| `Smtp__UsarSsl` | No (por defecto `true`) | Usa STARTTLS. Ponerla en `false` solo con servidores de prueba sin cifrado, como Mailpit o smtp4dev. |
| `WeatherApi__Clave` | No | Clave de la API externa de clima (ver [API externa](#api-externa)). Sin ella, o si no es válida, solo el plan de hoy se rechaza de forma controlada; el resto funciona. |
| `TZ` | No (con Docker, `America/Santo_Domingo`) | Zona horaria del contenedor. «Hoy», para los registros diarios y las metas, es la fecha local del servidor. |

Las variables `Smtp__*` solo las usa el enviador de correos (ver más abajo). La API funciona
sin ellas: los correos quedan pendientes en la cola hasta que se ejecute el enviador con un
servidor SMTP disponible.

Para generar un valor aleatorio para `Jwt__Clave` en PowerShell:

```powershell
[Convert]::ToBase64String((1..48 | ForEach-Object { Get-Random -Maximum 256 }))
```

Las dos opciones de abajo son solo para [ejecutar sin Docker](#ejecutar-sin-docker-alternativa).

### Opción A — PowerShell (para la ventana actual)

Reemplazar lo que está entre `< >`. Las variables duran mientras la ventana esté abierta, así
que la API y el enviador deben ejecutarse desde ventanas donde estén configuradas.

```powershell
$env:ConnectionStrings__RastreadorHabitos = "Server=<servidor\instancia>;Database=RastreadorHabitos;Trusted_Connection=True;TrustServerCertificate=True"
$env:Jwt__Clave = "<clave-aleatoria-de-32-caracteres-o-mas>"
$env:Documentos__Ruta = "<carpeta-de-documentos>"
$env:Smtp__Host = "smtp.gmail.com"
$env:Smtp__Puerto = "587"
$env:Smtp__Usuario = "<tu-correo@gmail.com>"
$env:Smtp__Contrasena = "<tu-contraseña-de-aplicación>"
$env:Smtp__Remitente = "<tu-correo@gmail.com>"
```

### Opción B — Visual Studio

Visual Studio no ve las variables de una ventana de PowerShell. Hay que guardarlas en el
usuario de Windows (una sola vez) y **cerrar y volver a abrir Visual Studio**:

```powershell
[Environment]::SetEnvironmentVariable('ConnectionStrings__RastreadorHabitos', 'Server=<servidor\instancia>;Database=RastreadorHabitos;Trusted_Connection=True;TrustServerCertificate=True', 'User')
[Environment]::SetEnvironmentVariable('Jwt__Clave', '<clave-aleatoria-de-32-caracteres-o-mas>', 'User')
[Environment]::SetEnvironmentVariable('Documentos__Ruta', '<carpeta-de-documentos>', 'User')
[Environment]::SetEnvironmentVariable('Smtp__Host', 'smtp.gmail.com', 'User')
[Environment]::SetEnvironmentVariable('Smtp__Puerto', '587', 'User')
[Environment]::SetEnvironmentVariable('Smtp__Usuario', '<tu-correo@gmail.com>', 'User')
[Environment]::SetEnvironmentVariable('Smtp__Contrasena', '<tu-contraseña-de-aplicación>', 'User')
[Environment]::SetEnvironmentVariable('Smtp__Remitente', '<tu-correo@gmail.com>', 'User')
```

No configurarlas en las propiedades de depuración de Visual Studio: se guardan en
`Properties/launchSettings.json`, que forma parte del repositorio.

## Ejecutar sin Docker (alternativa)

Solo para desarrollo: la forma de ejecutar el proyecto es la de [Contenedor](#contenedor). Con
las variables de entorno configuradas (opciones A o B de arriba):

```bash
dotnet run --project src/Api/RastreadorHabitos.Api
```

En Visual Studio: abrir `RastreadorHabitos.slnx`, elegir el perfil **`http`** y ejecutar.

- Al arrancar se aplican automáticamente las migraciones: no hace falta `dotnet ef`.
- La API queda en `http://localhost:5003`.
- Peticiones de ejemplo: `src/Api/RastreadorHabitos.Api/RastreadorHabitos.Api.http`.

## Enviar los correos pendientes (enviador de la cola)

Las operaciones que generan correos (registro, reenvío del enlace, recuperación de contraseña y
toda notificación) **no los envían**: los registran en la tabla `Notificaciones.CorreosEnCola` en
estado `Pendiente` y responden de inmediato, aunque el servidor SMTP no esté disponible
(RF-NOT-08).

Los envía un **comando independiente** (RF-NOT-09). Con Docker lo ejecuta solo el servicio
`enviador`, o a mano `docker compose exec app dotnet RastreadorHabitos.Api.dll enviar-correos`
(ver [Contenedor](#contenedor)). Sin Docker se ejecuta desde la raíz del
repositorio, en una ventana con las variables configuradas; puede ejecutarse mientras la API
está corriendo:

```bash
dotnet run --no-build --project src/Api/RastreadorHabitos.Api -- enviar-correos
```

(`--no-build` usa la compilación existente; si la API nunca se compiló, ejecutar antes
`dotnet build`.)

Cada ejecución hace **un intento** por cada correo `Pendiente`: marca como `Enviado` el que sale y
suma un intento fallido, con su último error, al que no. Un correo se intenta **como máximo 3
veces**; al tercer fallo queda `Fallido` y no se vuelve a intentar (ver
[Cola de correos](#cola-de-correos)). Termina mostrando un resumen:

| Salida | Significado | Código de salida |
|---|---|---|
| `Correos enviados: N. Con error en este intento: 0 (pasaron a Fallido: 0). Pendientes: 0.` | Se enviaron todos los pendientes (`N` = 0 si no había nada que enviar) | 0 |
| `Correos enviados: X. Con error en este intento: Y (pasaron a Fallido: Z). Pendientes: P.` y en la línea siguiente `Último error: <motivo>` | `Y` correos no salieron en este intento (servidor caído, destinatario inválido, rechazo del servidor); `Z` de ellos agotaron sus 3 intentos | 1 |
| `SMTP sin configurar (variables Smtp__*): N correo(s) siguen pendientes.` | Faltan las variables SMTP; no se consume ningún intento | 1 |
| `Otro procesador de la cola está en curso: no se envió nada. Pendientes: N.` | Otra ejecución (por ejemplo el servicio `enviador`) está procesando la cola | 0 |
| `No se pudo completar el comando: la base de datos no está disponible o no respondió. …` | SQL Server no responde (por ejemplo, `docker compose stop sqlserver`). Nunca se muestra la traza ni la cadena de conexión; vale también para `promover-administrador` | 1 |

Un correo con un destinatario vacío o inválido, o cualquier error del servidor de correo con un
correo, cuenta como un intento fallido de ESE correo: el procesador sigue con los demás y nunca
termina con una excepción.

**Ejecutarlo dos veces no duplica envíos (RF-NOT-12):** el enviador solo toma correos en
estado `Pendiente`, cada correo se marca `Enviado` inmediatamente después de salir y solo un
procesador trabaja a la vez.

Consultar la cola: como Administrador, `GET /api/correos` (ver
[Cola de correos](#cola-de-correos)), o con SQL:

```sql
SELECT Destinatario, Estado, Intentos, FechaCreacionUtc, FechaUltimoIntentoUtc, FechaEnvioUtc, UltimoError
FROM Notificaciones.CorreosEnCola ORDER BY FechaCreacionUtc;
```

## Crear el primer Administrador

Todo usuario nace con el rol Estándar (RF-CA-04). Para convertir en Administrador a un usuario
ya registrado, con Docker:

```bash
docker compose exec app dotnet RastreadorHabitos.Api.dll promover-administrador <correo>
```

Sin Docker se usa este comando, desde la raíz del repositorio y en una ventana con
`ConnectionStrings__RastreadorHabitos` configurada (no necesita `Jwt__Clave` ni las `Smtp__*`;
puede ejecutarse con la API corriendo):

```bash
dotnet run --no-build --project src/Api/RastreadorHabitos.Api -- promover-administrador <correo>
```

| Salida | Código de salida |
|---|---|
| `El usuario <correo> ahora es Administrador.` | 0 |
| `No existe un usuario registrado con ese correo.` | 1 |

El cambio se aplica de inmediato: una sesión ya abierta de ese usuario obtiene los permisos
de Administrador en su siguiente petición, sin volver a iniciar sesión. A partir de ahí, ese
Administrador puede cambiar el rol de los demás desde la API.

## Endpoints

| Método | Ruta | Cuerpo | Respuesta |
|---|---|---|---|
| `POST` | `/api/cuentas/registro` | `{ "email", "contrasena", "nombreCompleto" }` | `201` registrado · `400` dato inválido · `409` correo ya registrado |
| `GET` | `/api/cuentas/activar?token=…` | — | `200` cuenta activada · `400` enlace inválido, usado o vencido |
| `POST` | `/api/cuentas/reenviar-activacion` | `{ "email" }` | `200` siempre la misma respuesta · `400` correo vacío o mal formado |
| `POST` | `/api/sesion/iniciar` | `{ "email", "contrasena" }` | `200 { "token", "expiraUtc" }` · `401` credenciales incorrectas · `403` cuenta no activa o desactivada · `423` cuenta bloqueada |
| `GET` | `/api/sesion/usuario` | — (requiere sesión) | `200 { "id", "email", "nombreCompleto", "rol", "permisos": [ … ] }` · `401` sin sesión válida |
| `POST` | `/api/sesion/cerrar` | — (requiere sesión) | `200` sesión cerrada · `401` sin sesión válida |
| `GET` | `/api/usuarios` | — (Administrador) | `200` lista con `id`, `email`, `nombreCompleto`, `rol` y `estado` |
| `PUT` | `/api/usuarios/{id}/rol` | `{ "rol": "Administrador" \| "Estandar" }` (Administrador) | `200` rol actualizado · `400` rol inválido · `403` es el propio rol · `404` usuario inexistente |
| `POST` | `/api/usuarios/{id}/desactivar` | — (Administrador) | `200` desactivado y sus sesiones cerradas · `403` es uno mismo · `404` usuario inexistente |
| `POST` | `/api/usuarios/{id}/reactivar` | — (Administrador) | `200` reactivado · `404` usuario inexistente |
| `POST` | `/api/usuarios/{id}/restablecer-contrasena` | — (Administrador) | `200` contraseña anterior inutilizada, sesiones cerradas y código enviado por la cola · `404` usuario inexistente |
| `POST` | `/api/contrasena/recuperar` | `{ "email" }` | `200` siempre la misma respuesta · `400` correo vacío o mal formado |
| `POST` | `/api/contrasena/restablecer` | `{ "email", "codigo", "contrasenaNueva" }` | `200` contraseña cambiada y sesiones cerradas · `400` código inválido, usado o vencido, o contraseña que no cumple la política |
| `POST` | `/api/contrasena/cambiar` | `{ "contrasenaActual", "contrasenaNueva" }` (requiere sesión) | `200` contraseña cambiada y todas las sesiones cerradas · `400` contraseña actual incorrecta o nueva que no cumple la política |

El código de recuperación tiene 8 caracteres (por ejemplo `K7Q2-M9XP`), es de un solo uso,
vence a los 30 minutos y llega por la cola de correos (hay que ejecutar el enviador). Se
acepta con o sin guion y en minúsculas. Pedir un código nuevo invalida el anterior.

Quién puede invocar cada operación (Anónimo, Autenticado o Administrador) está declarado en
un único punto del código: `src/Api/RastreadorHabitos.Api/Autorizacion/ExigenciasDeRol.cs`
(RF-CA-05). Si una operación no figura en esa tabla, la API no arranca. Un usuario Estándar que
invoca una operación de Administrador recibe `403` «No tiene permiso para realizar esta
operación.», aunque construya la petición a mano (RF-CA-06, RD-06).

Las respuestas son JSON: `{ "mensaje": "…" }` en los éxitos y `{ "error": "…" }` en los
rechazos. Ningún error expone trazas ni detalles de la base de datos (RD-08).

Los endpoints que requieren sesión se llaman con el header
`Authorization: Bearer <token>`, usando el `token` que devuelve `/api/sesion/iniciar`. La
sesión dura 8 horas, salvo que se cierre antes.

## Cómo provocar cada criterio de aceptación — Registro y activación

En el orden de la sección 4 del enunciado. Las peticiones pueden hacerse con Postman, `curl`
o el archivo `.http`; las consultas SQL se ejecutan contra la base `RastreadorHabitos`.

**1. Registrarse con el propio correo (RF-CA-01, RF-CA-15, RF-NOT-08, RF-NOT-09).**
`POST /api/cuentas/registro` con un correo real y una contraseña válida (por ejemplo
`Habitos2026`) → `201`. Ejecutar el enviador → `Correos enviados: 1`. Llega el correo con el
enlace de activación, de un solo uso y con vencimiento de 24 horas. Mientras no se abra, el
usuario queda con `CorreoConfirmado = 0`:

```sql
SELECT Email, CorreoConfirmado, CuentaHabilitada FROM ControlAcceso.Usuarios;
```

**2. Intentar iniciar sesión antes de activar (RF-CA-15).** `POST /api/sesion/iniciar` con
el correo y la contraseña correctos → `403` «La cuenta no está activa. Revise su correo para
activarla.»

**3. Abrir el enlace recibido (RF-CA-16).** El enlace abre la página `/activar?token=…` del
frontend, que llama a `GET /api/cuentas/activar?token=…` (la misma operación puede llamarse
directo con el token del enlace) → «Cuenta activada. Ya puede iniciar sesión.» El
usuario pasa a `CorreoConfirmado = 1`. Iniciar sesión ahora → `200` con el `token`.

**4. Abrir el enlace por segunda vez (RF-CA-16).** → `400` «El enlace de activación no es
válido, ya fue usado o venció.» El estado no cambia.

**5. Registrar el mismo correo otra vez (RF-CA-01).** → `409` «Ya existe una cuenta
registrada con este correo.» También con mayúsculas o espacios alrededor.

**6. Contraseña de 5 caracteres y correo mal formado (RF-CA-14, RD-07).**
- Contraseña `abc12` → `400` «La contraseña debe tener al menos 8 caracteres e incluir letras y números.»
- Correo `correo-sin-arroba` → `400` «El correo no tiene un formato válido.»
- Correo vacío → `400` «El correo es obligatorio.»
- JSON mal formado o cuerpo vacío → `400` «La solicitud no tiene un formato válido.»

**7. Leer el almacenamiento (RF-CA-02, RD-05).** Registrar dos usuarios con la misma
contraseña. La contraseña no aparece y los dos valores almacenados (BCrypt, con sal propia)
son distintos. Los tokens de activación tampoco se guardan en claro, solo su hash SHA-256:

```sql
SELECT Email, PasswordHash FROM ControlAcceso.Usuarios;
SELECT UsuarioId, TokenHash, FechaExpiracionUtc, FechaUsoUtc, FechaRevocacionUtc FROM ControlAcceso.TokensUsuario;
```

**8. Apagar el servidor SMTP y ejecutar el enviador dos veces (RF-NOT-08, RF-NOT-12).**
1. Con un servidor SMTP inalcanzable (por ejemplo `Smtp__Host` o `Smtp__Puerto` apuntando a
   algo que no responde) o sin las variables `Smtp__*`, registrar un usuario → `201`
   igualmente, y el correo queda `Pendiente`.
2. Ejecutar el enviador → informa que no pudo enviar; el correo sigue `Pendiente`.
3. Con el servidor SMTP disponible, ejecutar el enviador → `Correos enviados: 1`.
4. Ejecutarlo otra vez → `Correos enviados: 0`. El correo llega una sola vez y su
   `FechaEnvioUtc` no cambia.

**9. Reiniciar la aplicación (RD-09).** Detener y volver a arrancar la API: los usuarios
siguen en `ControlAcceso.Usuarios`.

**10. Credenciales fuera del repositorio (RD-10, RF-NOT-13).** `git ls-files` y
`git log -p` no contienen cadenas de conexión ni credenciales SMTP.

**Además:**

- **Enlace vencido (RF-CA-16).** Registrar otro usuario, vencer su enlace con la consulta de
  abajo y abrirlo → `400`; el usuario sigue sin confirmar.

  ```sql
  UPDATE t SET FechaExpiracionUtc = DATEADD(DAY, -1, SYSUTCDATETIME())
  FROM ControlAcceso.TokensUsuario t JOIN ControlAcceso.Usuarios u ON u.Id = t.UsuarioId
  WHERE u.Email = '<correo-del-usuario>';
  ```

- **Reenvío del enlace (RF-CA-17).** `POST /api/cuentas/reenviar-activacion` con un correo
  registrado pendiente, con uno inexistente y con uno ya activado: las tres respuestas son
  idénticas (`200`, mismo mensaje). Solo el pendiente genera un correo nuevo (ejecutar el
  enviador), y el enlace anterior deja de servir.

## Cómo provocar cada criterio de aceptación — Sesión

En el orden de la sección 4 del enunciado. Se necesita un usuario ya activado (ver
Registro y activación).

**1. Contraseña incorrecta y correo inexistente (RF-CA-03).** `POST /api/sesion/iniciar` con
el correo del usuario y una contraseña incorrecta, y después con un correo que no existe: las
dos respuestas son idénticas, `401` «Correo o contraseña incorrectos.», sin revelar cuál de
los dos datos falló. Con los datos correctos → `200` con `token` y `expiraUtc`.

**2. Fallar cinco veces seguidas y luego usar la contraseña correcta (RF-CA-19).** Cinco
intentos con contraseña incorrecta → `401` cada uno. El sexto, **con la contraseña
correcta** → `423` «La cuenta está bloqueada temporalmente por intentos fallidos. Intente de
nuevo en 15 minutos.» El bloqueo dura 15 minutos:

```sql
SELECT Email, IntentosFallidosConsecutivos, BloqueadoHastaUtc FROM ControlAcceso.Usuarios;
```

Un inicio de sesión correcto pone el contador en cero: con 1 a 4 fallos seguidos de un
inicio de sesión correcto, `IntentosFallidosConsecutivos` vuelve a `0`. Para no esperar los
15 minutos al probar, se puede desbloquear con
`UPDATE ControlAcceso.Usuarios SET BloqueadoHastaUtc = NULL WHERE Email = '<correo>';`.

**3. Consulta del usuario autenticado (RF-CA-07).** `GET /api/sesion/usuario`:
- con `Authorization: Bearer <token>` → `200` con el id, el correo, el nombre, el rol y los permisos aplicados (por ejemplo
  `["LIMITE_HABITOS_AMPLIADO"]`);
- sin el header, o con un token inventado o modificado → `401` «Se requiere una sesión válida.»

**4. Cerrar sesión y volver a usar la credencial cerrada (RF-CA-18).**
`POST /api/sesion/cerrar` con `Authorization: Bearer <token>` → `200` «Sesión cerrada.»
Usar ese mismo token después (en `GET /api/sesion/usuario` o al cerrar otra vez) → `401`.
Las demás sesiones del usuario siguen abiertas.

## Cómo provocar cada criterio de aceptación — Roles y administración

En el orden de la sección 4 del enunciado. Se necesitan dos usuarios activados: uno que se
convierte en Administrador con el comando `promover-administrador` (ver arriba) y otro que se
queda como Estándar. Cada uno inicia sesión y usa su `token`; los `id` salen del listado.

**0. Dos roles, un rol por usuario (RF-CA-04).** Todo usuario nace Estándar y tiene
exactamente un rol (`ControlAcceso.Usuarios.RolId`, obligatorio):

```sql
SELECT u.Email, r.Nombre AS Rol FROM ControlAcceso.Usuarios u JOIN ControlAcceso.Roles r ON r.Id = u.RolId;
```

**1. Con sesión de Estándar, invocar una operación de Administrador construyendo la petición a
mano (RF-CA-06, RD-06).** `GET /api/usuarios` (o cualquier `/api/usuarios/...`) con el token
del Estándar → `403` «No tiene permiso para realizar esta operación.» Sin token → `401`.

**2. Intentar cambiar el propio rol (RF-CA-08).** Con el token del Estándar,
`PUT /api/usuarios/{su-id}/rol` con `{ "rol": "Administrador" }` → `403`. Un Estándar no puede
cambiar ningún rol, ni el propio.

**3. Como Administrador, listar usuarios (RF-CA-21).** `GET /api/usuarios` → `200` con cada
usuario, su rol y su estado (`Activo`, `Pendiente de activación` o `Desactivado`). El listado
nunca incluye hashes ni tokens.

**4. Como Administrador, cambiar un rol (RF-CA-08).** `PUT /api/usuarios/{id}/rol` con
`{ "rol": "Administrador" }` → `200`. Ese usuario tiene los permisos nuevos en su siguiente
petición, sin volver a iniciar sesión; si se le devuelve a `Estandar`, los pierde igual de
rápido. Un Administrador que intenta cambiar su propio rol → `403` «Un Administrador no puede
cambiar su propio rol.»

**5. Como Administrador, desactivar un usuario con sesión abierta y probar esa sesión
(RF-CA-20).** Con el Estándar con sesión iniciada, `POST /api/usuarios/{id}/desactivar` →
`200`. El token que tenía abierto → `401` en su siguiente petición, e iniciar sesión de nuevo
→ `403` «La cuenta está desactivada.» `POST /api/usuarios/{id}/reactivar` → `200`: puede
volver a iniciar sesión, pero sus credenciales anteriores siguen sin servir.

**6. Intentar desactivarse a sí mismo (RF-CA-20).** `POST /api/usuarios/{su-propio-id}/desactivar`
con el token del Administrador → `403` «Un Administrador no puede desactivarse a sí mismo.»

## Cómo provocar cada criterio de aceptación — Contraseñas

En el orden de la sección 4 del enunciado. Se necesita un usuario activado; los códigos llegan
por la cola, así que después de cada solicitud hay que ejecutar el enviador.

**1. Pedir recuperación con un correo inexistente y con uno existente (RF-CA-09).**
`POST /api/contrasena/recuperar` con los dos correos: las dos respuestas son idénticas
(`200`, mismo mensaje). Solo el existente recibe un correo. Un correo mal formado → `400`.

**2. Usar el código, volver a usarlo (RF-CA-10, RF-CA-11).** Antes, iniciar sesión con la
contraseña actual y guardar ese `token` (credencial emitida antes del cambio).
`POST /api/contrasena/restablecer` con el correo, el código recibido y una contraseña nueva
→ `200`. Repetir con el mismo código → `400` «El código no es válido, ya fue usado o venció.»,
y la contraseña no cambia. Un código vencido también se rechaza:

```sql
UPDATE t SET FechaExpiracionUtc = DATEADD(MINUTE, -1, SYSUTCDATETIME())
FROM ControlAcceso.TokensUsuario t JOIN ControlAcceso.Usuarios u ON u.Id = t.UsuarioId
WHERE u.Email = '<correo>' AND t.Tipo = 'RecuperacionContrasena';
```

**3. Iniciar sesión con la contraseña vieja y con la nueva (RF-CA-11).** La vieja → `401`;
la nueva → `200`.

**4. Probar una credencial emitida antes del cambio (RF-CA-12).** El `token` guardado en el
paso 2 → `401` en `GET /api/sesion/usuario`. Todas las sesiones abiertas antes del cambio
quedaron cerradas:

```sql
SELECT FechaInicioUtc, FechaCierreUtc FROM ControlAcceso.SesionesUsuario s
JOIN ControlAcceso.Usuarios u ON u.Id = s.UsuarioId WHERE u.Email = '<correo>';
```

**5. Forzar el restablecimiento de un usuario como Administrador (RF-CA-13).**
`POST /api/usuarios/{id}/restablecer-contrasena` con el token de un Administrador → `200`. La
contraseña anterior del usuario deja de servir (`401`), sus sesiones abiertas se cierran y
recibe por la cola un correo con el código para definir una nueva (usarlo como en el paso 2).
Con el token de un Estándar → `403`.

**6. Cambiar la contraseña con sesión indicando una actual incorrecta (RF-CA-22).**
`POST /api/contrasena/cambiar` con `Authorization: Bearer <token>`:
- contraseña actual incorrecta → `400` «La contraseña actual es incorrecta.»;
- contraseña nueva que no cumple la política → `400` (RF-CA-14);
- datos correctos → `200`: todas las sesiones, incluida la que hizo el cambio, dejan de ser
  válidas (RF-CA-12), y hay que iniciar sesión con la contraseña nueva.

## Gestión de permisos — Asignación 2

Un usuario pide un permiso con una **solicitud**, que un Administrador resuelve. Se pueden pedir
dos permisos:

- `Administrador`: al aplicarse, Control de acceso le cambia el rol al solicitante, que puede
  ejecutar las operaciones reservadas a ese rol.
- `LIMITE_HABITOS_AMPLIADO`: al aplicarse, Control de acceso guarda el permiso del solicitante
  (tabla `ControlAcceso.PermisosUsuario`), que puede tener hasta 20 hábitos en lugar de 10 (ver
  [Módulo de negocio](#módulo-de-negocio--práctica-3)).

Los ejemplos de esta sección usan `Administrador`; los mismos pasos valen con
`LIMITE_HABITOS_AMPLIADO`.

**Arranque de la pieza.** No necesita nada aparte: se ejecuta la API como se indica en
[Contenedor](#contenedor), con el mismo `.env`. Al arrancar se crea
la tabla `GestionPermisos.SolicitudesPermiso`. Quién puede invocar cada operación está en la
misma tabla única de la Práctica 1, `Autorizacion/ExigenciasDeRol.cs`, y se verifica en el
servidor (RD-06).

### Endpoints

Todos requieren el header `Authorization: Bearer <token>` (el `token` de `/api/sesion/iniciar`).

| Método | Ruta | Cuerpo | Quién | Respuesta |
|---|---|---|---|---|
| `POST` | `/api/solicitudes-permiso` | `{ "permiso": "Administrador" }` o `{ "permiso": "LIMITE_HABITOS_AMPLIADO" }` | Cualquier usuario con sesión | `201` la solicitud creada, con `estado: "Pendiente"` · `400` permiso vacío o inválido |
| `GET` | `/api/solicitudes-permiso/pendientes` | — | Cualquier usuario con sesión | `200` lista de las solicitudes `Pendiente`: un Administrador recibe las de todos los usuarios; un Estándar, solo las suyas |
| `POST` | `/api/solicitudes-permiso/{id}/aprobar` | — | Administrador | `200` la solicitud con `estado: "Aplicada"`, `resueltaPorId` y `fechaResolucionUtc` · `403` Estándar, o es su propia solicitud · `404` no existe · `409` transición no permitida, o ya la resolvió otra operación al mismo tiempo |
| `POST` | `/api/solicitudes-permiso/{id}/rechazar` | `{ "motivo": "…" }` | Administrador | `200` la solicitud con `estado: "Rechazada"` y `motivoRechazo` · `400` sin motivo · `403` Estándar, o es su propia solicitud · `404` no existe · `409` transición no permitida, o ya la resolvió otra operación al mismo tiempo |

Las transiciones válidas son **Pendiente → Aprobada → Aplicada** y **Pendiente → Rechazada**, y
están declaradas en un solo lugar del código (RD-04):

| Qué localizar | Dónde |
|---|---|
| Los estados | `src/Core/RastreadorHabitos.Core.GestionPermisos/Entities/EstadoSolicitud.cs` |
| La tabla de transiciones permitidas | `src/Core/RastreadorHabitos.Core.GestionPermisos/Reglas/TransicionesSolicitud.cs` |
| Dónde cambia el estado: `Aprobar`, que solo aprueba una solicitud Pendiente (condición explícita), y `CambiarEstado`, que resuelve contra la tabla `MarcarAplicada` y `Rechazar` | `src/Core/RastreadorHabitos.Core.GestionPermisos/Entities/SolicitudPermiso.cs` |
| La consulta de pendientes según quién consulta (RF-GP-02) | `src/Core/RastreadorHabitos.Core.GestionPermisos/Services/SolicitudesPermisoService.cs`, `ListarPendientesAsync` |

Aprobar hace las dos transiciones en la misma operación: Pendiente → Aprobada, le pide a Control
de acceso que aplique el permiso (cambia el rol del solicitante a Administrador, o guarda el
permiso `LIMITE_HABITOS_AMPLIADO`) y Aprobada → Aplicada. Si la aplicación falla, no se guarda nada y la solicitud sigue Pendiente.

Dos resoluciones simultáneas de la misma solicitud (dos aprobaciones, o aprobar y rechazar a
la vez) nunca pasan las dos: el estado es token de concurrencia y aprobar retiene la solicitud
en una transacción mientras aplica el permiso. La que llega segunda recibe `409` «La solicitud
ya fue resuelta por otra operación.» y no cambia nada (RF-GP-06).

Cada solicitud se devuelve como
`{ "id", "solicitanteId", "permiso", "estado", "fechaCreacionUtc", "resueltaPorId", "fechaResolucionUtc", "motivoRechazo" }`.

### Preparación

Se necesitan usuarios activados (ver [Registro y activación](#cómo-provocar-cada-criterio-de-aceptación--registro-y-activación)):

- **A**: Administrador, convertido con el comando `promover-administrador` (ver
  [Crear el primer Administrador](#crear-el-primer-administrador)).
- **E1**: Estándar.
- **E2**: Estándar (para la consulta de RF-GP-02 y el rechazo).

Cada uno inicia sesión con `POST /api/sesion/iniciar` y usa su `token`. El `id` de cada
usuario sale de `GET /api/usuarios` con el token de A.

Para ver lo guardado:

```sql
SELECT Id, SolicitanteId, Permiso, Estado, FechaCreacionUtc, ResueltaPorId, FechaResolucionUtc, MotivoRechazo
FROM GestionPermisos.SolicitudesPermiso ORDER BY FechaCreacionUtc;
```

### Cómo provocar cada criterio de aceptación — Gestión de permisos

**RF-GP-01 — Un Estándar crea una solicitud; nace Pendiente.** Con el token de E1,
`POST /api/solicitudes-permiso` con `{ "permiso": "Administrador" }` → `201` con
`"estado": "Pendiente"` y `"solicitanteId"` igual al id de E1. Guardar su `id` como **S1**.

**RF-GP-02 — Un Administrador consulta las pendientes; un Estándar no ve las de otros.** Con el
token de E2, crear otra solicitud (`POST /api/solicitudes-permiso`, `{ "permiso": "Administrador" }`)
y guardar su `id` como **S2** (se usa en RF-GP-04). Después,
`GET /api/solicitudes-permiso/pendientes`:
- con el token de A → `200`; la lista incluye S1 y S2;
- con el token de E1 → `200`; la lista incluye S1 y **no** S2: un Estándar solo ve las suyas;
- con el token de E2 → `200`; la lista incluye S2 y no S1;
- sin token → `401` «Se requiere una sesión válida.»

Ninguna ruta recibe el id de un solicitante: el servidor decide qué devolver según el usuario de la
sesión y su rol vigente, así que un Estándar no tiene forma de pedir las solicitudes de otros.

**RD-07 — Entrada inválida, rechazo controlado.** `POST /api/solicitudes-permiso`:
- `{ "permiso": "" }`, `{}` o `{ "permiso": "SuperUsuario" }` → `400` «El permiso solicitado
  debe ser Administrador o LIMITE_HABITOS_AMPLIADO.»
- JSON mal formado o cuerpo vacío → `400` «La solicitud no tiene un formato válido.»

Ninguna respuesta expone trazas ni detalles de la base de datos.

**RF-GP-04 — Rechazar indicando el motivo; sin motivo no se completa.** Con el token de A y la
solicitud S2 de E2 (creada en RF-GP-02):
- `POST /api/solicitudes-permiso/S2/rechazar` con `{}`, `{ "motivo": "" }` o `{ "motivo": "   " }` → `400`
  «El motivo del rechazo es obligatorio.» S2 sigue `Pendiente` (consulta SQL de arriba).
- `POST /api/solicitudes-permiso/S2/rechazar` con
  `{ "motivo": "No necesita administrar usuarios." }` → `200` con `"estado": "Rechazada"`, el
  `motivoRechazo` escrito, y `resueltaPorId` y `fechaResolucionUtc` de A.

**RF-GP-03 — Aprobar; queda registrado quién aprobó y cuándo.** Con el token de A,
`POST /api/solicitudes-permiso/S1/aprobar` → `200` con `"resueltaPorId"` igual al id de A y
`"fechaResolucionUtc"` con la fecha y hora (UTC) de la aprobación. En la base quedan las
columnas `ResueltaPorId` y `FechaResolucionUtc`.

**RF-GP-05 — Al aprobar, el permiso se aplica solo.** Hacer en este orden, alrededor del paso
anterior:
1. **Antes** de aprobar S1, con el token de E1, `GET /api/usuarios` (operación de
   Administrador) → `403`.
2. Aprobar S1 como en RF-GP-03 → `200` con `"estado": "Aplicada"`: ya no queda en Aprobada.
3. **Después**, con el **mismo token** de E1, sin cerrar ni volver a iniciar sesión,
   `GET /api/usuarios` → `200`. E1 ya puede ejecutar lo que pidió; su rol en
   `GET /api/sesion/usuario` es `Administrador`. No hubo ninguna intervención manual.

**RF-GP-06 — Solo las transiciones de la tabla.** Con el token de A:
- **Aprobar dos veces la misma solicitud:** `POST /api/solicitudes-permiso/S1/aprobar` otra
  vez → `409` «La solicitud está en estado Aplicada y no puede pasar a Aprobada.» S1 sigue
  `Aplicada` y su `ResueltaPorId` no cambia (consulta SQL).
- **De Rechazada a Aplicada:** `POST /api/solicitudes-permiso/S2/aprobar` (S2 está Rechazada;
  aprobarla es el único camino hacia Aplicada) → `409` «La solicitud está en estado Rechazada y
  no puede pasar a Aprobada.» S2 sigue `Rechazada` y E2 sigue siendo Estándar.
- Rechazar una solicitud ya resuelta, por ejemplo `POST /api/solicitudes-permiso/S1/rechazar`
  con un motivo → `409`.

**RF-GP-07 — Nadie resuelve su propia solicitud.** Con el token de A, crear una solicitud
propia (`POST /api/solicitudes-permiso`, `{ "permiso": "Administrador" }`) y guardar su `id`
como **S3**. Después, con el mismo token de A:
- `POST /api/solicitudes-permiso/S3/aprobar` → `403` «Nadie puede resolver su propia solicitud.»
- `POST /api/solicitudes-permiso/S3/rechazar` con `{ "motivo": "propia" }` → `403`, el mismo
  mensaje.

S3 sigue `Pendiente`. Lo mismo vale para cualquier Administrador, incluido E1 tras RF-GP-05.

**RD-06 — Autorización en el servidor.** Con el token de E2 (Estándar), construir a mano
`POST /api/solicitudes-permiso/S3/aprobar` → `403` «No tiene permiso para realizar esta
operación.»

**RD-09 — Las solicitudes sobreviven a reiniciar la aplicación.** Detener la API (`Ctrl+C`) y
volver a arrancarla. Iniciar sesión otra vez como A (la clave `Jwt__Clave` puede haber
cambiado) y:
- `GET /api/solicitudes-permiso/pendientes` → S3 sigue ahí, en `Pendiente`;
- la consulta SQL muestra S1 `Aplicada`, S2 `Rechazada` con su motivo y S3 `Pendiente`;
- `POST /api/solicitudes-permiso/S1/aprobar` → `409`: el estado guardado se respeta.

## Módulo de negocio — Práctica 3

El módulo **Rastreador de hábitos** tiene dos partes: **Hábitos** (el usuario define sus hábitos
y registra cada día si los cumplió) y **Metas** (agrupa hábitos y se logra al sumar un objetivo
de cumplimientos). La entidad central es la **Meta**, con su máquina de estados.

**Arranque.** No necesita nada aparte: se ejecuta la API como se indica en
[Contenedor](#contenedor), con el mismo `.env`. Al arrancar se crean
las tablas de los esquemas `Habitos` (`Habitos`, `HabitosDias`, `RegistrosDiarios`) y `Metas`
(`Metas`, `MetasHabitos`), y la tabla `ControlAcceso.PermisosUsuario`.

### Protección por Control de acceso (RF-NEG-06, RD-06)

Todas las operaciones del negocio exigen una sesión válida y uno de los dos roles del sistema
(exigencia `EstandarOAdministrador`), verificado en cada petición contra el rol vigente en la
base. Está declarado en la misma tabla única de la Práctica 1,
`src/Api/RastreadorHabitos.Api/Autorizacion/ExigenciasDeRol.cs` (entradas `Habitos.*` y
`Metas.*`). Cada usuario trabaja solo con sus propios hábitos y metas: los de otro usuario
responden `404`, como si no existieran.

- Sin el header `Authorization`, o con un token inventado, cerrado o vencido → `401` «Se
  requiere una sesión válida.» Vale para cualquier ruta de esta sección, por ejemplo
  `GET /api/habitos` o `POST /api/metas`.

### Endpoints

Todos requieren `Authorization: Bearer <token>`. Las fechas van en formato `AAAA-MM-DD`. Los días
de la semana son números: `1` = lunes … `7` = domingo.

| # | Funcionalidad | Método y ruta | Cuerpo | Respuesta |
|---|---|---|---|---|
| F1 | Crear un hábito | `POST /api/habitos` | `{ "nombre", "descripcion" (opcional), "dias": [1, …, 7] }` | `201` el hábito · `400` dato inválido · `403` límite de hábitos alcanzado |
| F2 | Listar mis hábitos | `GET /api/habitos` | — | `200` lista con `id`, `nombre`, `descripcion`, `dias`, `fechaCreacionUtc`, `archivado`, `fechaArchivadoUtc` (`null` si está activo), `rachaActual`, `mejorRacha`, `programadoHoy` y `cumplidoHoy` (`null` si hoy no se registró) |
| F3 | Registrar el cumplimiento de hoy | `POST /api/habitos/{id}/registros` | `{ "cumplido": true \| false }` | `200 { "habitoId", "fecha", "cumplido" }` · `400` sin `cumplido` · `404` hábito inexistente o de otro usuario · `409` hoy no es un día programado |
| F3b | Consultar el historial y las rachas de un hábito (solo lectura) | `GET /api/habitos/{id}/registros?desde=&hasta=` | — | `200 { "habitoId", "desde", "hasta", "rachaActual", "mejorRacha", "registros": [ { "habitoId", "fecha", "cumplido" } ] }`; sin fechas, los últimos 30 días hasta hoy · `400` fecha mal formada, rango invertido o de más de 366 días · `404` hábito inexistente o de otro usuario |
| F4 | Crear una meta | `POST /api/metas` | `{ "nombre", "objetivoCumplimientos", "fechaLimite", "habitoIds": [ … ] }` | `201` la meta, en `Pendiente` · `400` dato inválido |
| F5 | Consultar mis metas | `GET /api/metas` y `GET /api/metas/{id}` | — | `200` la meta (o la lista) con su `avance` y su `estado` al día · `404` meta inexistente o de otro usuario |
| F6 | Completar una meta | `POST /api/metas/{id}/completar` | — | `200` la meta en `Completada` · `404` · `409` transición no permitida o condición no cumplida |
| F7 | Reactivar una meta Fallida | `POST /api/metas/{id}/reactivar` | `{ "nuevaFechaLimite" }` | `200` la meta en `EnProgreso` con la fecha nueva · `400` sin fecha · `404` · `409` transición no permitida o condición no cumplida |
| F8 | Editar un hábito | `PUT /api/habitos/{id}` | `{ "nombre", "descripcion" (opcional), "dias": [1, …, 7] }` (reemplaza los tres) | `200` el hábito · `400` dato inválido · `404` hábito inexistente o de otro usuario |
| F9 | Archivar y restaurar un hábito | `POST /api/habitos/{id}/archivar` y `POST /api/habitos/{id}/restaurar` | — | `200` el hábito con `archivado` en `true` o `false` · `403` al restaurar con el límite de hábitos lleno · `404` · `409` ya estaba archivado, o no lo estaba |
| F10 | Eliminar un hábito | `DELETE /api/habitos/{id}` | — | `204` · `404` hábito inexistente o de otro usuario |
| F11 | Eliminar una meta | `DELETE /api/metas/{id}` | — | `204` · `404` meta inexistente o de otro usuario |
| — | Plan de hoy (Práctica 4, usa la [API externa](#api-externa)) | `GET /api/habitos/hoy?ciudad=<ciudad>` | — | `200` el plan, sin los hábitos archivados · `400` sin ciudad o ciudad no encontrada · `503` servicio de clima no disponible |

Cada meta se devuelve como
`{ "id", "nombre", "objetivoCumplimientos", "avance", "fechaInicio", "fechaLimite", "estado", "habitoIds", "fechaCreacionUtc" }`.
El **avance** es la cantidad de días cumplidos (registros con `cumplido: true`) de los hábitos de
la meta entre `fechaInicio` (el día en que se creó) y `fechaLimite`.

«Hoy» es la fecha local del servidor. La fecha del registro diario la asigna el servidor; no se
puede registrar otro día.

### Preparación

Se necesitan dos usuarios activados (ver
[Registro y activación](#cómo-provocar-cada-criterio-de-aceptación--registro-y-activación)):

- **E**: Estándar.
- **A**: Administrador, convertido con el comando `promover-administrador` (ver
  [Crear el primer Administrador](#crear-el-primer-administrador)).

Cada uno inicia sesión con `POST /api/sesion/iniciar` y usa su `token`. Para ver lo guardado:

```sql
SELECT Id, UsuarioId, Nombre, FechaCreacionUtc FROM Habitos.Habitos ORDER BY FechaCreacionUtc;
SELECT HabitoId, Fecha, Cumplido FROM Habitos.RegistrosDiarios;
SELECT Id, UsuarioId, Nombre, ObjetivoCumplimientos, FechaInicio, FechaLimite, Estado FROM Metas.Metas;
SELECT UsuarioId, Codigo, FechaConcesionUtc FROM ControlAcceso.PermisosUsuario;
```

### Cómo provocar cada funcionalidad

Todas con el token de E, salvo que se diga otra cosa. Cada una se puede probar por separado: F1
y F4 crean lo que necesitan las demás.

**F1 — Crear un hábito.** `POST /api/habitos` con
`{ "nombre": "Leer 20 minutos", "dias": [1, 2, 3, 4, 5, 6, 7] }` → `201` con su `id` (guardarlo
como **H1**). Entrada inválida, rechazo controlado (RD-07):
- sin `nombre`, vacío o de más de 100 caracteres → `400` «El nombre es obligatorio y tiene como
  máximo 100 caracteres.»
- sin `dias`, `[]` o con un día fuera de 1 a 7 (por ejemplo `[8]`) → `400` «Indique al menos un
  día de la semana, del 1 (lunes) al 7 (domingo).»
- `"dias": "lunes"`, JSON mal formado o cuerpo vacío → `400` «La solicitud no tiene un formato
  válido.»

**F2 — Listar mis hábitos.** `GET /api/habitos` → `200` con H1 y sus días. Con el token de A →
`200 []`: no ve los hábitos de E.

**F3 — Registrar el cumplimiento de hoy.** `POST /api/habitos/H1/registros` con
`{ "cumplido": true }` → `200` con la `fecha` de hoy. Repetirlo con `{ "cumplido": false }` →
`200`: corrige el registro de hoy, no crea otro. Además:
- `{}` → `400` «Indique si cumplió el hábito (cumplido: true o false).»
- un hábito cuyo único día programado no sea hoy (por ejemplo, si hoy es domingo, crearlo con
  `"dias": [1]`) → `409` «Hoy no es un día programado para este hábito.»
- con el token de A sobre H1, o con un id inexistente → `404` «No existe un hábito con ese id.»

Dejar H1 con `{ "cumplido": true }` para F5.

**F4 — Crear una meta.** Antes, crear otro hábito **H2** (F1). `POST /api/metas` con
`{ "nombre": "Leer 2 veces", "objetivoCumplimientos": 2, "fechaLimite": "<dentro de 10 días>", "habitoIds": ["H2"] }`
→ `201` con `"estado": "Pendiente"` y `"avance": 0`. Guardar su `id` como **M1**. Entrada inválida
→ `400`:
- `objetivoCumplimientos` ausente, `0` o negativo → «El objetivo de cumplimientos es obligatorio
  y debe ser 1 o más.»
- `fechaLimite` ausente o anterior a hoy → «La fecha límite es obligatoria (AAAA-MM-DD) y no puede
  ser anterior a hoy.»; con otro formato (`"30/11/2026"`) → «La solicitud no tiene un formato
  válido.»
- `habitoIds` vacío → «Indique al menos un hábito para la meta.»; con un id que no es de E →
  «Alguno de los hábitos indicados no existe.»

**F5 — Consultar mis metas.** `GET /api/metas/M1` → `200`, `Pendiente`, `avance: 0`. Registrar el
cumplimiento de H2 (F3) y consultar otra vez → `200`, `"estado": "EnProgreso"`, `"avance": 1`: el
sistema aplicó la transición Pendiente → En progreso al consultar. `GET /api/metas` → `200` con
todas las metas de E. Con el token de A, `GET /api/metas/M1` → `404`.

**F6 — Completar una meta.** Ver las transiciones 2 y prohibidas 1 y 4 de abajo.

**F7 — Reactivar una meta Fallida.** Ver la transición 5 y la prohibida 4 de abajo.

**F8 — Editar un hábito.** `PUT /api/habitos/H1` con
`{ "nombre": "Leer 30 minutos", "descripcion": "Antes de dormir", "dias": [1, 3, 5] }` → `200` con
los datos nuevos; `GET /api/habitos` los muestra. Los mismos rechazos de F1 (`400`): `nombre`
ausente, `""` o `"   "`, `dias` vacío o con un día fuera de 1 a 7. Con el token de A sobre H1 → `404`
y H1 no cambia.

**F9 — Archivar y restaurar un hábito.** Archivar conserva el historial y las rachas, no cuenta para
el límite de 10 (o 20) hábitos, no se puede registrar y no aparece en el plan de hoy (reglas 2 y 3 de
`docs/diseno-componentes-detalle.md`).
- `POST /api/habitos/H1/archivar` → `200` con `"archivado": true` y `fechaArchivadoUtc`. Repetirlo →
  `409` «El hábito ya está archivado.»
- Registrar H1 (F3) → `409` «El hábito está archivado. Restáurelo para registrar su cumplimiento.»
- Su `rachaActual` queda como estaba el día en que se archivó, aunque pasen días sin registrar.
- Con 10 hábitos activos, archivar uno deja crear otro (F1 → `201`). Restaurar con 10 activos →
  `403` «Alcanzó el límite de 10 hábitos…» y sigue archivado.
- `POST /api/habitos/H1/restaurar` → `200` con `"archivado": false`. Repetirlo → `409` «El hábito
  no está archivado.»
- En el reporte de [cumplimiento semanal](#reportes), los días posteriores al archivo no cuentan como
  programados.

**F10 — Eliminar un hábito.** `DELETE /api/habitos/H2` → `204`. El hábito, sus días y sus registros
diarios se borran de la base (`SELECT … FROM Habitos.RegistrosDiarios WHERE HabitoId = 'H2'` no
devuelve filas). Las metas que lo incluían descartan el vínculo al consultarlas: `GET /api/metas/M1`
ya no lo trae en `habitoIds` y su `avance` deja de contar esos registros. Con el token de A → `404`.

**F11 — Eliminar una meta.** `DELETE /api/metas/M1` → `204`, en cualquier estado (incluido
`Completada`): no es una transición de la máquina de estados, la meta deja de existir. Sus hábitos y
sus registros no cambian. Después, `GET /api/metas/M1` → `404`. Con el token de A → `404`.

### Máquina de estados de la Meta

Estados, transiciones permitidas (con quién la ejecuta y su condición), prohibidas y estado
terminal: [`docs/maquina-de-estados.md`](docs/maquina-de-estados.md).

| Qué localizar | Dónde |
|---|---|
| Los estados, declarados en un solo lugar (RF-NEG-03) | `src/Negocio/RastreadorHabitos.Modulo.Metas/Entities/EstadoMeta.cs` |
| La tabla de transiciones permitidas con quién la ejecuta y su condición, las prohibidas explícitas y el único punto que resuelve cada transición (RD-04, RF-NEG-04, RF-NEG-05) | `src/Negocio/RastreadorHabitos.Modulo.Metas/Reglas/TransicionesMeta.cs` |
| La entidad: solo cambia de estado por `CambiarEstado` | `src/Negocio/RastreadorHabitos.Modulo.Metas/Entities/Meta.cs` |

Cómo provocar cada fila de la tabla con la API. Para el vencimiento de la fecha límite no hace
falta esperar: se adelanta con SQL.

```sql
UPDATE Metas.Metas SET FechaLimite = DATEADD(DAY, -1, CAST(GETDATE() AS date)) WHERE Id = '<id de la meta>';
```

**Permitidas:**

1. **Pendiente → En progreso** (sistema, al menos un cumplimiento): F5 sobre M1.
2. **En progreso → Completada** (dueño, avance ≥ objetivo): `POST /api/metas/M1/completar` con
   avance 1 de 2 → `409` «El avance todavía no alcanza el objetivo de la meta.», y M1 sigue
   `EnProgreso`. Crear **M2** con `objetivoCumplimientos: 1` y `habitoIds: ["H1"]` (H1 ya está
   cumplido hoy): nace con avance 1 y el sistema la pasa a `EnProgreso`. Después,
   `POST /api/metas/M2/completar` → `200`, `"estado": "Completada"`.
3. **En progreso → Fallida** (sistema, venció sin alcanzar el objetivo): vencer M1 con la consulta
   SQL y `GET /api/metas/M1` → `"estado": "Fallida"`.
4. **Pendiente → Fallida** (sistema, venció sin alcanzar el objetivo): crear **M3** con un hábito
   sin cumplimientos (`Pendiente`), vencerla con la consulta SQL y `GET /api/metas/M3` →
   `"estado": "Fallida"`.
5. **Fallida → En progreso** (dueño, nueva fecha límite posterior a hoy):
   `POST /api/metas/M3/reactivar` con `{ "nuevaFechaLimite": "<hoy>" }` → `409` «La nueva fecha
   límite debe ser posterior a hoy.», y M3 sigue `Fallida`. Con `{}` → `400`. Con
   `{ "nuevaFechaLimite": "<dentro de 7 días>" }` → `200`, `"estado": "EnProgreso"` y esa
   `fechaLimite`.

**Prohibidas (RF-NEG-04):** se rechazan con `409` y el estado no cambia (se ve con
`GET /api/metas/{id}`).

1. **Pendiente → Completada:** `POST /api/metas/{id}/completar` sobre una meta `Pendiente` →
   `409` «Una meta Pendiente no puede completarse: primero debe pasar por En progreso.»
2. **Fallida → Completada:** `POST /api/metas/{id}/completar` sobre una meta `Fallida` → `409`
   «Una meta Fallida no puede completarse: primero debe reactivarse.»
3. **Completada → En progreso, estado terminal (RF-NEG-05):** `POST /api/metas/M2/reactivar` con
   una fecha futura → `409` «Una meta Completada es definitiva y no cambia de estado.», y
   `POST /api/metas/M2/completar` otra vez → `409`. M2 sigue `Completada`.
4. **En progreso → Pendiente, Fallida → Pendiente, Completada → Pendiente y Completada → Fallida:**
   ninguna operación de la API las pide. El sistema nunca las aplica (una meta Completada vencida
   sigue `Completada`), y la suite de [Pruebas](#pruebas) verifica que se rechazan.

### La operación que requiere un permiso de Gestión de permisos

Un usuario puede tener **10 hábitos**, o **20** si tiene el permiso `LIMITE_HABITOS_AMPLIADO`.
Para crear un hábito, el módulo consulta el permiso **solo a Control de acceso**
(`tienePermiso`, en `src/Negocio/RastreadorHabitos.Modulo.Habitos/Services/HabitosService.cs`),
nunca a Gestión de permisos. Gestión de permisos tramita la solicitud y, al aprobarla, le pide a
Control de acceso que aplique el permiso (`aplicarPermiso`).

1. Con el token de E, crear hábitos (F1) hasta tener 10.
2. Crear el 11.º → `403` «Alcanzó el límite de 10 hábitos. Para crear más, solicite el permiso
   LIMITE_HABITOS_AMPLIADO.»
3. Con el token de E, `POST /api/solicitudes-permiso` con
   `{ "permiso": "LIMITE_HABITOS_AMPLIADO" }` → `201`, `"estado": "Pendiente"`. Guardar su `id`
   como **S**.
4. Con la solicitud todavía `Pendiente`, crear el 11.º otra vez → `403`, el mismo mensaje.
5. Con el token de A, `POST /api/solicitudes-permiso/S/aprobar` → `200`, `"estado": "Aplicada"`.
   En `ControlAcceso.PermisosUsuario` aparece el permiso de E. Su rol no cambia (sigue `Estandar`
   en `GET /api/sesion/usuario`).
6. Con el **mismo token** de E, crear el 11.º → `201`. Ahora puede llegar a 20; el 21.º → `403`
   «Alcanzó el límite de 20 hábitos.»

Si A rechaza la solicitud (`POST /api/solicitudes-permiso/S/rechazar` con un motivo), el 11.º
sigue rechazándose.

### RD-09 y RF-NEG-09

- **Los datos del negocio sobreviven a reiniciar la aplicación (RD-09).** Detener la API
  (`Ctrl+C`), volver a arrancarla e iniciar sesión otra vez como E: `GET /api/habitos` y
  `GET /api/metas` devuelven lo mismo que antes, con los mismos estados; el permiso de E sigue
  vigente (el 11.º hábito ya creado sigue ahí y puede crear más hasta 20).
- **Máquina independiente de la de Gestión de permisos (RF-NEG-09).** El proyecto
  `RastreadorHabitos.Modulo.Metas` no referencia a Gestión de permisos (ver su `.csproj`) ni usa
  `EstadoSolicitud`; sus estados son solo los de `EstadoMeta.cs`.

## Manejador de documentos — Práctica 4

Pieza 3 del Core (`src/Core/RastreadorHabitos.Core.Documentos`). Cada documento guarda su
registro en la tabla `Documentos.Documentos` y su archivo en la carpeta de `Documentos__Ruta`, con
un nombre que asigna la pieza (nunca el que manda el usuario). La pieza no autentica: la Api le
pasa el Id y el rol vigente del usuario de la sesión.

**Protección (RD-06).** Las cuatro operaciones exigen una sesión válida y uno de los dos roles
(exigencia `EstandarOAdministrador`), verificado en cada petición contra el rol vigente en la
base, en la misma tabla única de la Práctica 1,
`src/Api/RastreadorHabitos.Api/Autorizacion/ExigenciasDeRol.cs` (entradas `Documentos.*`). Quién
puede ver, descargar o eliminar cada documento lo decide la pieza en el servidor
(`src/Core/RastreadorHabitos.Core.Documentos/Services/DocumentosService.cs`), se construya como se
construya la petición.

### Endpoints

Todos requieren `Authorization: Bearer <token>`.

| Método | Ruta | Cuerpo | Quién | Respuesta |
|---|---|---|---|---|
| `POST` | `/api/documentos` | `multipart/form-data` con el archivo en el campo `archivo` | Cualquier usuario con sesión | `201` el documento · `400` archivo ausente o vacío · `401` sin sesión |
| `GET` | `/api/documentos` | — | Cualquier usuario con sesión | `200` lista sin eliminados: un Estándar recibe solo los suyos; un Administrador, los de todos |
| `GET` | `/api/documentos/{id}/descarga` | — | Su dueño o un Administrador | `200` el archivo, con su nombre y su tipo · `403` otro usuario · `404` no existe o está eliminado |
| `DELETE` | `/api/documentos/{id}` | — | Su dueño o un Administrador | `200` eliminado (borrado lógico) · `403` otro usuario · `404` no existe o ya está eliminado |

Cada documento se devuelve como
`{ "id", "nombre", "tipo", "tamanoBytes", "fechaSubidaUtc", "subidoPorId" }`.

### Preparación

Tres usuarios activados (ver
[Registro y activación](#cómo-provocar-cada-criterio-de-aceptación--registro-y-activación)):
**E1** y **E2**, Estándar, y **A**, Administrador (convertido con el comando
`promover-administrador`). Cada uno inicia sesión con `POST /api/sesion/iniciar` y usa su `token`.
Para ver lo guardado:

```sql
SELECT Id, Nombre, Tipo, TamanoBytes, FechaSubidaUtc, SubidoPorId, RutaAlmacenamiento, Eliminado, FechaEliminacionUtc
FROM Documentos.Documentos ORDER BY FechaSubidaUtc;
```

### Cómo provocar cada criterio de aceptación — Documentos

**RF-DOC-01 — Subir registra nombre, tipo, tamaño, fecha y quién lo subió.** Con el token de E1,
`POST /api/documentos` con un archivo en el campo `archivo` (en Postman: *Body → form-data*, clave
`archivo` de tipo *File*; con curl: `-F "archivo=@informe.pdf"`) → `201` con `nombre`, `tipo`,
`tamanoBytes`, `fechaSubidaUtc` (UTC) y `subidoPorId` igual al id de E1. Guardar su `id` como
**D1**. El registro queda consultable en el listado y en la consulta SQL de arriba.

**RD-07 — Archivo ausente o vacío, rechazo controlado.** Con el token de E1, `POST /api/documentos`:
- con un archivo de 0 bytes, con un formulario sin archivo, o con un cuerpo JSON → `400` «Adjunte
  un archivo con contenido en el campo «archivo» (multipart/form-data).»
- un formulario mal formado → `400` «La solicitud no tiene un formato válido.»

Sin el header `Authorization`, cualquier operación de esta sección → `401` «Se requiere una sesión
válida.»

**RF-DOC-02 — El listado excluye eliminados y ajenos, salvo para el Administrador.**
`GET /api/documentos`:
- con el token de E1 → incluye D1;
- con el token de E2 → **no** incluye D1;
- con el token de A → incluye D1 y los documentos de todos los usuarios.

**RF-DOC-03 — Solo el dueño o un Administrador descargan.** `GET /api/documentos/D1/descarga`:
- con el token de E1 → `200` y el mismo archivo que se subió, con su nombre;
- con el token de A → `200`;
- con el token de E2 → `403` «Solo el dueño del documento o un Administrador pueden descargarlo.»

**RF-DOC-04 — Eliminación lógica.**
1. Con el token de E2, `DELETE /api/documentos/D1` → `403` «Solo el dueño del documento o un
   Administrador pueden eliminarlo.» D1 sigue en el listado de E1.
2. Con el token de E1, `DELETE /api/documentos/D1` → `200` «Documento eliminado.»
3. `GET /api/documentos` con el token de E1 y con el de A → D1 ya no aparece.
   `GET /api/documentos/D1/descarga` → `404`.
4. La consulta SQL de arriba muestra que la fila de D1 **sigue existiendo**, con `Eliminado = 1` y
   su `FechaEliminacionUtc`; el archivo también sigue en la carpeta de documentos.

Un Administrador también puede eliminar el documento de otro usuario (`DELETE` con el token de A
→ `200`).

## Notificaciones

Pieza 4 del Core (`src/Core/RastreadorHabitos.Core.Notificaciones`), Práctica 5. Los criterios con
los que se acepta están en
[`docs/criterios-notificaciones-reportes.md`](docs/criterios-notificaciones-reportes.md) (CN-01 a
CN-16).

Cada notificación tiene destinatario, tipo, mensaje, si está leída y su fecha (tabla
`Notificaciones.Notificaciones`). Toda notificación llega por **dos canales** (RF-NOT-06): queda en
la bandeja interna del destinatario y, en la misma operación, se **encola** un correo con el mismo
mensaje en `Notificaciones.CorreosEnCola`. El correo no se envía dentro de la operación: lo envía
el procesador de la cola. El destinatario puede apagar el canal de correo; el interno no se apaga
(RF-NOT-07).

**Arranque.** No necesita nada aparte: se ejecuta la API como dice [Contenedor](#contenedor), con
el mismo `.env`. Al arrancar se crean las tablas `Notificaciones.Notificaciones` y
`Notificaciones.PreferenciasNotificacion`.

### Endpoints

Todos requieren `Authorization: Bearer <token>`, con la exigencia `EstandarOAdministrador` en la
tabla única `Autorizacion/ExigenciasDeRol.cs` (RD-06). Sin sesión → `401`. Ninguna ruta recibe el
Id de un usuario: el servidor usa siempre el de la sesión.

| Método | Ruta | Cuerpo | Respuesta |
|---|---|---|---|
| `GET` | `/api/notificaciones` | — (opcional `?leida=true` o `?leida=false`) | `200 { "noLeidas", "notificaciones": [ … ] }` solo con las propias, de la más reciente a la más antigua · `400` filtro inválido |
| `POST` | `/api/notificaciones/{id}/leida` | — | `200` la notificación con `leida: true` · `403` es de otro usuario · `404` no existe |
| `GET` | `/api/notificaciones/preferencias` | — | `200 { "correoActivo": true \| false }` (por defecto `true`) |
| `PUT` | `/api/notificaciones/preferencias` | `{ "correoActivo": true \| false }` | `200` la preferencia guardada · `400` sin valor, valor que no es booleano o JSON mal formado |

Cada notificación se devuelve como
`{ "id", "tipo", "mensaje", "leida", "fechaUtc", "fechaLecturaUtc" }`, con las fechas en UTC
(terminan en `Z`).

### Eventos que notifican

| Tipo | Cuándo | Quién la recibe |
|---|---|---|
| `SolicitudPermisoCreada` | Un usuario crea una solicitud de permiso (RF-NOT-01) | Cada Administrador **activo** (cuenta activada y no desactivada), salvo el propio solicitante si es Administrador (no puede resolverla, RF-GP-07). Ningún Estándar |
| `SolicitudPermisoAprobada` | Un Administrador aprueba una solicitud (RF-NOT-02) | El solicitante |
| `SolicitudPermisoRechazada` | Un Administrador rechaza una solicitud; el mensaje incluye el motivo, literal (RF-NOT-02) | El solicitante |
| `MetaCambioEstado` | **Evento del módulo de negocio** (RF-NOT-03): una meta cambia de estado, por el sistema (primer cumplimiento → En progreso; vence sin alcanzar el objetivo → Fallida) o por su dueño (completar, reactivar). El mensaje dice el estado anterior y el nuevo | El dueño de la meta |

Una operación rechazada (`400`, `403`, `409`) no notifica: por ejemplo, aprobar dos veces la
misma solicitud o completar una meta Pendiente. Consultar una meta que no cambia de estado
tampoco.

### Preparación

Cuatro usuarios activados (ver
[Registro y activación](#cómo-provocar-cada-criterio-de-aceptación--registro-y-activación)):
**A1** y **A2**, Administradores (comando `promover-administrador`), y **E1** y **E2**, Estándar.
Cada uno inicia sesión con `POST /api/sesion/iniciar` y usa su `token`. Para ver lo guardado:

```sql
SELECT DestinatarioId, Tipo, Mensaje, Leida, FechaUtc FROM Notificaciones.Notificaciones ORDER BY FechaUtc;
SELECT Destinatario, Asunto, Estado, FechaCreacionUtc FROM Notificaciones.CorreosEnCola ORDER BY FechaCreacionUtc;
SELECT UsuarioId, CorreoActivo FROM Notificaciones.PreferenciasNotificacion;
```

### Cómo provocar cada evento

**RF-NOT-01 — Crear una solicitud notifica a los Administradores activos.** Con el token de E1,
`POST /api/solicitudes-permiso` con `{ "permiso": "LIMITE_HABITOS_AMPLIADO" }` → `201`. Guardar su
`id` como **S1**. `GET /api/notificaciones`:
- con el token de A1 y con el de A2 → cada uno tiene una notificación `SolicitudPermisoCreada`,
  `leida: false`, que nombra el permiso;
- con el token de E1 y con el de E2 → ninguna de ese tipo.

Variantes: desactivar a A2 (`POST /api/usuarios/{id-de-A2}/desactivar` con el token de A1) y crear
otra solicitud → A2 no recibe nada nuevo (consulta SQL). Sin ningún Administrador activo, la
solicitud se crea igual (`201`) y nadie recibe la notificación. Si A1 crea una solicitud propia,
solo la recibe A2.

**RF-NOT-02 — Resolver notifica al solicitante.**
- Con el token de A1, `POST /api/solicitudes-permiso/S1/aprobar` → `200`. E1 tiene una
  notificación `SolicitudPermisoAprobada`: «Su solicitud del permiso LIMITE_HABITOS_AMPLIADO fue
  aprobada y el permiso ya está aplicado.» Nadie más la recibe. Aprobarla otra vez → `409` y E1 no
  recibe nada nuevo.
- Con el token de E2, crear una solicitud **S2** (`{ "permiso": "Administrador" }`). Con el token
  de A1, `POST /api/solicitudes-permiso/S2/rechazar` con
  `{ "motivo": "No necesita administrar usuarios." }` → `200`. E2 tiene una notificación
  `SolicitudPermisoRechazada`: «Su solicitud del permiso Administrador fue rechazada. Motivo: No
  necesita administrar usuarios.»

**RF-NOT-03 — Evento del negocio: una meta cambia de estado.** Con el token de E1:
1. Crear un hábito programado todos los días: `POST /api/habitos` con
   `{ "nombre": "Leer 20 minutos", "dias": [1, 2, 3, 4, 5, 6, 7] }` → guardar su `id` como **H**.
2. Crear una meta con ese hábito: `POST /api/metas` con
   `{ "nombre": "Leer 2 veces", "objetivoCumplimientos": 2, "fechaLimite": "<dentro de 10 días>", "habitoIds": ["H"] }`
   → `201`, `Pendiente`. Guardar su `id` como **M**. Todavía no hay notificación.
3. Registrar el cumplimiento de hoy: `POST /api/habitos/H/registros` con `{ "cumplido": true }`.
4. `GET /api/metas/M` → `"estado": "EnProgreso"`. `GET /api/notificaciones` → E1 tiene una
   notificación `MetaCambioEstado`: «Su meta «Leer 2 veces» cambió de estado: estaba en Pendiente y
   ahora está en En progreso.» Volver a consultar la meta no crea otra. E2 no la recibe.
5. Vencer la meta con la consulta SQL de [Máquina de estados de la Meta](#máquina-de-estados-de-la-meta)
   (`UPDATE Metas.Metas SET FechaLimite = …`) y `GET /api/metas/M` → `"estado": "Fallida"`. E1 recibe
   otra notificación `MetaCambioEstado` con «ahora está en Fallida».

**RF-NOT-04 — Consultar solo las propias, leídas y no leídas.** `GET /api/notificaciones` con el
token de E1 → solo las de E1, cada una con `leida`, y `noLeidas` con cuántas tiene sin leer. Con
`?leida=false` solo las no leídas; con `?leida=true` solo las leídas. Con el token de E2 no
aparece ninguna de E1.

**RF-NOT-05 — Marcar como leída; la de otro se rechaza.** Tomar el `id` de una notificación de E1:
- con el token de E2, `POST /api/notificaciones/{id}/leida` → `403` «No puede marcar como leída la
  notificación de otro usuario.», y sigue `leida: false` para E1;
- con el token de E1 → `200`, `leida: true` con su `fechaLecturaUtc`, y `noLeidas` baja en uno.
  Marcarla otra vez → `200`, sin cambios.
- un `id` que no existe (o que no es un Id) → `404`.

**RF-NOT-06 — Doble canal.** Cada notificación de arriba dejó además un correo `Pendiente` en
`Notificaciones.CorreosEnCola` para su destinatario (consulta SQL), con la misma hora. El
procesador de la cola lo envía y aparece en Mailpit (`http://localhost:8025`) con el asunto
«Tienes una notificación nueva - Rastreador de hábitos».

**RF-NOT-07 — Desactivar el correo sin perder el interno.** Con el token de E2,
`PUT /api/notificaciones/preferencias` con `{ "correoActivo": false }` → `200`. Generar una
notificación para E2 (por ejemplo, que cree otra solicitud y A1 la rechace con un motivo): aparece
en `GET /api/notificaciones` de E2, pero la consulta SQL de la cola no tiene ningún correo nuevo
para E2. Con `{ "correoActivo": true }` las siguientes vuelven a encolarse. `{}`,
`{ "correoActivo": "no" }` o un JSON mal formado → `400`.

### Cola de correos

Todo correo del sistema (activación, recuperación de contraseña y notificaciones) se **encola**
y lo envía después un **procesador independiente** (RF-NOT-08, RF-NOT-09). Cada correo registra
su estado (`Pendiente`, `Enviado` o `Fallido`), sus intentos, su fecha de creación, la de su
último intento, la de envío y su último error (RF-NOT-11). Las credenciales del servidor de
correo solo llegan por las variables `Smtp__*` (RF-NOT-13, ver
[Variables de entorno](#variables-de-entorno)).

**Máximo de intentos: 3** (`src/Core/RastreadorHabitos.Core.Notificaciones/Reglas/ReglasCola.cs`).
Cada ejecución del procesador hace a lo sumo un intento por correo `Pendiente`. Si falla, el
correo sigue `Pendiente` con su intento y su último error. Al tercer intento fallido queda
`Fallido` y no se vuelve a intentar (RF-NOT-10). Un correo nunca se borra, y uno `Enviado` o
`Fallido` nunca vuelve a salir (RF-NOT-12). Sin las variables `Smtp__*` no se consume ningún
intento. Cada envío espera como máximo 10 segundos.

**Ejecutar el procesador.** Con Docker lo ejecuta solo el servicio `enviador`, cada 10 segundos.
A mano, en cualquier momento:

```bash
docker compose exec app dotnet RastreadorHabitos.Api.dll enviar-correos
```

La salida y los códigos de salida están en
[Enviar los correos pendientes](#enviar-los-correos-pendientes-enviador-de-la-cola). Solo un
procesador trabaja a la vez (un bloqueo de aplicación en SQL Server): si se ejecuta a mano
mientras el servicio `enviador` procesa, uno de los dos responde «Otro procesador de la cola está
en curso: no se envió nada.» y ningún correo sale dos veces.

**Consultar la cola (solo Administrador).**

| Método | Ruta | Respuesta |
|---|---|---|
| `GET` | `/api/correos` (opcional `?estado=Pendiente`, `Enviado` o `Fallido`) | `200` lista del más reciente al más antiguo, cada correo con `{ "id", "destinatario", "asunto", "estado", "intentos", "fechaCreacionUtc", "fechaUltimoIntentoUtc", "fechaEnvioUtc", "ultimoError" }` · `400` estado que no existe · `401` sin sesión · `403` Estándar |

No devuelve el cuerpo de los correos, que lleva enlaces de activación y códigos de recuperación.

**Cómo provocar un fallo de envío y ver los reintentos.**
1. Detener el procesador automático, para controlar cada intento, y el servidor de correo:

   ```bash
   docker compose stop enviador
   docker compose stop mailpit
   ```

2. Generar un correo: por ejemplo, registrar un usuario (`POST /api/cuentas/registro`) → `201` de
   inmediato (RF-NOT-08). Con el token de un Administrador, `GET /api/correos?estado=Pendiente`
   → el correo, con `"intentos": 0`.
3. Ejecutar el procesador a mano (comando de arriba) → «Correos enviados: 0. Con error en este
   intento: 1 (pasaron a Fallido: 0). Pendientes: 1.» y «Último error: No se pudo enviar por el
   servidor de correo: …». `GET /api/correos` → `"estado": "Pendiente"`, `"intentos": 1`, con
   `fechaUltimoIntentoUtc` y `ultimoError`.
4. Ejecutarlo otra vez → `"intentos": 2`. Una tercera vez → «pasaron a Fallido: 1» y
   `GET /api/correos?estado=Fallido` lo muestra con `"intentos": 3` y su `ultimoError`.
5. Volver a encender Mailpit (`docker compose start mailpit`) y ejecutar el procesador → el correo
   `Fallido` no se vuelve a intentar: sigue con 3 intentos y no llega a Mailpit.
6. `docker compose start enviador` para volver al procesador automático.

Un correo con destinatario inválido también cuenta como intento fallido («La dirección del
destinatario no es válida.») y no impide que salgan los demás.

**Ejecutar el procesador dos veces (RF-NOT-12).** Con Mailpit encendido y un correo pendiente,
ejecutar el comando dos veces seguidas: la primera informa «Correos enviados: 1», la segunda
«Correos enviados: 0», y el correo aparece una sola vez en `http://localhost:8025`.

## Reportes

Pieza 5 del Core (`src/Core/RastreadorHabitos.Core.Reportes`), Práctica 5. Criterios: CR-01 a CR-09
de [`docs/criterios-notificaciones-reportes.md`](docs/criterios-notificaciones-reportes.md).

Dos reportes con **agregación real** (RF-REP-03): devuelven filas agrupadas, nunca el listado de
registros. La agrupación la hace SQL Server (`GROUP BY`) dentro de la pieza dueña de los datos, y
Reportes las recibe ya calculadas por el puerto `IFuenteReporte`, sin conocer las entidades de
nadie (RD-03). Reportes decide el **alcance por rol** (RF-REP-04): un Estándar solo obtiene sus
propios datos y un Administrador los de todos. Ningún parámetro de la petición cambia eso.

| Reporte | Pregunta que responde | Una fila por | Valores |
|---|---|---|---|
| **Del Core** (RF-REP-01): `GET /api/reportes/solicitudes-por-estado` | ¿Cuántas solicitudes de permiso hubo en cada estado, mes por mes? | Mes local de creación (`AAAA-MM`) | `Pendiente`, `Aprobada`, `Aplicada`, `Rechazada` y `Total` |
| **Del negocio** (RF-REP-02): `GET /api/reportes/cumplimiento-semanal` | ¿Qué porcentaje de los días programados de sus hábitos cumplió cada semana? | Semana de lunes a domingo (la fecha de su lunes) | `diasProgramados`, `diasCumplidos` y `porcentajeCumplimiento` |

El reporte del negocio no cuenta filas: cruza el calendario de cada hábito (sus días de la semana,
desde el día en que se creó y hasta hoy; los días futuros no cuentan) con los registros diarios
cumplidos, que SQL Server agrupa por semana. Por ejemplo, un hábito diario cumplido 3 días de una
semana completa da `diasProgramados: 7`, `diasCumplidos: 3` y `porcentajeCumplimiento: 42.9`.
`Aprobada` del reporte del Core es casi siempre `0`, porque aprobar deja la solicitud en
`Aplicada` en la misma operación (ver [Gestión de permisos](#gestión-de-permisos--asignación-2)).

**Filtro por rango de fechas (RF-REP-05).** Los dos reportes aceptan
`?desde=AAAA-MM-DD&hasta=AAAA-MM-DD`, los dos opcionales (sin uno de ellos, ese lado queda
abierto). **Los dos días están incluidos**, completos en hora local: `hasta=2026-11-23` cuenta lo
ocurrido hasta las 23:59:59 locales de ese día. Un rango sin datos responde `200` con `filas: []`.
La hora local es la de `TZ`, con su horario de verano si lo tiene: cada mes del reporte del Core
usa los límites de ese mes, y un día cuya medianoche no existe (el reloj se adelanta a las 00:00,
como en `America/Havana`) empieza en su primer instante válido.

### Endpoints

Requieren `Authorization: Bearer <token>` (exigencia `EstandarOAdministrador` en
`Autorizacion/ExigenciasDeRol.cs`). Sin sesión → `401`.

| Método | Ruta | Respuesta |
|---|---|---|
| `GET` | `/api/reportes/solicitudes-por-estado?desde=…&hasta=…` | `200` el reporte · `400` fecha inválida o rango invertido |
| `GET` | `/api/reportes/cumplimiento-semanal?desde=…&hasta=…` | `200` el reporte · `400` fecha inválida o rango invertido |

Cada reporte se devuelve como
`{ "reporte", "pregunta", "desde", "hasta", "alcance", "filas": [ { "grupo", "valores": { … } } ] }`,
con `alcance` igual a `"Todos los usuarios"` (Administrador) o `"Solo sus datos"` (Estándar).
Rechazos controlados (RD-07), `400`:
- una fecha que no tiene el formato `AAAA-MM-DD` o no existe (`30/11/2026`, `hoy`, `2026-02-30`):
  «La fecha «desde» debe tener el formato AAAA-MM-DD y ser una fecha que existe (por ejemplo
  2026-11-01).»;
- una fecha anterior a 2000-01-01 o posterior a 2100-12-31;
- `desde` posterior a `hasta`: «La fecha «desde» no puede ser posterior a «hasta».»

### Cómo consultar ambos con un rango de fechas

Se necesitan un Administrador **A** y dos Estándar **E1** y **E2**, activados y con sesión (ver
[Notificaciones — Preparación](#preparación-3)). Reemplazar `<hoy>` y `<ayer>` por las fechas
locales en formato `AAAA-MM-DD`.

1. **Datos.** Con el token de E1, crear dos hábitos programados todos los días
   (`POST /api/habitos` con `"dias": [1, 2, 3, 4, 5, 6, 7]`), registrar hoy uno como cumplido y el
   otro como no cumplido (`POST /api/habitos/{id}/registros` con `{ "cumplido": true }` y
   `{ "cumplido": false }`), y crear una solicitud de permiso. Con el token de E2, crear un hábito
   diario cumplido hoy y dos solicitudes. Con el token de A, aprobar una solicitud de E2 y
   rechazar la otra con un motivo.
2. **Reporte del negocio de E1, solo hoy:**
   `GET /api/reportes/cumplimiento-semanal?desde=<hoy>&hasta=<hoy>` con el token de E1 → una fila
   para la semana de hoy con `diasProgramados: 2`, `diasCumplidos: 1` y
   `porcentajeCumplimiento: 50`, y `"alcance": "Solo sus datos"`: no incluye el hábito de E2.
3. **Reporte del Core de E1, solo hoy:**
   `GET /api/reportes/solicitudes-por-estado?desde=<hoy>&hasta=<hoy>` con el token de E1 → una fila
   para el mes actual con `Pendiente: 1` y `Total: 1`: solo su solicitud.
4. **Los mismos reportes como Administrador:** con el token de A → los valores incluyen los datos de
   E1 y de E2 (por ejemplo, en el del Core, `Aplicada: 1`, `Rechazada: 1` y `Total: 3`) y
   `"alcance": "Todos los usuarios"`.
5. **Otro rango, otros resultados:** repetir los pasos 2 a 4 con `?desde=<ayer>&hasta=<ayer>` → el
   reporte del Core no tiene filas y el del negocio no tiene ningún día cumplido de hoy.
6. **El último día incluido:** con `?hasta=<hoy>` (sin `desde`) los datos de hoy se cuentan; con
   `?hasta=<ayer>` no.
7. **Rango sin datos:** `?desde=2020-01-01&hasta=2020-01-31` → `200` con `"filas": []`.
8. **Rango inválido:** `?desde=<hoy>&hasta=<ayer>` o `?desde=30/11/2026` → `400`.

Un Estándar que agrega `?usuarioId=<id-de-otro>` a la petición sigue recibiendo solo sus datos:
el parámetro no existe y se ignora.

## Auditoría

Pieza 6 del Core (`src/Core/RastreadorHabitos.Core.Auditoria`), Asignación 4. Cada registro
guarda **quién actuó** (`usuarioId`), la **acción**, la **entidad** afectada y su **identificador**,
la **fecha y hora** en UTC y el **valor anterior** y el **valor nuevo** en JSON, con solo los campos
que cambian (RF-AUD-01). Nunca guarda una contraseña, su hash, un token ni un código.

**Dónde se escribe.** Cada pieza auditada (Control de acceso, Gestión de permisos y Documentos)
escribe su registro **en el mismo guardado** (`SaveChanges`) que su cambio, en la misma tabla
`Auditoria.RegistrosAuditoria`: no puede quedar un cambio sin su registro. Auditoría no referencia
a ninguna pieza ni al módulo de negocio (RD-03). El historial **no se modifica ni se borra**: no
existe ninguna operación para eso y cualquier guardado que lo intente se rechaza (RF-AUD-06).
Sobrevive a reiniciar y a `docker compose down` sin `-v` (RD-09).

| Acción | Entidad | Cuándo | `valorAnterior` → `valorNuevo` |
|---|---|---|---|
| `SolicitudAprobada` | `SolicitudPermiso` | Un Administrador aprueba (RF-AUD-02) | `{"estado":"Pendiente"}` → `{"estado":"Aplicada","permiso":…,"solicitanteId":…}` |
| `SolicitudRechazada` | `SolicitudPermiso` | Un Administrador rechaza (RF-AUD-02) | `{"estado":"Pendiente"}` → `{"estado":"Rechazada",…,"motivo":…}` |
| `DocumentoSubido` | `Documento` | Se sube un documento (RF-AUD-03) | `{}` → `{"nombre":…,"tipo":…,"tamanoBytes":…,"subidoPorId":…,"eliminado":false}` |
| `DocumentoEliminado` | `Documento` | Se elimina, de forma lógica (RF-AUD-03) | `{"eliminado":false}` → `{"eliminado":true,"nombre":…}` |
| `RolCambiado` | `Usuario` | Cambio de rol desde la API, al aprobar un permiso `Administrador`, o con el comando `promover-administrador` (RF-AUD-04) | `{"rol":"Estandar"}` → `{"rol":"Administrador"}` |
| `UsuarioDesactivado` · `UsuarioReactivado` | `Usuario` | Un Administrador desactiva o reactiva (RF-AUD-04) | `{"cuentaHabilitada":true}` → `{"cuentaHabilitada":false}` y al revés |
| `RestablecimientoContrasenaPropio` | `Usuario` | El propio usuario, con el código de recuperación o cambiándola con la actual (RF-AUD-05) | `{"contrasena":"anterior vigente"}` → `{"contrasena":"reemplazada","iniciadoPor":"Usuario","medio":…}` |
| `RestablecimientoContrasenaForzado` | `Usuario` | Un Administrador lo fuerza (RF-AUD-05) | `{"contrasena":"anterior vigente"}` → `{"contrasena":"reemplazada","iniciadoPor":"Administrador",…}` |

`usuarioId` es quien actuó: el Administrador en las acciones de administración, el propio usuario
en sus restablecimientos y al subir o eliminar sus documentos, y
`00000000-0000-0000-0000-000000000000` (el sistema) en el comando `promover-administrador`. Una
operación que no cambia nada (por ejemplo, reactivar a alguien que ya estaba activo) no deja
registro.

### Consultar el historial (solo Administrador)

| Método | Ruta | Respuesta |
|---|---|---|
| `GET` | `/api/auditoria` (opcionales `?usuarioId=`, `?entidad=`, `?desde=AAAA-MM-DD`, `?hasta=AAAA-MM-DD`) | `200 { "total", "registros": [ { "id", "usuarioId", "accion", "entidad", "entidadId", "fechaUtc", "valorAnterior", "valorNuevo" } ] }`, del más reciente al más antiguo · `400` filtro inválido · `401` sin sesión · `403` Estándar |

- **Por usuario:** `?usuarioId=<id>`, lo que hizo ese usuario (el `id` sale de `GET /api/usuarios`).
- **Por entidad:** `?entidad=Usuario`, `SolicitudPermiso` o `Documento`.
- **Por rango de fechas:** `?desde=2026-11-01&hasta=2026-11-30`, los **dos días incluidos**, en hora
  local; `hasta=<hoy>` incluye lo de hoy hasta las 23:59:59.
- Se combinan: `?entidad=Usuario&desde=<hoy>&hasta=<hoy>`.
- Rechazo controlado (`400`): `usuarioId` que no es un GUID, `entidad` con algo que no sean letras,
  una fecha que no es `AAAA-MM-DD` o no existe, fuera de 2000 a 2100, o `desde` posterior a `hasta`.

No existe `PUT`, `PATCH`, `DELETE` ni `POST` sobre el historial: con o sin sesión, esos métodos
sobre `/api/auditoria` y `/api/auditoria/{id}` responden `404` «No existe esa operación de la
API.», igual que cualquier otra ruta `/api` que no existe. En la Asignación 4 respondían `405`; el
frontend agregó después una ruta comodín para las rutas `/api` inexistentes (`Program.cs`) y desde
entonces responden `404`. En ambos casos, ninguna operación edita ni borra el historial.

### Cómo provocar cada evento

Con Docker ([Contenedor](#contenedor)). En una base vacía **no hay ningún Administrador**: se crea
registrando y activando un usuario **A** y ejecutando
`docker compose exec app dotnet RastreadorHabitos.Api.dll promover-administrador <correo-de-A>`
(eso ya deja un `RolCambiado` hecho por el sistema). Se registra y activa además un Estándar **E**.
Cada uno inicia sesión. Después de cada paso, con el token de A, `GET /api/auditoria` muestra el
registro nuevo arriba de todo.

1. **Aprobar y rechazar (RF-AUD-02):** E crea dos solicitudes (`POST /api/solicitudes-permiso`); A
   aprueba una (`POST /api/solicitudes-permiso/{id}/aprobar`) y rechaza la otra con un motivo
   (`…/rechazar` con `{ "motivo": "No corresponde." }`) → `SolicitudAprobada` y `SolicitudRechazada`,
   con `usuarioId` de A.
2. **Subir y eliminar un documento (RF-AUD-03):** E sube uno (`POST /api/documentos`, campo `archivo`)
   y lo elimina (`DELETE /api/documentos/{id}`) → `DocumentoSubido` y `DocumentoEliminado`.
3. **Cambiar un rol (RF-AUD-04):** A cambia el rol de E (`PUT /api/usuarios/{id-de-E}/rol` con
   `{ "rol": "Administrador" }` y después `{ "rol": "Estandar" }`) → dos `RolCambiado` con el rol
   anterior y el nuevo.
4. **Desactivar y reactivar (RF-AUD-04):** A, `POST /api/usuarios/{id-de-E}/desactivar` y después
   `…/reactivar` → `UsuarioDesactivado` y `UsuarioReactivado`.
5. **Restablecimiento forzado (RF-AUD-05):** A, `POST /api/usuarios/{id-de-E}/restablecer-contrasena`
   → `RestablecimientoContrasenaForzado`, con `usuarioId` de A e `iniciadoPor: "Administrador"`.
6. **Restablecimiento propio (RF-AUD-05):** E pide un código (`POST /api/contrasena/recuperar`), lo
   lee en Mailpit y lo usa (`POST /api/contrasena/restablecer`) → `RestablecimientoContrasenaPropio`,
   con `usuarioId` de E e `iniciadoPor: "Usuario"`. Ningún registro contiene la contraseña ni el código.
7. **El Estándar no consulta:** `GET /api/auditoria` con el token de E → `403`.
8. **El historial persiste:** `docker compose down` (sin `-v`), `docker compose up`, iniciar sesión
   otra vez como A y `GET /api/auditoria` → los mismos registros.

Consulta SQL: `SELECT UsuarioId, Accion, Entidad, EntidadId, FechaUtc, ValorAnterior, ValorNuevo FROM Auditoria.RegistrosAuditoria ORDER BY FechaUtc;`

## Pruebas

Un solo comando, desde la raíz de un clon limpio del repositorio, ejecuta toda la suite. No
necesita SQL Server, variables de entorno ni levantar la API:

```bash
dotnet test
```

La suite de Gestión de permisos está en `tests/RastreadorHabitos.Tests/GestionPermisos/`. Ejercita
la pieza directamente, sin levantar la aplicación (RD-12): cada prueba crea su propia base EF
Core en memoria con un nombre único, así que las pruebas son independientes y pasan en
cualquier orden y por separado. Cada prueba marca sus fases con los comentarios `// Preparar`,
`// Actuar` y `// Verificar`, su nombre dice qué comportamiento verifica y encima lleva un
comentario con el requisito que verifica, por ejemplo `// [RF-GP-02] …`.

| Archivo | Qué verifica |
|---|---|
| `CreacionSolicitudTests.cs` | La solicitud nace Pendiente (RF-GP-01) y el rechazo de una entrada inválida (RD-07) |
| `ConsultaPendientesTests.cs` | El Administrador ve las pendientes de todos, sin las ya resueltas; un Estándar ve las suyas y no ve las de otros usuarios (RF-GP-02) |
| `TransicionValidaTests.cs` | **Transiciones válidas.** Aprobar deja la solicitud Aplicada y registra quién aprobó y cuándo (RF-GP-03); rechazar la deja Rechazada y registra el motivo (RF-GP-04); aprobar la lleva a Aplicada y aplica el permiso pedido al solicitante (RF-GP-05) |
| `TransicionProhibidaTests.cs` | **Transiciones prohibidas.** Aprobar una solicitud ya Aprobada o ya Aplicada, aprobar una Rechazada y pasar de Rechazada a Aplicada se rechazan y el estado no cambia; ninguna pareja fuera de la tabla está permitida (RF-GP-06, RD-04); rechazar sin motivo, ausente, vacío o en blanco, no se completa y la solicitud sigue Pendiente (RF-GP-04) |
| `ResolucionPropiaTests.cs` | Un Administrador no aprueba ni rechaza su propia solicitud, y esta sigue Pendiente (RF-GP-07) |
| `ResolucionSimultaneaTests.cs` | Aprobar o rechazar una solicitud que otra operación aprobó después de leerla se rechaza y el estado no cambia (RF-GP-06) |

En la suite de Gestión de permisos, Control de acceso queda fuera: `AplicadorPermisoFalso` toma
su lugar y registra qué permiso se pidió aplicar y a quién. La prueba de integración de abajo, en
cambio, usa Control de acceso real.

Para ejecutar solo la suite de Gestión de permisos:

```bash
dotnet test --filter "FullyQualifiedName~GestionPermisos"
```

### Suite de la máquina de estados de la Meta (Práctica 3)

Está en `tests/RastreadorHabitos.Tests/Metas/` y la ejecuta el mismo `dotnet test`. Ejercita la
entidad `Meta` y la tabla `TransicionesMeta` directamente, sin base de datos ni aplicación
(RD-12). Cada prueba construye su propia meta (`MetasDePrueba.En(estado)`, que la lleva a ese
estado solo con transiciones permitidas) y usa una fecha fija, así que las pruebas son
independientes, pasan en cualquier orden y no dependen del día en que se ejecutan. Cada una marca
sus fases con `// Preparar`, `// Actuar` y `// Verificar` y su nombre dice qué comportamiento
verifica. Encima lleva un comentario con la fila de [`docs/maquina-de-estados.md`](docs/maquina-de-estados.md)
que prueba.

| Archivo | Qué verifica |
|---|---|
| `TransicionesPermitidasMetaTests.cs` | **Una prueba por cada fila de la tabla de permitidas** (1 a 5), con su condición cumplida y ejecutada por quien le corresponde: el estado resultante (y, al reactivar, la fecha límite nueva). Además, que toda meta nace Pendiente |
| `CondicionesTransicionMetaTests.cs` | Cada transición permitida sin su condición, o ejecutada por quien no le corresponde, se rechaza y el estado no cambia (RD-04) |
| `TransicionesProhibidasMetaTests.cs` | **Una prueba por cada fila de la tabla de prohibidas** (1 a 7), intentada por el sistema y por el dueño con un avance suficiente y una fecha nueva futura: se rechaza y el estado no cambia (RF-NEG-04). Además, completar una meta Pendiente con la operación de la API |
| `EstadoTerminalMetaTests.cs` | **Del estado terminal no se sale** (RF-NEG-05): ninguna transición permitida sale de Completada, una meta Completada no pasa a ningún estado, no se reactiva y el sistema no la mueve aunque venza; los demás estados no son terminales |
| `IndependenciaMaquinaMetaTests.cs` | El módulo de Metas no referencia a Gestión de permisos (RF-NEG-09) y declara exactamente cuatro estados (RF-NEG-03) |

Para ejecutar solo esta suite:

```bash
dotnet test --filter "FullyQualifiedName~Tests.Metas"
```

### Prueba de integración con Gestión de permisos (Práctica 3)

Está en `tests/RastreadorHabitos.Tests/Integracion/` y la ejecuta el mismo `dotnet test`. Usa las
piezas **reales**, sin dobles ni la aplicación levantada: `SolicitudesPermisoService` (Gestión de
permisos), `AplicadorPermisoPorControlAcceso` (el adaptador de la Api), `PermisosUsuarioService`
y `AdministracionUsuariosService` (Control de acceso) y `HabitosService` (módulo de negocio), cada
uno con su propia base EF Core en memoria (`PiezasReales.cs`).

| Prueba | Qué verifica |
|---|---|
| `PermisoLimiteHabitosIntegracionTests.CrearHabitoSobreElLimite_SeRechazaConLaSolicitudPendienteYSePermiteTrasAprobarla` | **Las dos caras.** Con 10 hábitos y la solicitud `LIMITE_HABITOS_AMPLIADO` Pendiente, crear el 11.º se rechaza por el límite y siguen siendo 10. Un Administrador aprueba la solicitud (queda Aplicada) y el mismo 11.º se crea |
| `PermisoLimiteHabitosIntegracionTests.CrearHabitoSobreElLimite_ConLaSolicitudRechazada_SigueRechazandose` | Si un Administrador rechaza la solicitud, el 11.º se sigue rechazando |
| `PermisoLimiteHabitosIntegracionTests.AprobarLimiteHabitosAmpliado_ConcedeElPermisoSinCambiarElRol` | Al aprobar, Control de acceso guarda el permiso y el solicitante sigue siendo Estándar |
| `PermisoLimiteHabitosIntegracionTests.ModuloHabitos_NoReferenciaAGestionDePermisos` | El módulo de negocio consulta el permiso solo a Control de acceso: no referencia a Gestión de permisos |

Para ejecutar solo la integración:

```bash
dotnet test --filter "FullyQualifiedName~Integracion"
```

### Suite de Notificaciones (Práctica 5)

Está en `tests/RastreadorHabitos.Tests/Notificaciones/` y la ejecuta el mismo `dotnet test`. Usa las
piezas reales (Notificaciones, Control de acceso, Gestión de permisos, Hábitos y Metas) conectadas
con los mismos adaptadores de la Api (`PiezasNotificaciones.cs`), cada una con su base EF Core en
memoria de nombre único, y un reloj fijo para el módulo de negocio. Cada prueba cita su criterio
(`CN-xx`) y su requisito.

| Archivo | Qué verifica |
|---|---|
| `NotificadorTests.cs` | `notificar` deja la interna y encola su correo `Pendiente` (RF-NOT-06); con el correo desactivado no encola nada y la preferencia es por usuario (RF-NOT-07); la interna y su correo tienen la misma hora en UTC (RD-11); el mensaje se codifica como HTML en el correo |
| `BandejaNotificacionesTests.cs` | Cada uno ve solo las suyas, con leídas y no leídas (RF-NOT-04); marcar la propia, otra vez sin cambios, la de otro (rechazo y no cambia) o una inexistente (RF-NOT-05); la preferencia empieza activa, se cambia y sin valor se rechaza (RF-NOT-07, RD-07) |
| `AvisosSolicitudesTests.cs` | Crear una solicitud notifica solo a los Administradores activos, ni desactivados, ni sin activar, ni al propio solicitante, y sin Administradores activos no notifica a nadie (RF-NOT-01); aprobar y rechazar notifican al solicitante, con el motivo, y una resolución rechazada no notifica (RF-NOT-02) |
| `AvisosMetaTests.cs` | Cada cambio de estado de una meta (En progreso, Fallida, Completada) notifica a su dueño, y una consulta sin cambio o una transición rechazada no (RF-NOT-03) |
| `ColaCorreosTests.cs` | Con un transporte de correo falso (`TransporteFalso`): encolar no envía (RF-NOT-08); el procesador envía y deja `Enviado` con 1 intento (RF-NOT-09); dos ejecuciones no duplican (RF-NOT-12); un fallo suma su intento y su último error, al tercero queda `Fallido` y no se vuelve a intentar, un destinatario que falla no bloquea a los demás y sin SMTP no se consumen intentos (RF-NOT-10); la consulta filtra por estado, rechaza un estado inexistente, no expone el cuerpo y está reservada al Administrador (RF-NOT-11) |

```bash
dotnet test --filter "FullyQualifiedName~Tests.Notificaciones"
```

### Suite de Reportes (Práctica 5)

Está en `tests/RastreadorHabitos.Tests/Reportes/ReportesTests.cs` y la ejecuta el mismo
`dotnet test`. Usa las dos fuentes reales (`contarSolicitudesPorEstado` de Gestión de permisos y
las métricas de Hábitos) sobre bases en memoria de nombre único, con los datos sembrados en
fechas fijas y un reloj fijo, así no depende del día en que corre. Cada prueba cita su criterio
(`CR-xx`).

| Prueba | Qué verifica |
|---|---|
| `SolicitudesPorEstado_AgrupaPorMesYCuentaCadaEstado` | Una fila por mes con cada estado y el total (RF-REP-01, RF-REP-03) |
| `SolicitudesPorEstado_UsaElMesLocalDeLaCreacion` | Una solicitud de las 22:00 locales del 31 de octubre cuenta en octubre |
| `SolicitudesPorEstado_UnEstandarSoloVeLasSuyasYElAdministradorLasDeTodos` y `CumplimientoSemanal_UnEstandarSoloVeSusHabitos` | El alcance por rol (RF-REP-04) |
| `SolicitudesPorEstado_IncluyeElUltimoDiaCompletoYDosRangosDanResultadosDistintos`, `CumplimientoSemanal_FiltraPorElRangoConLosDosDiasIncluidos` y `RangoFechas_HastaIncluyeElDiaCompletoEnHoraLocal` | El último día incluido hasta las 23:59 locales y dos rangos con resultados distintos (RF-REP-05) |
| `CumplimientoSemanal_DaElPorcentajeDeDiasProgramadosCumplidosPorSemana` | El porcentaje semanal de días programados cumplidos, sin contar días futuros; dos filas que resumen seis registros (RF-REP-02, RF-REP-03) |
| `Reportes_ConUnRangoSinDatos_DevuelvenFilasVacias` y `Reportes_ConUnRangoInvalido_SeRechazan` | Un rango sin datos no es un error; un rango invertido, una fecha mal escrita, inexistente o fuera de 2000 a 2100 se rechaza (RD-07) |

```bash
dotnet test --filter "FullyQualifiedName~Tests.Reportes"
```

### Pruebas de la auditoría (Asignación 4)

En `tests/RastreadorHabitos.Tests/Auditoria/`, ejecutadas por el mismo `dotnet test` sin levantar
la aplicación. Cada prueba cita su requisito.

| Archivo | Qué verifica |
|---|---|
| `EventosAuditadosTests.cs` | **Una prueba por tipo de evento**, con todos los campos del registro y el valor anterior y el nuevo: aprobar y rechazar una solicitud (RF-AUD-02); subir y eliminar un documento (RF-AUD-03); cambiar un rol, desactivar y reactivar (RF-AUD-04); restablecer la contraseña con el código, iniciado por el usuario, y forzado, por el Administrador, sin contraseña, hash ni código en el registro (RF-AUD-05) |
| `HistorialAuditoriaTests.cs` | Los filtros por usuario, entidad y rango con el último día incluido; seis filtros inválidos rechazados; **un Estándar no consulta el historial** (RF-AUD-07); **ninguna operación expuesta edita ni borra registros**, y si un código lo intentara, el guardado se rechaza (RF-AUD-06); Core.Auditoria no depende de nadie (RD-03) |

```bash
dotnet test --filter "FullyQualifiedName~Tests.Auditoria"
```

### Pruebas de regresión de la Asignación 3

Una prueba por hallazgo de la auditoría ([`docs/bitacora-asignacion-3.md`](docs/bitacora-asignacion-3.md)).
Las ejecuta el mismo `dotnet test`, sin levantar la aplicación. El nombre de la clase cita el
hallazgo y cada prueba lleva el comentario `// [Hallazgo N] …`.

| Hallazgo | Prueba | Qué verifica |
|---|---|---|
| 1 · destinatario vacío | `Notificaciones/Hallazgo1DestinatarioVacioTests.cs` | `TransporteSmtp` informa un destinatario vacío como fallo del correo; un error inesperado del transporte con un correo suma su intento y el siguiente sale |
| 2 · consultas simultáneas de una meta | `Notificaciones/Hallazgo2ConsultasSimultaneasMetaTests.cs` | Una consulta que leyó la meta antes de que otra la cambiara no aplica de nuevo la transición ni repite el aviso `MetaCambioEstado` |
| 3 · zonas con horario de verano | `Reportes/Hallazgo3ZonaHorariaReportesTests.cs` | Con una zona con horario de verano, una solicitud del 1 de agosto a las 00:30 cuenta en `2026-08`; con una zona que adelanta el reloj a medianoche, el filtro de ese día no falla y cuenta lo del día |
| 4 · trazas en la consola | `Notificaciones/Hallazgo4ComandosSinTrazasTests.cs` | Con la base caída al migrar o durante el envío, el comando escribe un mensaje comprensible y termina con 1, sin traza ni datos de conexión |

```bash
dotnet test --filter "FullyQualifiedName~Hallazgo"
```

**Cada una falla sobre el código anterior a su corrección.** Para comprobarlo, se toma el commit
anterior a la corrección, se le ponen las pruebas del commit corregido y se ejecuta la del
hallazgo:

| Hallazgo | Commit de la corrección | Commit anterior |
|---|---|---|
| 1 | `a9094a4` | `a160350` (`practica-5`) |
| 2 | `30094f5` | `a9094a4` |
| 3 | `1bb3606` | `30094f5` |
| 4 | `39dfe60` | `594c115` (preparación sin cambio de comportamiento) |

```bash
git checkout a160350
git checkout a9094a4 -- tests
dotnet test --filter "FullyQualifiedName~Hallazgo1"    # falla: Failed 2
git checkout a9094a4
dotnet test --filter "FullyQualifiedName~Hallazgo1"    # pasa: Passed 2
```

(Igual con los demás. Antes de cambiar de commit, `git checkout -- tests` descarta las pruebas
copiadas. Al terminar, `git checkout main`.)

## Defectos

### Práctica 3 — máquina de estados de la Meta e integración

Cada defecto está plantado en su propio commit, hijo directo de `practica-3`, que solo cambia
código de producción (ningún archivo de pruebas), con la etiqueta `practica-3-defecto-N` y la
rama `p3-defecto-N` (las ramas `defecto-N` son de la Práctica 2). Su mensaje dice el archivo y la
línea que cambió. Sobre `practica-3` todas las pruebas pasan; sobre cada etiqueta de defecto, el
comando de [Pruebas](#pruebas) reporta las pruebas fallidas de la tabla:

```bash
git checkout practica-3-defecto-N
dotnet test
```

Las filas citadas son las de [`docs/maquina-de-estados.md`](docs/maquina-de-estados.md). Los
nombres de las pruebas son relativos a `tests/RastreadorHabitos.Tests/`.

| Defecto | Qué se plantó | Prueba que lo detecta | Comportamiento que comprueba |
|---|---|---|---|
| 1 | La primera prohibida, Pendiente → Completada, agregada a las transiciones permitidas de `TransicionesMeta.cs` | `Metas/TransicionesProhibidasMetaTests.Completar_MetaPendienteConAvanceSuficiente_SeRechazaYSiguePendiente` y `Metas/TransicionesProhibidasMetaTests.PendienteACompletada_SeRechazaYSiguePendiente(ejecutor: Dueno)` | Completar una meta Pendiente, aun con el avance suficiente, se rechaza y la meta sigue Pendiente |
| 2 | Completada → En progreso (por el dueño, con una fecha nueva) agregada a las transiciones permitidas: sale una transición del estado terminal | `Metas/EstadoTerminalMetaTests.Completada_EsTerminal_NingunaTransicionPermitidaSaleDeElla`, `Metas/EstadoTerminalMetaTests.Reactivar_MetaCompletada_SeRechazaYSigueCompletadaConSuFecha`, `Metas/EstadoTerminalMetaTests.MetaCompletada_NoSaleHaciaNingunEstado(hacia: EnProgreso, ejecutor: Dueno)` y `Metas/TransicionesProhibidasMetaTests.CompletadaAEnProgreso_SeRechazaYSigueCompletada(ejecutor: Dueno)` | Ninguna transición sale de Completada: reactivarla se rechaza y sigue Completada con su fecha |
| 3 | Eliminada la condición de la fila 1, Pendiente → En progreso («al menos un cumplimiento»): la condición queda en `true` | `Metas/CondicionesTransicionMetaTests.PendienteAEnProgreso_SinCumplimientos_SeRechazaYSiguePendiente` y `Metas/CondicionesTransicionMetaTests.AplicarTransicionesDelSistema_SinCumplimientosAntesDeVencer_LaMetaSiguePendiente` | Sin ningún cumplimiento, la meta no pasa a En progreso: el intento se rechaza y el sistema la deja Pendiente |
| 4 | Eliminada la consulta `tienePermiso` al crear un hábito en `HabitosService.cs`: el límite queda siempre en 20 | `Integracion/PermisoLimiteHabitosIntegracionTests.CrearHabitoSobreElLimite_SeRechazaConLaSolicitudPendienteYSePermiteTrasAprobarla` y `Integracion/PermisoLimiteHabitosIntegracionTests.CrearHabitoSobreElLimite_ConLaSolicitudRechazada_SigueRechazandose` | Con 10 hábitos, el 11.º se rechaza mientras la solicitud `LIMITE_HABITOS_AMPLIADO` no está aprobada (Pendiente o Rechazada) y se permite después de que un Administrador la aprueba |

### Práctica 2 — Gestión de permisos

Práctica 2, variante A. Cada defecto está plantado en su propio commit, hijo directo de
`practica-2`, que solo cambia código de Gestión de permisos (ningún archivo de pruebas), con la
etiqueta `practica-2-defecto-N` y la rama `defecto-N`. Sobre `practica-2` todas las pruebas
pasan; sobre cada etiqueta de defecto, el comando de [Pruebas](#pruebas) reporta las pruebas
fallidas de la tabla:

```bash
git checkout practica-2-defecto-N
dotnet test
```

Los nombres de las pruebas son relativos a `tests/RastreadorHabitos.Tests/GestionPermisos/`.

| Defecto | Qué se plantó | Prueba que lo detecta | Comportamiento que comprueba |
|---|---|---|---|
| 1 (RF-GP-06) | Aprobar admite «el estado no es Rechazada» en lugar de «el estado es Pendiente» | `TransicionProhibidaTests.Aprobar_SolicitudYaAprobada_SeRechazaYElEstadoNoCambia` y `TransicionProhibidaTests.Aprobar_SolicitudYaAplicada_SeRechazaYElEstadoNoCambia` | Aprobar otra vez una solicitud ya Aprobada o ya Aplicada se rechaza, y su estado y quién la aprobó no cambian |
| 2 (RF-GP-06) | Rechazada → Aplicada agregada a la tabla de transiciones | `TransicionProhibidaTests.MarcarAplicada_SolicitudRechazada_SeRechazaYElEstadoNoCambia` y `TransicionProhibidaTests.TransicionFueraDeLaTabla_NoEstaPermitida(desde: Rechazada, hacia: Aplicada)` | Una solicitud Rechazada no puede llegar a Aplicada: se rechaza y sigue Rechazada |
| 3 (RF-GP-07) | Eliminada la verificación de que nadie resuelve su propia solicitud | `ResolucionPropiaTests.Aprobar_SolicitudCreadaPorElMismoAdministrador_SeRechazaYSiguePendiente` y `ResolucionPropiaTests.Rechazar_SolicitudCreadaPorElMismoAdministrador_SeRechazaYSiguePendiente` | Un Administrador que aprueba o rechaza su propia solicitud recibe un rechazo y la solicitud sigue Pendiente |
| 4 (RF-GP-02) | La consulta de un Estándar filtra «el solicitante no es el usuario que consulta» | `ConsultaPendientesTests.ListarPendientes_ComoEstandar_DevuelveSusPropiasSolicitudes` y `ConsultaPendientesTests.ListarPendientes_ComoEstandar_NoDevuelveLasSolicitudesDeOtrosUsuarios` | Un Estándar ve sus propias solicitudes y no ve las de otros usuarios |
| 5 (RF-GP-06) | Aprobada → Pendiente agregada a la tabla de transiciones | `TransicionProhibidaTests.TransicionFueraDeLaTabla_NoEstaPermitida(desde: Aprobada, hacia: Pendiente)` | Aprobada → Pendiente está fuera de la tabla: no está permitida |
| 6 (RF-GP-04) | El rechazo ya no guarda el motivo | `TransicionValidaTests.Rechazar_SolicitudPendienteConMotivo_QuedaRechazadaYRegistraElMotivo` | Al rechazar con motivo la solicitud queda Rechazada y guarda el motivo escrito |

## Arquitectura

Monolito modular por proyectos sobre el diagrama de componentes de
[`Estructura.md`](Estructura.md): cada pieza del Core y del módulo de negocio es su propio
`.csproj`, de forma que una referencia de proyecto indebida no compila. Control de acceso no
conoce a Notificaciones: declara la interfaz `ISolicitudCorreoSaliente` y la Api la conecta
con la cola. Cada pieza guarda sus tablas en su propio esquema SQL (`ControlAcceso`,
`Notificaciones`, `GestionPermisos`, `Habitos`, `Metas`). El módulo de negocio solo habla con
Control de acceso (identidad y `tienePermiso`), y Metas depende de Hábitos, nunca al revés. Detalles en [`AGENTS.md`](AGENTS.md).
