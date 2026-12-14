# QA & Acceptance Report — BenailuTech v3

**Versión evaluada:** paquete `BenailuTech-v3.zip` y capturas de la aplicación Android aportadas por el equipo.  
**Fecha mostrada en el historial de la aplicación:** 14/12/2026. Esta es la fecha visible en la pantalla; no constituye por sí sola una marca de tiempo independiente de ejecución de las pruebas.  
**Tipo de evidencia:** inspección visual de cinco capturas de pantalla. No se recibió exportación de base de datos, log de ejecución ni el contenido del CSV.

## 1. Alcance de esta revisión

Esta revisión registra únicamente lo que se puede observar en las capturas:

- Pantalla inicial de BenailuTech y estado «Verificación por rostro activa».
- Formulario de creación de cuenta.
- Panel principal y controles de marcación.
- Historial con registros de llegada, salida y emergencia.
- Mensaje de rechazo de una captura facial no válida.
- Hoja de compartir Android con un archivo CSV generado.

La inspección de capturas no equivale a una prueba automatizada ni demuestra por sí sola la exactitud biométrica, la integridad de la base de datos o la seguridad del sistema.

## 2. Resumen de resultados

| ID | Caso revisado | Resultado observado | Estado |
|---|---|---|---|
| QA-01 | Pantalla inicial | Se muestra BenailuTech y el indicador «Verificación por rostro activa». | Evidencia visual |
| QA-02 | Formulario de creación de cuenta | Se observan campos ID, nombre, PIN, área de captura y botón «Registrar rostro (3 fotos)». | Parcial |
| QA-03 | Rechazo de captura facial | La app muestra «Foto no válida», explica que se mire de frente y permite cancelar o reintentar. | Evidencia del flujo negativo |
| QA-04 | Panel de asistencia | Se visualizan el estado «Fuera de turno» y los botones de llegada, salida, emergencia, actualización del rostro y exportación CSV. | Evidencia visual |
| QA-05 | Historial de asistencia | Se observan registros con llegada 02:59 y salida 03:00. | Parcial |
| QA-06 | Salida por emergencia | El historial muestra un registro con etiqueta «EMERGENCIA» y motivo «Prueba». | Parcial |
| QA-07 | Exportación CSV | Android muestra su hoja de compartir con el archivo `asistencia_20261214_0300.csv`. | Evidencia visual parcial |

**Interpretación:** las capturas respaldan que las pantallas y algunos resultados están presentes. No se dispone de evidencia suficiente para declarar todas las pruebas funcionales aprobadas de extremo a extremo.

## 3. Detalle de los casos

### QA-01 — Pantalla inicial

**Objetivo:** comprobar que la aplicación abre y presenta la pantalla de acceso.  
**Evidencia:** captura de inicio de BenailuTech.  
**Resultado visible:** título «BenailuTech», campo «Tu ID», botón «INGRESAR», opción «CREAR CUENTA» e indicador «Verificación por rostro activa».  
**Conclusión:** la interfaz inicial y el indicador de estado facial se muestran correctamente. La captura no demuestra por sí sola que el modelo haya procesado correctamente una identificación real.

### QA-02 — Formulario de creación de cuenta

**Objetivo:** comprobar que existe una pantalla para registrar los datos básicos de una cuenta.  
**Evidencia:** captura «Crear cuenta».  
**Resultado visible:** campos para ID (mínimo 3 caracteres), nombre completo y PIN de 4 a 6 dígitos; área de previsualización; botón «REGISTRAR ROSTRO (3 FOTOS)» y botón «CREAR CUENTA».  
**Conclusión:** formulario visible. No se recibió una captura de confirmación de cuenta creada ni evidencia de que el envío haya finalizado correctamente.  
**Estado:** parcial.

### QA-03 — Rechazo de fotografía no válida

**Objetivo:** comprobar la respuesta de la aplicación ante una captura que no cumple las condiciones faciales.  
**Evidencia:** diálogo «Foto no válida».  
**Resultado visible:** la aplicación indica «Mira de frente a la cámara, sin girar la cabeza» y ofrece «Cancelar» y «Reintentar».  
**Conclusión:** se observa un flujo de rechazo y recuperación ante una captura no válida. Es un resultado esperado para ese escenario negativo. No demuestra por sí solo que el reconocimiento acepte correctamente al trabajador legítimo.

### QA-04 — Panel principal

**Objetivo:** comprobar que se presenta el panel de asistencia de una cuenta.  
**Evidencia:** captura del panel de BenailuTech.  
**Resultado visible:** saludo al usuario, estado «Fuera de turno» y opciones para registrar llegada, registrar salida, salida por emergencia, actualizar rostro y exportar reporte CSV.  
**Conclusión:** los controles y el estado del panel están visibles. La captura no acredita todos los permisos ni todas las transiciones posibles.

### QA-05 — Historial de llegada y salida

**Objetivo:** comprobar la representación de los registros en el historial.  
**Evidencia:** captura del panel con historial.  
**Resultado visible:** una fila indica llegada 02:59 y salida 03:00.  
**Conclusión:** el historial muestra un par de marcaciones. Para aprobar el caso completo se debe repetir la operación desde el dispositivo, verificar los cambios de estado después de cada marcación y contrastar los datos con SQLite.

