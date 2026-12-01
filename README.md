# 🚗 WheelsUIS — Plataforma de movilidad universitaria

WheelsUIS es una aplicación móvil de transporte compartido desarrollada para la comunidad de la Universidad Industrial de Santander (UIS). Su propósito es conectar a estudiantes que cuentan con vehículo propio con estudiantes que necesitan desplazarse entre la universidad y sectores cercanos.

La plataforma permite organizar viajes, reservar cupos, gestionar vehículos y mantener comunicación entre conductores y pasajeros durante los desplazamientos.

**[Ver aplicación](https://wheels-uis.vercel.app)**

**Backend:** [https://wheelsuis.onrender.com](https://wheelsuis.onrender.com)

---

## ✨ Funcionalidades

### Gestión de usuarios
- Registro de estudiantes como conductores o pasajeros.
- Validación de correo institucional de la UIS.
- Aprobación o rechazo de cuentas mediante revisión administrativa.
- Inicio de sesión y gestión del perfil de usuario.

### Funcionalidades para conductores
- Registro y administración de vehículos.
- Creación de viajes mediante rutas predefinidas.
- Configuración automática de cupos según el vehículo.
- Inicio, cancelación y finalización de viajes.
- Consulta del historial de viajes.

### Funcionalidades para pasajeros
- Consulta de viajes disponibles.
- Reserva de cupos en viajes publicados.
- Consulta del estado del viaje actual.
- Cancelación de reservas.
- Consulta del historial de viajes.

### Comunicación durante los viajes
- Chat en tiempo real entre conductores y pasajeros.
- Notificaciones relacionadas con los viajes.
- Registro de mensajes y comentarios.
- Actualización del estado de los viajes.

---

## 🏗️ Arquitectura del sistema

WheelsUIS utiliza una arquitectura cliente-servidor. La aplicación móvil consume los servicios REST del backend y establece conexiones WebSocket para permitir la comunicación en tiempo real.

```text
┌─────────────────────────┐
│   Aplicación móvil      │
│   React Native + Expo   │
└────────────┬────────────┘
             │
       HTTPS / REST
       WebSocket
             │
             ▼
┌─────────────────────────┐
│      Backend API        │
│   Java + Spring Boot    │
│                         │
│ Controllers / Services  │
│ Repositories / Models   │
└────────────┬────────────┘
             │
           JDBC
             │
             ▼
┌─────────────────────────┐
│      PostgreSQL         │
│       Neon              │
└─────────────────────────┘
```

### Infraestructura y despliegue

- **Frontend móvil:** React Native con Expo.
- **Backend:** Spring Boot desplegado en Render.
- **Base de datos:** PostgreSQL alojado en Neon.
- **Comunicación en tiempo real:** WebSocket mediante STOMP y SockJS.
- **Correo electrónico:** integración SMTP mediante Brevo.

---

## 🛠️ Tecnologías utilizadas

### Backend

| Tecnología | Utilidad |
|---|---|
| Java 17 | Lenguaje de programación |
| Spring Boot 3.5 | Framework backend |
| Spring Web | Construcción de API REST |
| Spring Data JPA | Persistencia de datos |
| Hibernate | Mapeo objeto-relacional |
| PostgreSQL | Base de datos relacional |
| Spring WebSocket | Comunicación en tiempo real |
| STOMP y SockJS | Mensajería entre usuarios |
| Spring Mail | Envío de correos electrónicos |
| Gradle | Gestión de dependencias |
| Docker | Contenedorización |

### Aplicación móvil

| Tecnología | Utilidad |
|---|---|
| React Native | Desarrollo de la aplicación móvil |
| React 19 | Construcción de interfaces |
| Expo SDK 54 | Entorno de desarrollo móvil |
| React Navigation | Navegación entre pantallas |
| Axios | Consumo de servicios REST |
| AsyncStorage | Persistencia de información local |
| STOMP.js | Comunicación mediante WebSocket |
| SockJS Client | Conexiones de mensajería |

---

## 📁 Estructura del proyecto

```text
WheelsUIS/
│
├── GestionWheels/                 # Backend Spring Boot
│   ├── src/main/java/com/example/demo/
│   │   ├── builder/               # Construcción de viajes
│   │   ├── config/                # Configuraciones
│   │   ├── DTO/                   # Objetos de transferencia
│   │   ├── model/                 # Entidades y modelos
│   │   ├── repository/            # Acceso a datos
│   │   ├── rest/                  # Controladores y endpoints
│   │   ├── service/               # Lógica de negocio
│   │   └── GestionWheelsApplication.java
│   │
│   ├── src/main/resources/
│   ├── build.gradle
│   └── Dockerfile
│
└── frontend/                      # Aplicación React Native
    ├── App.js
    ├── context/                   # Gestión de sesión
    ├── services/                  # Comunicación con backend
    ├── pages/                     # Pantallas de la aplicación
    ├── utils/                     # Utilidades
    └── assets/                    # Recursos gráficos
```

---

## 🗄️ Modelo de datos

El sistema utiliza entidades relacionadas para representar los usuarios, vehículos y viajes.

| Entidad | Descripción |
|---|---|
| Usuario | Información general y estado de aprobación. |
| Conductor | Usuario encargado de ofrecer viajes. |
| Pasajero | Usuario que solicita y reserva cupos. |
| Vehículo | Información del vehículo registrado. |
| Viaje | Datos del desplazamiento, conductor, pasajeros y estado. |
| Chat | Conversación asociada a un viaje. |
| Mensaje | Mensajes enviados durante la conversación. |
| Comentario | Observaciones relacionadas con los viajes. |

---

## 🚀 Instalación y ejecución local

### Requisitos previos

- Java JDK 17.
- Node.js 18 o superior.
- npm.
- PostgreSQL.
- Expo Go o emulador Android.
- Gradle Wrapper incluido en el proyecto.

### 1. Clonar el repositorio

```bash
git clone https://github.com/Julian0125/WheelsUIS.git

cd WheelsUIS
```

### 2. Configurar el backend

Ingresar a la carpeta:

```bash
cd GestionWheels
```

Configurar la conexión a PostgreSQL en `src/main/resources/application.properties`:

```properties
spring.application.name=GestionWheels
server.port=8080

spring.datasource.url=jdbc:postgresql://localhost:5432/wheels
spring.datasource.username=TU_USUARIO
spring.datasource.password=TU_CONTRASEÑA

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Para utilizar las funcionalidades de correo electrónico, también es necesario configurar las credenciales SMTP.

**Importante:** no publique contraseñas, tokens ni credenciales reales en el repositorio.

Ejecutar el backend:

```bash
# Windows
gradlew.bat bootRun

# Linux / macOS
./gradlew bootRun
```

El servidor estará disponible en:

```text
http://localhost:8080
```

### 3. Configurar la aplicación móvil

Abrir otra terminal y ejecutar:

```bash
cd frontend

npm install
```

Configurar la dirección del backend en:

```text
frontend/services/urls.js
```

Para utilizar el backend local, se debe configurar la IP de la computadora cuando se ejecuta desde un dispositivo físico. En el emulador Android se puede utilizar `10.0.2.2` como dirección del equipo anfitrión.

Ejecutar la aplicación:

```bash
npm start
```

También se puede utilizar:

```bash
npm run android
```

Para abrirla mediante Expo Go, escanear el código QR generado por el servidor de desarrollo.

---

## 📡 API REST

El backend expone servicios para gestionar las diferentes funcionalidades de la aplicación.

| Recurso | Operaciones principales |
|---|---|
| `/usuario` | Registro, inicio de sesión y aprobación de usuarios. |
| `/api/conductor` | Consulta de conductores. |
| `/api/pasajero` | Consulta de pasajeros. |
| `/vehiculos` | Registro y consulta de vehículos. |
| `/viaje` | Creación, consulta, reserva y gestión de viajes. |
| `/comentario` | Registro de comentarios sobre viajes. |

La API utiliza métodos HTTP como GET, POST y PUT para realizar las operaciones correspondientes.

---

## 💬 Comunicación en tiempo real

La aplicación incorpora WebSocket mediante STOMP y SockJS para permitir la comunicación entre los participantes de un viaje.

| Elemento | Configuración |
|---|---|
| Endpoint | `/chats` |
| Prefijo de envío | `/app` |
| Envío de mensajes | `/app/chat.enviar` |
| Mensajes del viaje | `/topic/viaje/{idViaje}` |
| Notificaciones | `/topic/notificaciones/{idPasajero}` |

Los mensajes se gestionan desde el backend y se distribuyen a los usuarios conectados a la conversación correspondiente.

---

## ☁️ Despliegue

El proyecto cuenta con infraestructura desplegada en servicios externos:

- **Backend:** Render, utilizando Docker.
- **Base de datos:** PostgreSQL mediante Neon.
- **Aplicación web:** [wheels-uis.vercel.app](https://wheels-uis.vercel.app).

La disponibilidad del backend puede depender del estado del servicio de alojamiento.

---

## 🎓 Contexto académico

WheelsUIS fue desarrollado como proyecto académico en la **Universidad Industrial de Santander (UIS)**, en el marco de Ingeniería de Sistemas.

Durante su desarrollo se aplicaron conocimientos de:

- Programación orientada a objetos.
- Desarrollo de aplicaciones móviles.
- Desarrollo backend con Spring Boot.
- Diseño y gestión de bases de datos relacionales.
- Arquitectura cliente-servidor.
- Desarrollo de servicios REST.
- Comunicación en tiempo real mediante WebSocket.
- Integración de tecnologías frontend y backend.

---

## 👥 Equipo de desarrollo

| Integrante | GitHub |
|---|---|
| Oscar Julián Rondon | [@Julian0125](https://github.com/Julian0125) |
| Alejandra | [@Aljrf06](https://github.com/Aljrf06) |

**Proyecto académico — Universidad Industrial de Santander.**

---

<p align="center">
  Desarrollado con React Native, Spring Boot y PostgreSQL.
</p>
