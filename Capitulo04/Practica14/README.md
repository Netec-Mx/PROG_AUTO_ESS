# Práctica 14. Registro de respuestas de Forms en una lista o tabla

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Crear un formulario y una lista de SharePoint.
- Capturar respuestas con Microsoft Forms, validar y registrar datos.
- Enviar confirmación al solicitante autenticado y probar respuestas inválidas.

## Duración aproximada:

- 60 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Formulario | `Solicitud de operación` (agregar alias cuando corresponda) |
| Lista | `SolicitudesOperacion` en sitio autorizado (agregar alias cuando corresponda) |
| Flujo | `PA14_RegistrarSolicitudForms` |
| Conectores | Microsoft Forms, SharePoint, Office 365 Outlook |
| Destinatario | Responder autenticado de Forms, no una dirección escrita por el usuario |

## Instrucciones

Para reducir la digitación de solicitudes de abastecimiento y servicios, operaciones necesita un formulario que capture la información estructurada y una lista donde pueda seguirse su estado. Construirás ambos recursos y un flujo que registre únicamente respuestas válidas. Este registro es la entrada de los flujos de aprobación de las siguientes prácticas.

### Tarea 1. Crear el registro de solicitudes (13 min)

**Paso 1.** Abrir el sitio SharePoint asignado y elegir **Contenido del sitio > Nuevo > Lista > Lista en blanco**. Nombre `SolicitudesOperacion` (con alias si compartes sitio). Conservar la columna integrada **Título / Title**; no crear otra columna de título.

**Paso 2.** En la vista de lista seleccionar **Agregar columna** y crear estos nombres exactamente (sin espacios ni acentos, para conservar los nombres internos):

| Columna | Tipo | Uso |
|---|---|---|
| Area | Una línea de texto | Área solicitante |
| Prioridad | Una línea de texto | Baja, Media o Alta |
| Monto | Número, 2 decimales | Importe de la solicitud |
| Justificacion | Varias líneas de texto, texto sin formato | Motivo |
| SolicitanteCorreo | Una línea de texto | Respondedor autenticado |
| InteresadosCorreo | Varias líneas de texto, texto sin formato | Opcional, separados por ; |
| Estado | Una línea de texto | Estado de registro/decisión |
| RespuestaForms | Una línea de texto | Response Id para trazabilidad |

Dejar las columnas nuevas opcionales en SharePoint: el flujo será quien valide los campos. En la configuración de la columna RespuestaForms, habilitar **Exigir valores únicos** si la opción está disponible, para impedir registrar dos veces la misma respuesta del formulario. Si no está disponible, no usar Resubmit para las pruebas. P15 añadirá tres columnas de decisión. Confirmar que la lista vacía se puede abrir. En cada columna creada revisar su tipo; en particular, Monto debe ser Número y RespuestaForms Texto. Los nombres de columnas se utilizarán en los flujos siguientes; no cambiar nombres después de vincularlos.

### Tarea 2. Crear el formulario (12 min)

