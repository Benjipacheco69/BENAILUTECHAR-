# BENAILUTECH — Manual de usuario (versión 3)

**Sistema móvil de control de asistencia con reconocimiento facial**  
**Aplicación:** BenailuTech · **Plataforma del proyecto:** Android · **Versión del proyecto:** v3

---

## 1. ¿Para qué sirve la aplicación?

BenailuTech permite que los trabajadores registren su llegada y salida desde un teléfono Android. La aplicación verifica la identidad mediante reconocimiento facial y dispone de un PIN como método de respaldo. También permite registrar una salida por emergencia y consultar el historial de asistencia.

La primera cuenta creada en una instalación se convierte automáticamente en administradora. La cuenta administradora puede consultar los registros de todos los usuarios y exportar un reporte CSV. Las demás cuentas consultan únicamente su propio historial.

## 2. Antes de comenzar

- Utiliza un teléfono Android con cámara funcional.
- Instala la versión APK correspondiente al proyecto v3.
- Concede permiso de cámara cuando Android lo solicite.
- Para el registro y la verificación facial, utiliza un lugar con buena iluminación y mira de frente a la cámara.
- Evita gorras, lentes oscuros, movimiento y contraluz durante las capturas.

**Recomendación:** el proyecto indica que la cámara de un teléfono físico es preferible al emulador para validar el flujo real de captura.

## 3. Crear la primera cuenta administradora

1. Abre BenailuTech.
2. En la pantalla inicial, selecciona **CREAR CUENTA**.
3. Escribe un identificador personal de al menos 3 caracteres.
4. Escribe tu nombre y apellido.
5. Define un PIN numérico de 4 a 6 dígitos.
6. Cuando el módulo facial esté disponible, aparecerá la sección para registrar el rostro.
7. Selecciona **REGISTRAR ROSTRO (3 FOTOS)** y sigue las indicaciones de cada captura.
8. Cuando aparezca la confirmación del rostro, selecciona **CREAR CUENTA**.
9. Confirma el mensaje de cuenta creada y vuelve a la pantalla inicial.

La primera cuenta almacenada queda configurada como administradora. Por ello, el equipo debe crear y resguardar primero la cuenta administrativa bajo control de una persona responsable.

### 3.1 Cómo tomar las tres fotografías del registro

La aplicación solicita tres fotografías de la misma persona:

- **Foto 1:** mira de frente, con expresión normal.
- **Foto 2:** mira de frente y sonríe.
- **Foto 3:** mira de frente con la cabeza ligeramente inclinada.

Las tres capturas deben superar los controles de calidad y ser consistentes entre sí. Si una imagen no es válida, la aplicación mostrará un mensaje y permitirá repetirla. Si las imágenes no parecen corresponder a la misma persona, el registro se cancela y debe repetirse.

La aplicación comprueba si el rostro ya está asociado a otro identificador y rechaza un posible duplicado.

**Importante:** si el módulo facial no se carga, la pantalla mostrará el motivo y la aplicación utilizará el PIN como respaldo. En ese escenario no debe afirmarse que el registro facial quedó completado.

## 4. Ingresar a una cuenta

1. En la pantalla **BenailuTech**, escribe el ID registrado.
2. Selecciona **INGRESAR**.
3. Si el ID existe, se abrirá el panel de asistencia.

El inicio de sesión actual utiliza el ID; la verificación facial o por PIN se realiza al efectuar una marcación. Por seguridad, esta limitación debe tenerse presente: el ID por sí solo no demuestra la identidad de quien abre el panel.

## 5. Registrar una llegada

1. Ingresa con tu ID.
2. Comprueba que el estado indique **Fuera de turno**.
3. Selecciona **REGISTRAR LLEGADA**.
4. La aplicación solicitará una captura facial.
5. Mira de frente a la cámara y toma la fotografía.
6. Si el rostro coincide con la plantilla registrada, la llegada se guarda y el panel muestra que estás en turno.
7. Si la verificación facial no se completa, puedes elegir el PIN de respaldo cuando la aplicación lo ofrezca.

La aplicación registra la fecha y hora del dispositivo y guarda el método de verificación utilizado.

## 6. Registrar una salida

1. Comprueba que el panel indique **En turno desde las…**.
2. Selecciona **REGISTRAR SALIDA**.
3. Completa la verificación facial.
4. Si la verificación falla, utiliza el PIN de respaldo cuando aparezca esa opción.
5. Al completarse la operación, el panel vuelve al estado **Fuera de turno**.

No se habilita una salida normal cuando no existe una llegada abierta para esa cuenta.

## 7. Registrar una salida por emergencia

1. En el panel, selecciona **SALIDA POR EMERGENCIA**.
2. Escribe el motivo de la emergencia.
3. Confirma la operación.
4. Completa la verificación facial o utiliza el PIN de respaldo.
5. La aplicación guarda la hora de salida, marca el registro como emergencia y conserva el motivo escrito.

Si no se proporciona un motivo, se cancela el proceso.

## 8. Consultar el historial

El panel muestra los registros de asistencia con la fecha, hora de llegada y hora de salida. Si todavía no existe una salida, se indica que el usuario continúa en turno. Las salidas por emergencia aparecen identificadas con su motivo.

- Una cuenta de trabajador ve su propio historial.
- La cuenta administradora puede ver los registros de todos los usuarios.
- La consulta muestra hasta los 100 registros más recientes para el usuario o alcance correspondiente.

## 9. Actualizar el rostro registrado

Cuando el modelo facial está cargado, el panel muestra **ACTUALIZAR MI ROSTRO**.

