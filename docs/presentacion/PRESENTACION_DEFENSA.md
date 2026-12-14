# BENAILUTECHAR — Guion de defensa técnica

**Base:** proyecto `BenailuTech-v3.zip` entregado para la revisión.  
**Arquitectura revisada:** aplicación .NET MAUI Android, reconocimiento facial local con ONNX Runtime y persistencia SQLite en el dispositivo.

## Diapositiva 1 — Portada
BENAILUTECHAR: sistema móvil de control de asistencia con reconocimiento facial. Proyecto académico de Ingeniería en Sistemas.

## Diapositiva 2 — Problema
El registro manual dificulta la centralización y consulta de entradas y salidas. Se propone un terminal Android de uso compartido para apoyar el control de asistencia.

## Diapositiva 3 — Propuesta de valor
Registro de llegada, salida y emergencia desde el teléfono; verificación facial con PIN de respaldo; historial local y exportación CSV para administración.

## Diapositiva 4 — Alcance implementado en v3
Cuentas con ID, nombre y PIN; primera cuenta administradora; enrolamiento de tres fotos; control de duplicados; verificación facial; marcaciones; historial; salida de emergencia; actualización facial; CSV.

## Diapositiva 5 — Flujo de uso
Crear cuenta → enrolar tres capturas → ingresar con ID → elegir llegada o salida → verificar rostro o PIN → guardar registro SQLite → consultar historial/exportar CSV.

## Diapositiva 6 — Arquitectura
.NET MAUI en Android contiene la interfaz y los servicios locales. FaceService coordina cámara, enrolamiento y verificación; FaceCore implementa el pipeline; OnnxFaceModels ejecuta SCRFD y MobileFaceNet mediante ONNX Runtime; Db almacena usuarios y registros en SQLite. No hay backend ni sincronización SQL Server en este ZIP v3.

## Diapositiva 7 — Reconocimiento facial
Captura de imagen → validación de calidad → detección SCRFD con cinco puntos → alineación 112×112 → embedding MobileFaceNet → comparación por similitud coseno → aceptación si supera el umbral configurado; si falla, opción PIN. Umbral inicial en código: 0,40, pendiente de calibración real.

## Diapositiva 8 — Datos y persistencia
SQLite local contiene Usuario (ID, nombre, hash de PIN, plantilla facial/versionado, rol administrador y fecha de creación) y Registro (llegada, salida, emergencia, motivo y método de verificación). La plantilla se guarda como vector/bytes; el proyecto no guarda la foto de enrolamiento como imagen en la tabla.

## Diapositiva 9 — POO, seguridad y continuidad
Responsabilidades separadas entre FaceService, FaceCore, OnnxFaceModels, Db y los modelos Usuario/Registro. El PIN se deriva con PBKDF2-SHA256; se aplican cinco fallos y bloqueo de un minuto; hay verificación contra rostros duplicados. Limitaciones: acceso inicial con ID, base local, no hay vivacidad ni cifrado explícito de plantillas en reposo demostrado por el código.

## Diapositiva 10 — QA y aceptación
El ZIP incluye un arnés para ejecutar FaceCore fuera de Android y scripts de comparación con Python usando imágenes públicas. El LEEME indica 55 imágenes sintéticas de variación para pruebas del núcleo. No hay resultados cuantitativos adjuntos ni evidencia de pruebas con trabajadores en el teléfono final; esas pruebas siguen pendientes.

## Diapositiva 11 — Riesgos y limitaciones
Sin vivacidad hay riesgo de suplantación con foto/pantalla; el umbral requiere calibración con usuarios y cámara reales; los datos residen en un solo teléfono y no hay sincronización/recuperación completa; el inicio por ID no protege por sí mismo el panel; la licencia indicada para los modelos actuales no permite asumir uso comercial.

## Diapositiva 12 — Costos y viabilidad
No se dispone de cotizaciones verificadas. Los rubros que deben presupuestarse son teléfono Android, desarrollo y mantenimiento, pruebas y soporte, capacitación, protección/gestión de datos y sustitución de modelos por alternativas con licencia comercial. La viabilidad académica como prototipo móvil es demostrable; la venta o despliegue productivo requiere cerrar los riesgos anteriores.

## Diapositiva 13 — Próximos pasos y cierre
Validar en Android real con usuarios autorizados; medir falsos rechazos y falsas aceptaciones; incorporar vivacidad y fortalecer autenticación administrativa; definir una política de respaldo y protección de datos; resolver licencias; generar evidencias QA y una Release final. Cierre: BENAILUTECHAR busca hacer más ágil y verificable el registro de asistencia.
