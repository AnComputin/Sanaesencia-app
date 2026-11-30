
# 🌿 SanaEsencia App
### Bienestar y atención terapéutica en una aplicación móvil

![Android](https://img.shields.io/badge/Android-Kotlin-3DDC84) ![Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-4285F4) ![Spring](https://img.shields.io/badge/Backend-Spring%20Boot-6DB33F) ![MySQL](https://img.shields.io/badge/BD-MySQL%208-4479A1) ![Docker](https://img.shields.io/badge/Infraestructura-Docker-2496ED)

**Proyecto académico · Rama `develop`**

[El caso](#01--el-caso) · [Solución](#02--solución-propuesta) · [Capturas](#03--experiencia-de-usuario) · [Arquitectura](#04--arquitectura) · [Navegación](#05--flujos-de-navegación)



## 👥 Integrantes del equipo

| Integrante | Rol o aporte |
|---|---|
| **Anaís Riquelme** | infraestructura, Room, sesión e inyección de dependencias. |
| **Mark Toro** | autenticación, administración, roles y cierre de sesión. |
| **Valentina Guerrero** | Agenda, reservas, pagos de citas y Mis citas. |
| **Alejandra Núñez** | Inicio, Catálogo, Beneficiarios, portal Terapeuta, Juegos y documentación de módulos. |

## 01 · El caso

El Centro Integrativo SanaEsencia, ubicado en Los Vilos, es el contexto de este proyecto académico. SanaEsencia aborda la necesidad de centralizar el acceso a servicios terapéuticos y recursos de bienestar. Cuando la búsqueda de especialistas, la coordinación de citas y el acceso a productos se realizan por canales separados, la experiencia puede resultar fragmentada tanto para los usuarios como para los terapeutas.

El desafío consiste en ofrecer un entorno móvil que reúna estos procesos y facilite la organización de la atención, complementándola con actividades de bienestar.

**Objetivo:** facilitar el acceso a servicios, especialistas, citas y recursos de autocuidado desde una aplicación Android.

## 02 · Solución propuesta

SanaEsencia integra una interfaz móvil desarrollada con Kotlin y Jetpack Compose con un backend distribuido en microservicios Spring Boot. La aplicación contempla los siguientes módulos, identificados en el APK y en el diagrama de arquitectura:

| Módulo | Propósito |
|---|---|
| 👤 Usuarios | Registro, inicio de sesión y ficha de beneficiario. |
| 🌿 Catálogo | Consulta de servicios, especialidades y especialistas. |
| 📅 Agenda | Agendamiento, pantalla de pago, confirmación y consulta de citas. |
| 🧑‍⚕️ Terapeutas | Portal con pantallas presentes; acceso clínico y seguimiento bloqueados por falta de asignaciones y autorización persistidas. |
| 🛒 Tienda | Productos, detalle, carrito y pantalla de pago. |
| 🧘 Bienestar | Respiración guiada, pausa consciente, camino de bienestar, memorice y gato. |
| 🌤️ Clima | Consulta meteorológica mediante Open-Meteo. |
| ⚙️ Administración | Pantalla de inicio para administración. |

Las capturas confirman que los pagos de citas y tienda se presentan como simulación o demostración. Las actividades de bienestar son complementarias y no sustituyen atención profesional.

## 03 · Experiencia de usuario

Las siguientes capturas corresponden a la aplicación ejecutada en Android. Se seleccionaron pantallas representativas de los recorridos del usuario. Los pagos mostrados son simulados o de demostración.

### Acceso a la aplicación

| Bienvenida | Registro | Inicio de sesión |
| :---: | :---: | :---: |
| ![Bienvenida](docs/capturas/bienvenida.jpg) | ![Registro](docs/capturas/registro.jpg) | ![Inicio de sesión](docs/capturas/login.jpg) |

### Servicios y especialistas

| Inicio principal | Especialidades | Selección de especialista |
| :---: | :---: | :---: |
| ![Inicio principal](docs/capturas/inicio.jpg) | ![Especialidades](docs/capturas/especialidades.jpg) | ![Selección de especialista](docs/capturas/especialistas.jpg) |

### Reserva y gestión de citas

| Selección de modalidad y horario | Pago simulado | Cita confirmada |
| :---: | :---: | :---: |
| ![Selección de modalidad y horario](docs/capturas/agenda.jpg) | ![Pago simulado](docs/capturas/pago-cita.jpg) | ![Cita confirmada](docs/capturas/confirmacion-cita.jpg) |

| Mis atenciones |
| :---: |
| ![Mis atenciones](docs/capturas/mis-citas.jpg) |

### Tienda

| Catálogo de productos | Carrito | Compra de demostración confirmada |
| :---: | :---: | :---: |
| ![Catálogo de productos](docs/capturas/tienda.jpg) | ![Carrito](docs/capturas/carrito.jpg) | ![Compra de demostración confirmada](docs/capturas/compra.jpg) |

### Ubicación y bienestar

| Sede y clima | Espacio de bienestar | Respiración guiada |
| :---: | :---: | :---: |
| ![Sede y clima](docs/capturas/sede.jpg) | ![Espacio de bienestar](docs/capturas/bienestar.jpg) | ![Respiración guiada](docs/capturas/respiracion.jpg) |

| Memorice | Camino del bienestar |
| :---: | :---: |
| ![Memorice](docs/capturas/memorice.jpg) | ![Camino del bienestar](docs/capturas/camino.jpg) |

## 04 · Arquitectura

```mermaid
flowchart TD
    U[Usuario] --> UI
    subgraph Android[Aplicación Android · Kotlin / Jetpack Compose]
        UI[Interfaz Compose] --> NAV[Navigation Compose]
        NAV --> VM[ViewModels · StateFlow]
        AC[AppContainer · Inyección de dependencias] -.-> VM
        AC -.-> R
        VM --> R[Repositorios · Coordinación de datos]
        R --> LOCAL[(Room / SQLite · Caché)]
        R --> HTTP[Retrofit + OkHttp · AuthInterceptor · TokenManager]
    end
    R -->|Consulta de clima| METEO[Open-Meteo API]
    HTTP -->|REST /api| NG
    subgraph Docker[Backend · Docker]
        NG[Nginx · Proxy inverso]
        subgraph Spring[Microservicios Spring Boot]
            US[Usuarios :8081]
            CA[Catálogo :8082]
            TE[Terapeutas :8083]
            AG[Agenda :8084]
            TI[Tienda :8085]
        end
        NG --> US & CA & TE & AG & TI
        subgraph DB[MySQL 8 · Cinco bases de datos lógicas]
            DU[(sana_usuarios_db_app)]
            DC[(sana_catalogo_db_app)]
            DT[(sana_terapeutas_db_app)]
            DA[(sana_agenda_db_app)]
            DI[(sana_tienda_db_app)]
        end
        US --> DU
        CA --> DC
        TE --> DT
        AG --> DA
        TI --> DI
    end
    style Android fill:#f5eafa,stroke:#9b65b5,color:#252033
    style Docker fill:#e5f7f3,stroke:#389a89,color:#203b36
    style Spring fill:#fff1df,stroke:#d99b50,color:#45331f
    style DB fill:#e9f1ff,stroke:#6589bd,color:#243650
```


La interfaz Compose se conecta con los ViewModels y los repositorios, que coordinan datos locales y remotos. Room/SQLite permite persistencia local y caché; Retrofit y OkHttp realizan solicitudes REST, con AuthInterceptor y TokenManager para gestionar la autenticación. AppContainer proporciona dependencias. Nginx actúa como proxy inverso hacia los servicios del backend en Docker.

| Microservicio | Puerto | Base de datos lógica |
|---|---:|---|
| Usuarios | 8081 | `sana_usuarios_db_app` |
| Catálogo | 8082 | `sana_catalogo_db_app` |
| Terapeutas | 8083 | `sana_terapeutas_db_app` |
| Agenda | 8084 | `sana_agenda_db_app` |
| Tienda | 8085 | `sana_tienda_db_app` |

Los cinco esquemas lógicos se alojan en MySQL 8 según el diagrama entregado. Esta separación organiza las responsabilidades por dominio sin afirmar que existan cinco servidores físicos independientes.

## 05 · Flujos de navegación

Los siguientes diagramas representan recorridos funcionales basados en el APK y las capturas aportadas. Los recorridos de terapeuta y administración no se verificaron visualmente. El orden exacto y las condiciones de acceso deben contrastarse con Navigation Compose en la rama `develop`. El portal Terapeuta no permite consultar citas reales ni guardar notas clínicas.

### Acceso y módulos principales

```mermaid
flowchart TD
    A[Splash / Inicio] --> B[Login]
    A --> C[Registro]
    B --> D{Perfil}
    D --> E[Inicio usuario]
    D --> F[Inicio terapeuta]
    D --> G[Inicio administración]
    E --> H[Servicios y especialistas]
    E --> I[Mis citas]
    E --> J[Tienda]
    E --> K[Bienestar]
    E --> P[Beneficiarios]
    E --> Q[Sede y clima]
    F --> L[Portal con acceso clínico bloqueado]
```

### Reserva de atención

```mermaid
flowchart LR
    A[Especialidad / Servicio] --> B[Seleccionar especialista]
    B --> C[Seleccionar modalidad, fecha y horario]
    C --> P[Paciente o beneficiario]
    P --> D[Pago simulado]
    D --> E[Confirmación]
    E --> F[Mis citas]
```

### Tienda y actividades de bienestar

```mermaid
flowchart TD
    A[Inicio] --> B[Tienda]
    B --> C[Detalle producto]
    C --> D[Carrito]
    D --> E[Pantalla de pago]
    E --> L[Compra confirmada]
    A --> F[Bienestar]
    F --> G[Respiración guiada]
    F --> H[Pausa consciente]
    F --> I[Camino de bienestar]
    F --> J[Memorice]
    F --> K[Gato]
```

## 06 · Documentación técnica

## Tecnologías

### Aplicación Android

- Kotlin, Jetpack Compose y Material 3.
- MVVM con ViewModels y StateFlow.
- Kotlin Coroutines.
- Navigation Compose mediante grafos por módulo.
- Room/SQLite (versión 8) para caché local y respaldo offline.
- Retrofit 2.11.0 + OkHttp 4.12.0 + Gson para consumo REST de microservicios y API externa.
- Google Play Services Location + Android Geocoder en módulo de Sede/Ubicación.
- JaCoCo (`jacocoLogicaReport`) para medición de cobertura unitaria sobre lógica de negocio.
- Android SDK: compile/target 37; min SDK 24.
- AGP 9.3.3, Kotlin 2.2.10, Room 2.8.4 (versiones declaradas en el proyecto).

### Backend (Microservicios)

- Java 21 (compatible con ejecución local en JDK 17 mediante `-Djava.version=17`) + Spring Boot 4.2.0.
- 5 microservicios independientes con Spring Data JPA (`ddl-auto=validate`), MySQL 8.0, Flyway y seguridad JWT stateless (`JwtEncoder`/`JwtDecoder` HS256):
  - `usuarios-service` (`:8081`): registro, login, emisión JWT, bootstrap de admin y CRUD de beneficiarios.
  - `catalogo-service` (`:8082`): CRUD de especialidades y pausa de agenda.
  - `terapeutas-service` (`:8083`): CRUD de especialistas.
  - `agenda-service` (`:8084`): reserva y estado de citas con control de solapamiento por especialista y asignación de boxes 1–8.
  - `tienda-service` (`:8085`): CRUD de productos y registro transaccional de ventas con descuento de stock.
- Orquestación con Docker Compose (`backend/docker-compose.yml`), `backend/Dockerfile` y reverse proxy Nginx (`backend/nginx/default.conf`).
- JaCoCo (`jacoco-maven-plugin`) integrado en los 5 servicios.

> **Nota sobre pagos simulados:** Las operaciones de pago de citas y tienda registran la confirmación/venta en los microservicios y Room local, sin pasarela bancaria real.

## Consumo de API Externa

- En `app/src/main/java/com/example/sanaesenciaapp/data/remote/ClimaService.kt` (`OpenMeteoApi` + `ClimaRepository`), la app consume la API REST pública de **Open-Meteo** (`https://api.open-meteo.com/v1/forecast`) para mostrar el clima actual de la sede en Los Vilos (`UbicacionScreen.kt`), con estados de carga, error, reintento y recomendación de bienestar según código WMO.

## Organización del código

El código de aplicación está bajo `app/src/main/java/com/example/sanaesenciaapp/`:

- `data/room`: entidades, DAO, base de datos y migraciones.
- `data/repository`: acceso a datos y reglas de módulo.
- `viewmodel`: estado y lógica de presentación.
- `ui/views`: pantallas Compose agrupadas por flujo.
- `navigation`: `Navigation.kt` como NavHost raíz y grafos por módulo.
- `di`: contenedor y fábrica modular de ViewModels.

Room está en **versión 8**. `AppState` todavía comparte sesión y algunos datos de navegación; los ViewModels de Catálogo, Beneficiarios, Juegos y Tienda manejan estado propio en sus respectivos alcances. Las citas siguen el flujo de Agenda de Valentina.

## Funcionalidades por usuario

### Paciente

- Registro e inicio de sesión.
- Consultar especialidades y especialistas terapéuticos.
- Reservar una cita con modalidad, fecha y horario disponibles.
- Reservar para sí mismo o seleccionar un beneficiario asociado a su cuenta.
- Consultar y cancelar citas conforme a las reglas de Agenda.
- Usar los cinco juegos/pausas de bienestar.
- Consultar productos locales, mantener un carrito y completar un pago simulado.

### Administrador

- Gestionar modalidad y pausa de agendas de especialidades.
- Consultar ocupación de los ocho boxes.
- Crear productos de tienda, ajustar stock o retirarlos.

### Terapeuta

El portal conserva sus pantallas, pero los datos clínicos están **bloqueados**. No existe una relación persistida y autorizada entre la cuenta del terapeuta y `especialistaId`, ni una asignación persistida de pacientes. No se consultan citas reales ni se guardan notas clínicas.

## Módulos

- [Inicio](https://github.com/AnComputin/Sanaesencia-app/blob/develop/docs/modulos/inicio.md): bienvenida, acceso, Inicio y accesos a módulos.
- [Catálogo terapéutico](https://github.com/AnComputin/Sanaesencia-app/blob/develop/docs/modulos/catalogo.md): especialidades, especialistas, detalle y continuidad con Agenda.
- [Beneficiarios](https://github.com/AnComputin/Sanaesencia-app/blob/develop/docs/modulos/beneficiarios.md): alta, consulta, edición y aislamiento por titular.
- [Terapeuta](https://github.com/AnComputin/Sanaesencia-app/blob/develop/docs/modulos/terapeuta.md): alcance actual, bloqueo clínico y dependencias pendientes.
- [Juegos](https://github.com/AnComputin/Sanaesencia-app/blob/develop/docs/modulos/juegos.md): Respiración Guiada, Pausa Consciente, Memorice Zen, Gato Armónico y Camino del Bienestar.
- [Productos](https://github.com/AnComputin/Sanaesencia-app/blob/develop/docs/modulos/productos.md): catálogo separado, detalle, carrito y compra simulada.

## Implementación de la navegación

`Navigation.kt` inicia en Splash y declara Inicio/Home, y conecta grafos independientes para autenticación, catálogo, Agenda, Terapeuta, Juegos y Tienda. Las pantallas de módulo envían acciones por callbacks y los grafos controlan las rutas. El detalle de producto usa `producto_detalle/{productoId}`; el detalle del catálogo terapéutico usa `detalle_servicio/{especialidadId}`.

## Persistencia y fuentes de datos

- Los 5 microservicios Spring Boot + MySQL 8.0 son la fuente remota principal autenticada mediante JWT (`RetrofitClient`, `AuthInterceptor`, `TokenManager`).
- Room/SQLite local (versión 8) actúa como caché reactivo sincronizado con el servidor y respaldo de consulta.
- Beneficiarios se consultan y mutan limitados por el correo titular derivado de la sesión (tanto en `BeneficiarioController` mediante el `subject` del JWT como en las consultas locales del DAO).
- Las ventas de tienda se registran transaccionalmente en `tienda-service` descontando stock en MySQL y actualizando Room; el pago es simulado sin pasarela bancaria.
- Las citas se validan contra solapamiento de especialista y capacidad de 8 boxes físicos en `agenda-service` y Room.
- Las notas clínicas de Terapeuta no se persisten.

## Autenticación y seguridad

`SesionRepository` autentica contra `UsuarioRepository` y expone identidad sin entregar hashes a los módulos. La sesión es volátil. Los datos de beneficiarios se limitan al titular autenticado. El rol por sí solo no habilita acceso a datos clínicos: falta una asignación verificable cuenta-terapeuta-especialista-paciente. No se publican credenciales de prueba, tokens ni claves en este README.

## Estado de implementación

- **Implementados:** Inicio, Sede/Ubicación (GPS + Geocoder + Open-Meteo REST), catálogo terapéutico, Beneficiarios, Agenda con 8 boxes, Juegos, Tienda con ventas transaccionales, Panel Admin y 5 microservicios Spring Boot dockerizados detrás de Nginx.
- **Parcial / bloqueado por dependencia:** portal Terapeuta. Sus pantallas están presentes, pero la lectura clínica y edición permanecen deshabilitadas hasta tener relación y autorización persistidas.
- **Pagos e imágenes:** pasarela de pago simulada y catálogo visual con iconografía emoji.

## Instalación y ejecución

1. Abrir el proyecto en Android Studio y esperar la sincronización de Gradle.
2. Usar JDK compatible con el Gradle Wrapper del proyecto y Android SDK 37.
3. Ejecutar la app desde la configuración Android `app` en un emulador o dispositivo API 24+.

Desde PowerShell en la raíz:

```
.\gradlew.bat :app:assembleDebug
```

El APK debug queda en `app/build/outputs/apk/debug/`.

## Pruebas y cobertura

Comandos disponibles (Android):

```
.\gradlew.bat :app:compileDebugKotlin
.\gradlew.bat :app:testDebugUnitTest
.\gradlew.bat :app:jacocoLogicaReport
.\gradlew.bat :app:assembleDebug
```

El reporte de cobertura JaCoCo de la capa lógica queda en `app/build/reports/jacoco/jacocoLogicaReport/html/index.html`.

Comandos disponibles (Backend, en cada carpeta `backend/<servicio>` con MySQL 8.0 activo):

```
.\mvnw.cmd "-Djava.version=17" test
```

El reporte JaCoCo de cada microservicio queda en `backend/<servicio>/target/site/jacoco/index.html`.

## Contratos e integración

El documento [Contrato de integración modular](https://github.com/AnComputin/Sanaesencia-app/blob/develop/docs/CONTRATO-INTEGRACION-MODULOS.md) describe propiedad de archivos y coordinación del equipo. No se encontró un contrato API publicado. Para desbloquear Terapeuta se requiere:

- De Anaís: modelo persistido y migración no destructiva para asociación terapeuta-especialista y asignación de pacientes, con consultas aisladas.
- De Mark: si la autorización será remota, contrato autenticado de consulta de especialista, pacientes/citas y escritura de seguimiento.
- De Valentina: conservar el contrato de Agenda y confirmar los campos/estados que puede consumir Terapeuta cuando exista autorización.

No se inventan endpoints, DTO, permisos ni datos clínicos.

## Limitaciones conocidas

- La sesión no sobrevive al cierre de la app.
- Terapeuta no puede ver pacientes/citas ni guardar seguimiento hasta que exista relación y autorización persistidas.
- La tienda usa productos de ejemplo, imágenes emoji y pagos simulados; no hay servicios de fulfillment ni pasarela real.
- Los juegos guardan su estado en memoria del destino; al salir al hub, una nueva entrada inicia otra sesión.
- Los recursos de texto están en español; no se declaran traducciones a otros idiomas.

## Registro documental AL-07

- **Responsable:** Alejandra Núñez
- **Fecha:** 22-11-2026
- **Versión:** 1.0.0
- **Estado:** Documentación actualizada contra el código de la rama Ale.
- **Archivos:** este README y `docs/modulos/{inicio,catalogo,beneficiarios,terapeuta,juegos,productos}.md`. El contrato de integración preexistente se consultó y se dejó intacto.
- **Pruebas:** AL-07 no modificó código y no volvió a ejecutar Gradle. La suite completa reportada aquí (204 aprobadas) corresponde a la validación AL-06 ejecutada con compile y assemble; no es una ejecución de AL-07.
- **Revisión:** documentación de Room 8, datos demostrativos, ausencia de backend (referencia histórica del registro AL-07), pagos simulados, restricciones de Terapeuta y dependencias de integración comprobada contra los archivos actuales.

> El registro AL-07 se conserva como antecedente histórico de la rama Ale. Las versiones y resultados de pruebas se reproducen del README original; no se han verificado nuevamente en develop.

## 07 · Repositorio y demostración

Repositorio: [Sanaesencia-app](https://github.com/AnComputin/Sanaesencia-app)

Rama de referencia: `develop`.

```bash
git clone -b develop https://github.com/AnComputin/Sanaesencia-app.git
```

Para la demostración, ejecutar la aplicación en un dispositivo Android o emulador con acceso al backend correspondiente y utilizar cuentas de prueba. Evitar exponer credenciales o datos personales en las capturas.

## 08 · Conclusión

SanaEsencia propone una experiencia unificada de acceso a servicios terapéuticos, gestión de citas, tienda y actividades de bienestar. Su arquitectura modular separa la interfaz móvil, el acceso a datos y los servicios de negocio, favoreciendo la organización y el mantenimiento del sistema.

---

---

**🌿 SanaEsencia App · Tecnología al servicio del bienestar**