1. Selecciona **ACTUALIZAR MI ROSTRO**.
2. Ingresa el PIN actual para confirmar la operación.
3. Sigue las instrucciones para tomar tres fotografías nuevas.
4. La aplicación comprobará la calidad y consistencia de las imágenes.
5. Si el rostro no está duplicado, la nueva plantilla reemplazará a la anterior.

Si el modelo facial no está disponible, esta opción no se mostrará.

## 10. Exportar el reporte CSV (solo administradora)

1. Ingresa con la cuenta administradora.
2. En el panel, selecciona **EXPORTAR REPORTE (CSV)**.
3. Elige la aplicación o ubicación con la que deseas compartir el archivo.
4. Guarda o envía el archivo generado.

El CSV incluye ID, nombre, llegada, salida, indicador de emergencia, motivo y método de verificación de entrada y salida. El archivo permite revisar los registros fuera de la aplicación.

**Protege el archivo exportado:** contiene información personal y horarios de asistencia. Compártelo únicamente con personas autorizadas.

## 11. Verificación por PIN y bloqueo temporal

El PIN se utiliza cuando el reconocimiento facial no está disponible o no logra confirmar el rostro y el usuario acepta el método de respaldo.

- El PIN debe tener entre 4 y 6 dígitos.
- Después de cinco PIN incorrectos, la aplicación bloquea temporalmente nuevos intentos durante un minuto.
- Si el PIN se introduce correctamente, la verificación continúa y el registro indica que se utilizó el método PIN.

El PIN no reemplaza el ID para ingresar a la pantalla inicial; se solicita en los flujos de verificación descritos.

## 12. Cerrar sesión

Selecciona **Salir** en la barra superior del panel. La aplicación limpia la cuenta activa y vuelve a la pantalla de inicio.

## 13. Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| La cámara no se abre | Revisa el permiso de cámara en los ajustes de Android y vuelve a intentarlo. |
| No detecta un rostro | Coloca el teléfono a la altura del rostro, mira de frente y mejora la iluminación. |
| La foto sale borrosa | Mantén el teléfono estable y limpia la lente. |
| El rostro no coincide | Repite la captura. Si vuelve a fallar, utiliza el PIN de respaldo. |
| El modelo facial no se carga | Lee el mensaje de estado. La aplicación puede operar con PIN, pero no debe considerarse que el reconocimiento facial está activo. |
| El ID no está registrado | Comprueba el identificador o solicita al responsable crear la cuenta. |
| El PIN está bloqueado | Espera un minuto antes de volver a intentarlo. |
| No aparece Exportar reporte | La opción solo está disponible para la primera cuenta administradora. |
| No aparece Actualizar mi rostro | Comprueba que el modelo facial se haya cargado correctamente. |

## 14. Almacenamiento y privacidad

Esta versión v3 guarda usuarios, plantillas faciales y registros en una base SQLite local dentro de los datos privados de la aplicación en el teléfono. La versión revisada no incorpora sincronización con un servidor ni con la base SQL Server del proyecto anterior.

La aplicación guarda una plantilla numérica derivada del rostro; no guarda la fotografía de enrolamiento como archivo de fotografía en la tabla de usuarios. Aun así, la plantilla es un dato biométrico sensible y debe protegerse.

- No compartas el PIN ni el archivo CSV.
- No registres rostros de personas sin autorización.
- No desinstales la aplicación ni borres sus datos sin un procedimiento acordado para conservar los registros.
- El manifiesto Android desactiva la copia de seguridad automática (`allowBackup=false`). El CSV es una exportación de registros, no una copia completa y restaurable de la base SQLite.

## 15. Limitaciones importantes antes de uso real

El archivo `LEEME.txt` del proyecto v3 identifica estas limitaciones:

1. **No hay detección de vivacidad.** Una fotografía impresa o mostrada en otra pantalla podría superar el reconocimiento. El sistema no debe considerarse protegido frente a suplantación facial.
2. **Falta calibración con usuarios reales.** El umbral facial debe validarse con las personas y el teléfono donde se utilizará el sistema. Las pruebas del núcleo incluidas en el proyecto se ejecutaron en PC con fotografías públicas; falta la validación real en el dispositivo objetivo.
3. **Acceso inicial por ID.** El panel se abre con el identificador; el PIN o rostro se verifica al marcar. El acceso administrativo requiere protección adicional antes de un despliegue real.
4. **Almacenamiento local.** No hay sincronización central ni servicio remoto en esta versión. Los registros quedan en el dispositivo.
5. **Licencia de los modelos.** El archivo `LEEME.txt` indica que los modelos InsightFace incluidos son para investigación/uso no comercial. Antes de comercializar o desplegar con fines comerciales, se debe reemplazarlos por modelos con licencia apropiada.

Por estas razones, esta guía describe el funcionamiento del proyecto v3 y no certifica que el sistema esté listo para producción.

---

## 16. Capturas de pantalla para completar la edición ilustrada

No se incorporaron capturas simuladas. Para que el manual represente la aplicación real, añadir fotografías de pantalla tomadas durante una prueba en el teléfono Android:

1. Pantalla inicial con el modo facial cargado.
2. Formulario de creación de cuenta.
3. Instrucciones y confirmación del registro de tres fotos.
4. Panel de asistencia en estado fuera de turno.
5. Resultado de una llegada registrada.
6. Panel con una llegada abierta y botón de salida habilitado.
7. Resultado de salida por emergencia.
8. Historial de un trabajador.
9. Panel de administrador y exportación CSV.
10. Ejemplo de verificación por PIN de respaldo (sin mostrar el PIN real).

Antes de compartir las capturas, oculta identificadores, nombres, rostros y cualquier información personal que no deba divulgarse.
