# 🚗 WheelsUIS

**WheelsUIS** es una aplicación móvil de carro compartido para la comunidad de la **Universidad Industrial de Santander (UIS)**. Conecta a estudiantes conductores (en carro o moto) con estudiantes pasajeros que necesitan transporte entre la universidad y los barrios cercanos.

- **Backend:** Spring Boot 3.5 (Java 17) + PostgreSQL — carpeta [`GestionWheels/`](GestionWheels)
- **App móvil:** React Native con Expo SDK 54 — carpeta [`frontend/`](frontend)
- **Despliegue:** backend en **Render** (Docker), base de datos en **Neon** (PostgreSQL)

---

## 📋 Tabla de contenido

- [Funcionalidades](#-funcionalidades)
- [Arquitectura](#-arquitectura)
- [Tecnologías](#-tecnologías)
- [Estructura del proyecto](#-estructura-del-proyecto)
- [Modelo de datos](#-modelo-de-datos)
- [Requisitos previos](#-requisitos-previos)
- [Ejecución local](#-ejecución-local)
- [Despliegue](#-despliegue)
- [API REST](#-api-rest)
- [WebSocket (chat y notificaciones)](#-websocket-chat-y-notificaciones)
- [Equipo](#-equipo)

---

## ✨ Funcionalidades

### Usuarios
- Registro como **conductor** o **pasajero** usando correo institucional **`@correo.uis.edu.co`** (validado en la app).
- **Aprobación manual de cuentas:** al registrarse, el usuario queda en estado `REVISION` y se envía un correo al administrador con botones para **aceptar** o **rechazar** la cuenta.
- Inicio de sesión con correo y contraseña.
- Perfil de usuario.

### Conductores
- Registro de vehículo: placa, marca, modelo y tipo (`COCHE` o `MOTO`).
- Creación de viajes a partir de **rutas predefinidas** (patrón *Builder/Director*):
  - Universidad → Barrio Mutis
  - Universidad → Barrio La Cumbre
  - Barrio Mutis → Universidad
  - Barrio La Cumbre → Universidad
- Los cupos se asignan según el vehículo: **4 en carro**, **1 en moto**. La hora de salida se fija 15 minutos después de crear el viaje.
- Iniciar, cancelar y finalizar viajes.
- Historial de viajes realizados.

### Pasajeros
- Búsqueda de viajes disponibles y reserva de cupo.
- Consulta del viaje actual (se actualiza cada 4 segundos) y del historial.
- Cancelación de la reserva.

### Durante el viaje
- **Chat en tiempo real** entre conductor y pasajeros de cada viaje (WebSocket + STOMP).
- **Notificaciones** en tiempo real a los pasajeros.
- **Comentarios** sobre los viajes.
- Inicio automático del viaje cuando se llenan los cupos a la hora de salida o cuando pasan 2 minutos desde la hora programada.

### Ciclo de vida de un viaje

```
CREADO ──▶ ENCURSO ──▶ FINALIZADO
   │
   └──────▶ CANCELADO
```

---

## 🏗 Arquitectura

```
┌──────────────────────┐   HTTPS (REST / Axios)   ┌────────────────────────┐   JDBC   ┌──────────────────┐
│  App React Native    │ ───────────────────────▶ │  API Spring Boot       │ ───────▶ │  PostgreSQL      │
│  (Expo)              │ ◀─────────────────────── │  (Render, Docker)      │ ◀─────── │  (Neon)          │
│                      │   WSS (STOMP + SockJS)   │                        │          └──────────────────┘
│                      │ ◀──────────────────────▶ │  /chats                │   SMTP
└──────────────────────┘                          └────────────────────────┘ ───────▶ Brevo (correos)
```

---

## 🛠 Tecnologías

### Backend (`GestionWheels/`)
| Tecnología | Uso |
|---|---|
| Java 17 | Lenguaje |
| Spring Boot 3.5.7 | Framework principal |
| Spring Web | API REST |
| Spring Data JPA / Hibernate | Persistencia |
| Spring WebSocket (STOMP + SockJS) | Chat y notificaciones en tiempo real |
| Spring Mail + Brevo | Correo de aprobación de usuarios |
| PostgreSQL (Neon) | Base de datos |
| Lombok | Reducción de código repetitivo |
| Gradle | Construcción y dependencias |
| Docker + Render | Despliegue |

### App móvil (`frontend/`)
| Tecnología | Uso |
|---|---|
| React Native 0.81 + React 19 | Interfaz móvil |
| Expo SDK 54 | Entorno de desarrollo y ejecución |
| React Navigation 7 (stack y bottom tabs) | Navegación |
| Axios | Consumo de la API REST |
| @stomp/stompjs + sockjs-client | Chat en tiempo real |
| AsyncStorage | Persistencia de la sesión |
| DateTimePicker, Picker, Vector Icons | Componentes de UI |

---

## 📁 Estructura del proyecto

```
WheelsUIS/
├── GestionWheels/                         # Backend Spring Boot
│   ├── src/main/java/com/example/demo/
│   │   ├── builder/ViajeDirector.java     # Construcción de viajes predefinidos
│   │   ├── config/WebSocketConfig.java    # Broker STOMP y endpoint /chats
│   │   ├── DTO/                           # Login, CrearViaje, CancelarViajeDTO, ...
│   │   ├── model/                         # Entidades JPA y enums
│   │   ├── repository/                    # Repositorios JPA
│   │   ├── rest/                          # Controladores REST y de mensajería
│   │   ├── service/                       # Lógica de negocio, correo y notificaciones
│   │   └── GestionWheelsApplication.java
│   ├── src/main/resources/application.properties
│   ├── build.gradle
│   ├── Dockerfile
│   └── render.yaml
│
└── frontend/                              # App React Native (Expo)
    ├── App.js                             # Navegación principal
    ├── context/AuthContext.js             # Sesión del usuario
    ├── services/                          # api.js, urls.js, ViajeService, ...
    ├── pages/                             # Pantallas
    │   ├── Login.js, RegistroUsuario.js, Perfil.js
    │   ├── HomeConductor.js, CrearViaje.js, RegistrarVehiculo.js, MisVehiculos.js
    │   ├── HomePasajero.js, BuscarViaje.js
    │   ├── ViajeActivo.js, ViajeEnCurso.js, ViajeActivoPasajero.js, ViajeEnCursoPasajero.js
    │   ├── HistorialViajes.js
    │   └── chat.js
    ├── utils/AlertService.js
    └── assets/
```

---

## 🗄 Modelo de datos

| Entidad | Descripción |
|---|---|
| `Usuario` | Datos base: nombre, código, celular, correo, contraseña, estado (`REVISION`/`ACEPTADO`/`RECHAZADO`) y tipo. Usa herencia `JOINED`. |
| `Conductor` | Hereda de `Usuario`. Tiene un vehículo, un viaje actual y su lista de viajes. |
| `Pasajero` | Hereda de `Usuario`. Tiene un viaje actual y su historial de viajes. |
| `Vehiculo` | Placa, marca, modelo y tipo (`COCHE`/`MOTO`). |
| `Viaje` | Conductor, pasajeros, cupos máximos, origen, destino, hora de salida, estado, comentarios y chat. |
| `Chat` / `Mensaje` | Un chat por viaje con sus mensajes. |
| `Comentario` | Comentario de un usuario sobre un viaje. |

---

## ✅ Requisitos previos

- **JDK 17**
- **Node.js 18+** y **npm**
- Una base de datos **PostgreSQL** (local o en la nube, por ejemplo Neon)
- **Expo Go** en el celular, o un emulador Android / simulador iOS
- *(Opcional)* Una cuenta de **Brevo** u otro servidor SMTP para los correos de aprobación

---

## 🚀 Ejecución local

### 1. Clonar el repositorio

```bash
git clone https://github.com/Julian0125/WheelsUIS.git
cd WheelsUIS
```

### 2. Backend

Configura `GestionWheels/src/main/resources/application.properties` con tus propios datos:

```properties
spring.application.name=GestionWheels
server.port=8080

spring.datasource.url=jdbc:postgresql://localhost:5432/wheels
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_CONTRASEÑA
spring.datasource.driver-class-name=org.postgresql.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

spring.jackson.time-zone=America/Bogota
spring.jpa.properties.hibernate.jdbc.time_zone=America/Bogota

spring.mail.host=smtp-relay.brevo.com
spring.mail.port=587
spring.mail.username=TU_CORREO
spring.mail.password=TU_CLAVE_SMTP
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

> 🔒 **No subas credenciales reales al repositorio.** Lo recomendable es leerlas de variables de entorno, por ejemplo `spring.datasource.password=${DB_PASSWORD}`, y configurarlas en Render.

Ejecuta el servidor:

```bash
cd GestionWheels
./gradlew bootRun        # En Windows: gradlew.bat bootRun
```

La API queda disponible en `http://localhost:8080`. Las tablas se crean automáticamente (`ddl-auto=update`).

> ℹ️ Los enlaces de aprobación del correo apuntan a `https://wheelsuis.onrender.com` (definido en `EmailService.java`). Si trabajas en local, cámbialos por tu URL.

### 3. App móvil

```bash
cd frontend
npm install
```

La URL del backend se define en `frontend/services/urls.js`. Por defecto apunta al servidor en Render:

```js
export const HTTP_BASE_URL = "https://wheelsuis.onrender.com";
export const WS_URL = "wss://wheelsuis.onrender.com/chats";
```

Para usar tu backend local, reemplázala por la IP de tu computador (no `localhost`, porque el celular no la reconoce):

```js
export const HTTP_BASE_URL = "http://192.168.X.X:8080";
export const WS_URL = "ws://192.168.X.X:8080/chats";
```

Inicia la app:

```bash
npm start          # Abre Expo; escanea el QR con Expo Go
npm run android    # Emulador Android
npm run ios        # Simulador iOS (macOS)
```

---

## ☁️ Despliegue

El backend está desplegado en **Render** con el `Dockerfile` incluido:

1. Compila el proyecto con `gradle:8.5-jdk17` (`gradle clean build -x test`).
2. Ejecuta el `.jar` sobre `amazoncorretto:17-alpine-jdk` en el puerto `8080`.

URL de producción: **https://wheelsuis.onrender.com**

> ⏱️ En el plan gratuito de Render el servidor se suspende por inactividad, así que la primera petición puede tardar en responder. Por eso la app usa un *timeout* de 40 segundos.

---

## 📡 API REST

URL base: `https://wheelsuis.onrender.com` (o `http://localhost:8080` en local)

### Usuarios — `/usuario`
| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/usuario/registrar` | Registra un usuario (queda en revisión) y envía el correo de aprobación |
| `POST` | `/usuario/login` | Inicia sesión con `correo` y `contraseña` |
| `GET` | `/usuario/listarUsuario` | Lista todos los usuarios |
| `GET` | `/usuario/aprobar?token=` | Aprueba una cuenta (enlace del correo) |
| `GET` | `/usuario/rechazar?token=` | Rechaza una cuenta (enlace del correo) |

<details>
<summary>Ejemplo de registro</summary>

```json
{
  "nombre": "Ana Pérez",
  "codigo": 2201234,
  "celular": 3001234567,
  "correo": "ana.perez@correo.uis.edu.co",
  "contraseña": "********",
  "tipo": "PASAJERO"
}
```
</details>

### Conductores y pasajeros
| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/api/conductor/listar` | Lista los conductores |
| `GET` | `/api/pasajero/listarPasajeros` | Lista los pasajeros |

### Vehículos — `/vehiculos`
| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/vehiculos/registrar/{idConductor}` | Registra el vehículo de un conductor |
| `GET` | `/vehiculos/conductor/{idConductor}` | Obtiene el vehículo de un conductor |

### Viajes — `/viaje`
| Método | Endpoint | Descripción |
|---|---|---|
| `GET` | `/viaje/rutas-predefinidas?idConductor=` | Rutas disponibles para el conductor |
| `POST` | `/viaje/crear/{tipo}?idConductor=` | Crea un viaje predefinido (`tipo`: `mutis` o `cumbre`) y su chat |
| `POST` | `/viaje/aceptar?idViaje=&idPasajero=` | El pasajero toma un cupo |
| `PUT` | `/viaje/{idViaje}/iniciar` | Inicia el viaje |
| `POST` | `/viaje/{idViaje}/cancelar` | Cancela el viaje (conductor) o la reserva (pasajero). Body: `{ "idUsuario", "tipo" }` |
| `POST` | `/viaje/finalizar/{idViaje}/{idConductor}` | Finaliza el viaje |
| `GET` | `/viaje/conductor/{idConductor}/historial` | Historial del conductor |
| `GET` | `/viaje/pasajero/{idPasajero}/actual` | Viaje en curso del pasajero |
| `GET` | `/viaje/pasajero/{idPasajero}/historial` | Historial del pasajero |

### Comentarios — `/comentario`
| Método | Endpoint | Descripción |
|---|---|---|
| `POST` | `/comentario/viaje/{idViaje}` | Agrega un comentario a un viaje |

---

## 🔌 WebSocket (chat y notificaciones)

| Elemento | Valor |
|---|---|
| Endpoint (SockJS) | `/chats` |
| Prefijo de envío | `/app` |
| Enviar mensaje | `/app/chat.enviar` |
| Mensajes de un viaje | `/topic/viaje/{idViaje}` |
| Notificaciones del pasajero | `/topic/notificaciones/{idPasajero}` |

Cada mensaje se guarda en la base de datos y se reenvía a todos los suscritos al viaje.

---

## 👥 Equipo

| Nombre | GitHub |
|---|---|
| Julian | [@Julian0125](https://github.com/Julian0125) |
| Alejandra | [@Aljrf06](https://github.com/Aljrf06). |

Proyecto académico — **Universidad Industrial de Santander**, Bucaramanga, 2026.