### QA-06 — Salida por emergencia

**Objetivo:** comprobar que el historial identifica una salida de emergencia.  
**Evidencia:** captura del panel con historial.  
**Resultado visible:** una fila incluye «EMERGENCIA: Prueba».  
**Conclusión:** el historial representa un registro de emergencia y su motivo. Falta conservar evidencia de la introducción del motivo, confirmación, verificación y persistencia de ese registro.

### QA-07 — Exportación CSV

**Objetivo:** comprobar que la aplicación genera una exportación y abre las opciones de compartir de Android.  
**Evidencia:** hoja de compartir de Android.  
**Resultado visible:** aparece el archivo `asistencia_20261214_0300.csv` y aplicaciones para compartirlo.  
**Conclusión:** se observa un archivo CSV en el flujo de compartir. Falta abrir el archivo y comprobar encabezados, filas, codificación, campos y correspondencia con el historial.

## 4. Pruebas pendientes para aceptación completa

Estas pruebas no se consideran aprobadas porque no hay evidencia adjunta suficiente:

| ID | Prueba pendiente | Evidencia necesaria |
|---|---|---|
| P-01 | Crear una cuenta y completar correctamente las tres capturas faciales | Confirmación de creación y pantalla final |
| P-02 | Verificar el rostro correcto y aceptar la marcación | Video/captura del resultado y registro persistido |
| P-03 | Presentar el rostro de otra persona y rechazarlo | Resultado de comparación negativa |
| P-04 | Registrar llegada y luego salida con transición correcta de estado | Capturas antes y después y consulta de SQLite |
| P-05 | Completar el flujo de emergencia desde el botón hasta el registro | Motivo, confirmación e historial |
| P-06 | Utilizar el PIN como respaldo | Pantalla de verificación y método guardado |
| P-07 | Introducir cinco PIN incorrectos y verificar el bloqueo de un minuto | Evidencia del contador/bloqueo y tiempos |
| P-08 | Intentar enrolar un rostro que ya pertenece a otra cuenta | Mensaje de duplicado |
| P-09 | Actualizar el rostro con PIN actual | Confirmación y prueba con la nueva plantilla |
| P-10 | Abrir y revisar el CSV | Archivo y contenido contrastado con el historial |
| P-11 | Cerrar y volver a abrir la app y comprobar persistencia | Capturas antes y después del reinicio |
| P-12 | Probar la aplicación en el teléfono Android objetivo | Modelo del dispositivo, versión Android y resultado |
| P-13 | Verificar autorización del panel administrativo | Pruebas con cuenta administradora y cuenta normal |
| P-14 | Verificar recuperación y respaldo de datos locales | Procedimiento probado de exportación/restauración |

## 5. Riesgos y limitaciones conocidos

Con base en la revisión del paquete v3:

- No se identifica detección de vivacidad; una fotografía o pantalla podría utilizarse para intentar suplantar a una persona.
- El inicio del panel se realiza mediante ID; el PIN o el rostro se aplican al flujo de marcación, por lo que el acceso administrativo requiere controles adicionales.
- Los usuarios, plantillas y registros se almacenan localmente en SQLite en el dispositivo. No se verifica sincronización central con SQL Server.
- El umbral de similitud necesita calibración con personas autorizadas y el teléfono de despliegue.
- La exportación CSV no constituye una copia completa y restaurable de la base local.
- El paquete identifica restricciones de licencia de los modelos incluidos para uso no comercial; se debe revisar y resolver antes de una explotación comercial.
- No se recibieron pruebas de penetración ni mediciones de falsos positivos/falsos negativos.

## 6. Evidencias recibidas

Las cinco capturas aportadas para esta revisión corresponden a:

1. Pantalla inicial con indicador de verificación facial activa.
2. Diálogo de rechazo de una fotografía no válida.
3. Panel con controles e historial de asistencia.
4. Hoja de compartir Android con el CSV generado.
5. Formulario de creación de cuenta.

Las capturas se han utilizado como fuente para este informe. Aún no están almacenadas como archivos dentro del repositorio; para adjuntarlas de forma permanente deben incorporarse a `docs/evidencias/qa/`.

## 7. Dictamen de aceptación

**Resultado actual: aceptación parcial, no aprobación final.**

La evidencia visual confirma pantallas y flujos de interfaz, el rechazo de una captura facial que no cumple las indicaciones, la presentación de registros de asistencia y la aparición de un CSV en la hoja de compartir de Android.

No se recomienda declarar el producto como plenamente aceptado hasta ejecutar las pruebas pendientes, validar el reconocimiento facial con usuarios autorizados en el dispositivo objetivo, inspeccionar la persistencia local y resolver los riesgos de vivacidad, autenticación administrativa, respaldo y licencias.

**Responsable de validación:** equipo BENAILUTECHAR.  
**Estado del informe:** preliminar, sujeto a completar pruebas y adjuntar evidencias adicionales.