**Paso 1.** Abrir [Microsoft Forms](https://forms.office.com/) > Nuevo formulario. Nombrarlo `Solicitud de operación` y agregar las preguntas:

| Pregunta | Tipo | Obligatoria | Opciones / nota |
|---|---|---|---|
| Tipo de solicitud | Opción, única | Sí | Abastecimiento, Acceso, Mantenimiento, Información |
| Área solicitante | Opción, única | Sí | Operaciones, Servicio, Tecnología |
| Prioridad | Opción, única | Sí | Baja, Media, Alta |
| Monto estimado | Texto | Sí | Número positivo, punto decimal, sin separador de miles |
| Justificación | Texto largo | No | El flujo exige contenido |
| Interesados | Texto | No | Correos internos autorizados separados por ; |

No establecer el monto como respuesta numérica restringida: se necesita probar una entrada no convertible. No preguntar por el correo del solicitante; Forms registrará su identidad.

**Paso 2.** En **Recopilar respuestas / Collect responses** elegir Solo personas de mi organización o personas específicas de la organización (si está disponible); verificar que se registre el nombre y desactivar una respuesta por persona para poder ejecutar varias pruebas. Copiar el vínculo de respuesta; no el de edición.

### Tarea 3. Vincular captura y contenido dinámico (9 min)

**Paso 1.** Crear flujo de nube automatizado `PA14_RegistrarSolicitudForms` con Microsoft Forms **Cuando se envía una nueva respuesta**. En Id. de formulario seleccionar tu formulario (si no aparece, comprobar conexión/propiedad y elegir el identificador real según la referencia de Forms).

**Paso 2.** Agregar **Microsoft Forms > Obtener los detalles de la respuesta (Get response details)**. Seleccionar el mismo formulario y en Response Id insertar el token **Response Id** del disparador. Los campos de preguntas deben aparecer como contenido dinámico de Get response details, no del disparador. El disparador entrega el identificador; la acción de detalles recupera las respuestas y el correo autenticado. Si falta una pregunta, comprobar el formulario seleccionado, actualizar el diseñador y volver a seleccionar el campo correcto; no escribir un ID de pregunta supuesto.

**Paso 3.** Agregar Compose `Monto_recibido` con el token Monto estimado, Compose `Monto_texto` con fx `trim(string(outputs('Monto_recibido')))`, Compose `Correo_contacto` con **Responders’ Email** de Get response details (correo del respondedor, no un campo del formulario) y Compose `Justificacion_recibida` con el token Justificación. Guardar.

### Tarea 4. Validar y registrar (16 min)

**Paso 1.** Agregar Condition `Contacto_valido`: usar fx `not(empty(trim(string(outputs('Correo_contacto')))))` y comparar con `true` booleano. En No agregar Compose `Sin_identidad` con el texto `No se recibió una identidad autenticada; no registrar`. No registrar ni enviar. La identidad solo se considera fiable si se aplicó la restricción de organización y registro de nombre de la Tarea 2.

**Paso 2.** Dentro de Sí agregar Condition `Datos_validos`: usar fx con la expresión siguiente comparada con `true` booleano. Construir el control a partir de estas validaciones: texto numérico sin coma y justificación no vacía.

```text
and(isFloat(outputs('Monto_texto'),'en-US'),not(contains(outputs('Monto_texto'),',')),not(empty(trim(string(outputs('Justificacion_recibida'))))))
```
En No agregar Compose `Datos_invalidos` con el texto `Monto no convertible o justificación vacía; revisar entradas`. No usar `float()` todavía. Esta condición protege la conversión; comprobar que las tres pruebas lógicas son booleanas, no textos.

**Paso 3.** En Sí agregar Condition `Monto_positivo`, comparando `float(outputs('Monto_texto'),'en-US')` > `0`. En No agregar Compose `Monto_no_positivo` con el texto `Monto debe ser mayor que cero`. No crear el elemento en esta rama. En Sí agregar **SharePoint > Crear elemento (Create item)**. Seleccionar sitio/lista y asignar:

| Columna | Origen |
|---|---|
| Title | Tipo de solicitud (Forms) |
| Area | Área solicitante |
| Prioridad | Prioridad |
| Monto | fx `float(outputs('Monto_texto'),'en-US')` |
| Justificacion | salida de `Justificacion_recibida` |
| SolicitanteCorreo | salida de `Correo_contacto` |
| InteresadosCorreo | Interesados (Forms) |
| Estado | `Registrado` |
| RespuestaForms | token Response Id del disparador (texto; usar string si el campo lo requiere) |

Renombrar `Crear_solicitud`. Después, en la misma rama, agregar Enviar correo electrónico (V2) a `Correo_contacto`, asunto `[PA14] Solicitud registrada` con ID del elemento creado y cuerpo con tipo, importe y estado `Registrado`. No notificar éxito antes de crear el elemento. Guardar y activar.

### Tarea 5. Probar y conservar (10 min)

**Paso 1.** Abrir el vínculo de respuesta en Forms con tu cuenta interna. Enviar los datos de esta tabla como respuestas nuevas; mantener Tipo Abastecimiento, Área Operaciones, Prioridad Media e interesados autorizados opcionales en todos los casos. Empezar con la primera fila.

| Caso | Monto estimado | Justificación | Qué comprobar en historial/lista |
|---|---|---|---|
| Válido | 850 | Reposición de cajas OC-4101 | Tres condiciones verdaderas, Create item, correo |
| No numérico | abc | Prueba de validación PA14 | Datos_validos falsa, sin Create item ni correo |
| No positivo | 0 | Prueba de límite PA14 | Monto_positivo falsa, sin Create item ni correo |

Para el caso válido, seguir los valores desde Get response details hasta las salidas de Compose, las tres condiciones y las entradas de Create item. Identificar Response Id y el ID de SharePoint que devuelve `Crear_solicitud`; comprobar que RespuestaForms conserva el primero y que la confirmación incluye el segundo. Abrir el elemento y cotejar cada campo con lo enviado, incluido el correo autenticado y Estado Registrado.

**Paso 2.** Enviar las otras dos filas de prueba mediante el mismo vínculo de respuesta. Comprobar en el historial que la primera no supera `Datos_validos` y la segunda no supera `Monto_positivo`; ambas dejan Create item y correo de éxito omitidos. Comprobar que el número de elementos nuevos se mantiene en uno respecto al inicio de la práctica; no basta con observar el estado Correcto del flujo. Si el entorno responde lentamente, priorizar el caso válido y el no numérico; comprobar el tercero al aparecer.

**Paso 3.** Corregir cualquier dato o referencia dinámica incorrecta y probar de nuevo con una respuesta nueva. Dejar PA14 activo. No reutilizar un Response Id mediante Resubmit ni afirmar una prueba correcta si todavía no aparece en el historial.

### Resultado esperado

Formulario propio con captura autenticada, lista con un registro por respuesta válida y correo de confirmación con ID de SharePoint. Las respuestas no numéricas o no positivas no crean elementos ni confirman un registro inexistente.

**Continuidad:** Mantener PA14 y la lista. P15 agrega las columnas y el flujo de decisión; no crear una segunda lista.

**Documentación de apoyo:** [Forms](https://learn.microsoft.com/en-us/connectors/microsoftforms/) y [SharePoint](https://learn.microsoft.com/en-us/connectors/sharepointonline/).

[Volver al índice general](../../README.md)
