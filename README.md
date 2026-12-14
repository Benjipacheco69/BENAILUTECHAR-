# BENAILUTECHAR — Sistema móvil de control de asistencia

BENAILUTECHAR es un proyecto académico de control de asistencia para trabajadores. La versión mejorada **BenailuTech v3** incorpora una aplicación Android con reconocimiento facial local, verificación mediante PIN de respaldo, registro de llegada/salida y un panel para consultar y exportar asistencias.

> **Estado actual:** la revisión v3 se realizó sobre el paquete `BenailuTech-v3.zip` entregado por el equipo y las capturas de ejecución. La v3 utiliza SQLite local en el dispositivo. No debe confundirse con el prototipo anterior de API ASP.NET Core y SQL Server que permanece en `src/backend/`; en el paquete v3 revisado no se comprobó sincronización con esa API ni con SQL Server.

## 1. Objetivo

Facilitar el registro de asistencia mediante un teléfono Android, utilizando reconocimiento facial como método principal de verificación y un PIN como respaldo. El sistema permite consultar los registros y exportar un reporte CSV.

## 2. Funcionalidades identificadas en BenailuTech v3

| Funcionalidad | Estado de revisión |
|---|---|
| Pantalla de acceso por ID | Visible en captura |
| Formulario de creación de cuenta | Visible en captura |
| Registro facial a partir de tres fotografías | Implementación descrita en el paquete; falta evidencia de un enrolamiento completado |
| Validación y rechazo de foto no válida | Diálogo de rechazo y opción de reintento observados |
| Verificación facial | Indicador de servicio facial activo en pantalla; faltan pruebas completas de aceptación y rechazo |
| PIN de respaldo | Implementación descrita en el paquete; falta evidencia del flujo ejecutado |
| Llegada y salida | Controles e historial con llegada/salida visibles; falta repetir y verificar el ciclo completo |
| Salida por emergencia y motivo | Registro identificado como emergencia visible en historial |
| Consulta de historial | Filas de asistencia visibles en panel |
| Actualización del rostro | Control visible en panel |
| Exportación CSV | Archivo `asistencia_20261214_0300.csv` visible en hoja de compartir de Android |
| Panel de administración | Control de exportación visible; faltan pruebas de permisos con distintas cuentas |

## 3. Arquitectura de la versión v3

La versión v3 revisada está centrada en una aplicación .NET MAUI para Android con procesamiento facial local mediante ONNX Runtime y persistencia SQLite en el propio dispositivo.

Componentes identificados en el paquete:

- **Interfaz MAUI:** pantallas de acceso, creación de cuenta y panel de asistencia.
- **FaceService:** coordina la captura, el enrolamiento y la verificación facial.
- **FaceCore:** concentra el procesamiento facial.
- **Modelos ONNX:** detección SCRFD y extracción de características MobileFaceNet.
- **ONNX Runtime:** ejecuta los modelos de inferencia.
- **Db / SQLite:** persiste cuentas, plantillas faciales y registros de asistencia.
- **PIN:** método alternativo de verificación cuando el rostro no puede utilizarse.

Flujo general:

`Crear cuenta → capturar tres fotografías → generar plantilla → ingresar con ID → marcar llegada/salida → verificar rostro o PIN → guardar en SQLite → consultar historial/exportar CSV`

## 4. Tecnologías

- C# y .NET MAUI.
- Android.
- ONNX Runtime.
- Detección facial SCRFD.
- MobileFaceNet para representación facial.
- SQLite para almacenamiento local.
- CSV para exportación de registros.

Los requisitos exactos de SDK, dispositivo y compilación deben comprobarse con el contenido del paquete v3 y el entorno de desarrollo utilizado por el equipo.

## 5. Estructura del repositorio

```text
.
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── SECURITY.md
├── docs/
│   ├── arquitectura/
│   ├── api/
│   ├── diagramas/
│   ├── manuales/
│   │   ├── instalacion-y-ejecucion.md
│   │   └── MANUAL_USUARIO_V3.md
│   ├── presentacion/
│   │   └── PRESENTACION_DEFENSA.md
│   ├── proyecto/
│   └── QA_ACCEPTANCE_REPORT.md
├── proyecto-actualizado/
│   └── README.md
├── src/
│   ├── backend/       # Prototipo anterior ASP.NET Core
│   ├── database/      # Script anterior SQL Server
│   └── mobile/        # Prototipo MAUI anterior
└── tests/
```

