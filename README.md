# Benailu Tech — Sistema de control de asistencia

Benailu Tech es un proyecto académico para gestionar trabajadores y sus marcaciones de asistencia. El repositorio contiene una API ASP.NET Core en C#, una aplicación Android desarrollada con .NET MAUI y scripts de base de datos para SQL Server.

> **Estado de esta versión:** la API permite administrar trabajadores y registrar/consultar marcaciones. La app Android permite solicitar permiso de cámara y capturar/previsualizar una fotografía. La app móvil todavía no envía marcaciones a la API y la captura no realiza reconocimiento facial. No se debe interpretar la fotografía como una identificación biométrica.

## Objetivo

Reducir el registro manual de entradas y salidas, centralizar la información de asistencia y facilitar su consulta administrativa. La solución está planteada para evolucionar hacia la identificación del trabajador desde un dispositivo Android compartido.

## Funcionalidades y estado

| Funcionalidad | Estado |
|---|---|
| Registrar, listar, buscar, modificar y desactivar trabajadores | Implementada en la API |
| Registrar ENTRADA/SALIDA con CI de prueba | Implementada en la API |
| Validar alternancia de ENTRADA y SALIDA | Implementada en la API |
| Consultar historial y filtrar marcaciones por fecha | Implementada en la API |
| Reporte de conteos de entradas y salidas por periodo | Implementado en la API |
| Capturar y previsualizar una fotografía desde Android | Implementada en la app |
| Reconocimiento facial y enrolamiento biométrico | Pendiente |
| Envío de marcaciones desde Android hacia la API | Pendiente |
| Autenticación y autorización | Pendientes |
| Cálculo de horas trabajadas, tardanzas y ausencias | Pendiente |

El reporte actual cuenta marcaciones; no calcula horas trabajadas, tardanzas ni ausencias. La marcación por CI es un mecanismo de prueba y no verifica la identidad de una persona.

## Tecnologías y requisitos

- Windows 10/11 recomendado para el entorno de desarrollo descrito.
- .NET SDK 10.0.
- Visual Studio 2022/2026 con las cargas de trabajo **ASP.NET y desarrollo web** y **Desarrollo de interfaz de usuario de aplicaciones .NET multiplataforma (MAUI)**.
- .NET MAUI workload para Android.
- Android SDK y un emulador Android o dispositivo físico.
- SQL Server (instancia local o remota) y SQL Server Management Studio (SSMS) o herramienta equivalente.
- Git.

Proyectos:
- API: `src/backend/SistemaAsistenciaAPI/SistemaAsistenciaAPI.csproj` (`net10.0`).
- Android: `src/mobile/BenailuTech/BenailuTech.csproj` (`net10.0-android`).
- Solución agregadora: `BenailuTech.slnx`.

## Instalación y ejecución

### 1. Clonar el repositorio

En PowerShell o una terminal:

```powershell
git clone https://github.com/Benjipacheco69/BENAILUTECHAR-.git
cd BENAILUTECHAR-
```

### 2. Preparar SQL Server

1. Inicia tu instancia de SQL Server.
2. Abre `src/database/01_crear_base_datos.sql` en SSMS.
3. Revisa el script y ejecútalo para crear la base `SistemaAsistencia` y sus tablas.
4. Si no deseas utilizar los datos de ejemplo, revisa y ajusta esa sección antes de ejecutar el script.

### 3. Configurar la conexión de la API

La API lee la cadena `ConnectionStrings:ConexionSQL`. Configúrala en el entorno local, sin guardar contraseñas en Git. Una opción es User Secrets:

```powershell
cd src/backend/SistemaAsistenciaAPI
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:ConexionSQL" "Server=localhost;Database=SistemaAsistencia;Trusted_Connection=True;TrustServerCertificate=True;"
```

Ajusta `Server`, autenticación y opciones de conexión según tu instancia de SQL Server. Si usas autenticación SQL, utiliza un secreto local y no publiques el usuario ni la contraseña.

### 4. Restaurar, compilar y ejecutar la API

Desde la carpeta raíz del repositorio:

```powershell
dotnet restore src/backend/SistemaAsistenciaAPI/SistemaAsistenciaAPI.csproj
dotnet build src/backend/SistemaAsistenciaAPI/SistemaAsistenciaAPI.csproj --configuration Release
dotnet run --project src/backend/SistemaAsistenciaAPI/SistemaAsistenciaAPI.csproj
```

El perfil local configurado utiliza:
- HTTPS: `https://localhost:7049`
- HTTP: `http://localhost:5241`

Comprueba la conexión a la base de datos en `/api/conexion`. En entorno Development también está disponible el documento OpenAPI en `/openapi/v1.json`. Los ejemplos de solicitudes están en `src/backend/SistemaAsistenciaAPI/SistemaAsistenciaAPI.http`.

### 5. Compilar y ejecutar la aplicación Android

Instala Android SDK y el workload MAUI. Desde la raíz del repositorio:

```powershell
dotnet workload install maui-android
dotnet restore src/mobile/BenailuTech/BenailuTech.csproj
dotnet build src/mobile/BenailuTech/BenailuTech.csproj -f net10.0-android
```

Abre `BenailuTech.slnx` en Visual Studio, selecciona el proyecto `BenailuTech` como proyecto de inicio y elige un emulador o dispositivo Android. Ejecuta la aplicación, concede el permiso de cámara y utiliza **Capturar rostro** para tomar una fotografía o **Repetir captura** para limpiar la vista previa.

**Limitación:** la app actual solo captura y muestra la fotografía. No reconoce a la persona, no guarda una plantilla biométrica y no registra una marcación en el servidor.

### 6. Ejecutar la solución desde Visual Studio

1. Abre `BenailuTech.slnx`.
2. Espera la restauración de paquetes NuGet.
3. Selecciona el proyecto que deseas ejecutar (`SistemaAsistenciaAPI` para el backend o `BenailuTech` para Android).
4. Configura la cadena de conexión antes de iniciar la API.
5. Para Android, inicia un emulador o conecta un dispositivo con depuración USB habilitada.

## Estructura del repositorio

```text
.
├── BenailuTech.slnx
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── docs/                         # Requisitos, arquitectura, planificación y manuales
├── src/
│   ├── backend/SistemaAsistenciaAPI/
│   ├── mobile/BenailuTech/
│   └── database/                 # Script de creación de la base de datos
├── tests/                        # Estructura reservada para pruebas
└── .github/workflows/             # Compilación automática del backend
```

## Pruebas y calidad

El workflow de GitHub Actions compila el backend para los cambios de la API. Los ejemplos HTTP permiten realizar comprobaciones funcionales manuales. Las carpetas de pruebas están preparadas, pero actualmente no hay una suite automatizada de pruebas unitarias, integración o extremo a extremo.

Antes de considerar el sistema listo para producción, deben implementarse y verificarse autenticación y autorización, protección de datos personales y biométricos, auditoría, manejo seguro de errores y pruebas automatizadas.

## Documentación

- [Visión y alcance](docs/vision-y-alcance.md)
- [Requisitos](docs/requisitos.md)
- [Arquitectura](docs/arquitectura.md)
- [Modelo de datos](docs/modelo-de-datos.md)
- [Planificación](docs/planificacion/planificacion.md)
- [Cronograma Gantt](docs/proyecto/GANTT.md)
- [Manual de instalación y ejecución](docs/manuales/instalacion-y-ejecucion.md)
- [Documentación de la API](docs/api/README.md)
- [Equipo y roles](docs/equipo/integrantes-y-roles.md)

## Seguridad

No utilices esta versión con datos personales o biométricos reales hasta implementar los controles de seguridad pendientes. Para reportar una vulnerabilidad, sigue las indicaciones de [SECURITY.md](SECURITY.md).