**Paquete v3:** el ZIP recibido debe conservarse sin editar y agregarse como `proyecto-actualizado/BenailuTech-v3.zip`. En esta actualización se documentó el destino, pero el binario ZIP todavía debe cargarse en GitHub; no se declara incorporado mientras no aparezca en esa ruta.

## 6. Instalación y ejecución

El procedimiento reproducible de instalación, configuración y ejecución debe seguir el paquete v3 y sus archivos de proyecto. Consultar el [manual de usuario v3](docs/manuales/MANUAL_USUARIO_V3.md) para el uso funcional de la aplicación.

El prototipo anterior tiene guías separadas para su API SQL Server. Esas instrucciones no deben aplicarse a la base SQLite local de v3.

## 7. QA y evidencias

Se incorporó un informe preliminar basado en cinco capturas proporcionadas por el equipo. Las capturas muestran la pantalla inicial, el formulario de cuenta, rechazo de foto no válida, panel/historial y hoja de compartir con un archivo CSV.

**Dictamen actual:** aceptación parcial. Las capturas demuestran la presentación de esos estados, pero no sustituyen pruebas completas de enrolamiento, reconocimiento correcto/incorrecto, PIN, persistencia, permisos o restauración.

Consultar [QA & Acceptance Report](docs/QA_ACCEPTANCE_REPORT.md). Las imágenes originales todavía deben copiarse a `docs/evidencias/qa/` para que queden versionadas y visibles para los evaluadores.

## 8. Limitaciones y riesgos conocidos

- No se observó detección de vivacidad; existe riesgo de suplantación con una fotografía o pantalla.
- El panel se abre con ID; es necesario fortalecer la autenticación y proteger las operaciones administrativas.
- SQLite es local al dispositivo; no hay sincronización central demostrada con un servidor.
- El umbral facial debe calibrarse con personas autorizadas y el dispositivo final.
- Debe probarse la persistencia y definirse un mecanismo de respaldo/restauración de la base local.
- El paquete indica restricciones no comerciales para los modelos InsightFace incluidos. Debe resolverse la licencia antes de uso comercial.
- El sistema no debe considerarse listo para producción hasta cerrar los riesgos y completar QA.

## 9. Documentación

- [Manual de usuario v3](docs/manuales/MANUAL_USUARIO_V3.md)
- [Guion de presentación y defensa técnica](docs/presentacion/PRESENTACION_DEFENSA.md)
- [QA & Acceptance Report](docs/QA_ACCEPTANCE_REPORT.md)
- [Arquitectura anterior](docs/arquitectura/README.md)
- [Modelo de datos anterior SQL Server](docs/modelo-de-datos.md)
- [Manual anterior de instalación y ejecución](docs/manuales/instalacion-y-ejecucion.md)
- [Documentación de la API anterior](docs/api/README.md)
- [Equipo y roles](docs/equipo/integrantes-y-roles.md)

## 10. Video de demostración comercial

El equipo ha proporcionado el siguiente enlace para el entregable **06. Product Demo Video**:

[Ver video de demostración en Google Drive](https://drive.google.com/file/d/1Xk1N-lQfd4xa6GSALbF4N54K2PgWfpOh/view?usp=drivesdk)

**Verificación pendiente:** el contenido del archivo, su duración de 3 a 5 minutos y los permisos de visualización deben comprobarse desde una cuenta con acceso al Drive. El enlace se incorpora como referencia proporcionada por el equipo; no se afirma que su contenido haya sido revisado.

## 11. Release

La Release candidata anterior `v1.0.0-rc.1` corresponde a un estado previo y no debe presentarse como una versión estable de la aplicación v3. La versión final `v1.0.0` se debe publicar después de incorporar el proyecto actualizado, validar el APK que corresponda a v3, completar las pruebas de aceptación y resolver las limitaciones de seguridad/licencias.

## 12. Seguridad

No publiques contraseñas, PIN, tokens, cadenas privadas, rostros de trabajadores ni exportaciones de asistencia sin autorización. Las plantillas faciales y los CSV contienen información sensible y deben compartirse únicamente con responsables autorizados. Consulta [SECURITY.md](SECURITY.md) para las reglas de reporte.
