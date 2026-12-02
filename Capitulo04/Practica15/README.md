# Práctica 15. Flujo de aprobación

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Implementar un flujo de aprobación con dos rutas.
- Actualizar el registro original y notificar el resultado.
- Comprobar aprobación y rechazo sin duplicar solicitudes.

## Duración aproximada:

- 40 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo | `PA15_DecisionSolicitud` |
| Registro | Lista `SolicitudesOperacion` y formulario de P14 |
| Aprobador | Correo interno autorizado de la Setup Guide; se admite la propia cuenta de laboratorio |
| Resultado | Aprobada / Rechazada, comentario, fecha y aviso final |

## Instrucciones

Una vez registrada una solicitud, el responsable de operaciones debe aprobarla o rechazarla. Automatizarás la solicitud de aprobación para todos los nuevos elementos y guardarás la decisión en el mismo registro. Esta primera versión se modificará posteriormente para aplicar una aprobación condicionada por el monto.

### Tarea 1. Preparar la lista y el aprobador (7 min)

**Paso 1.** Abrir la lista creada en P14. Agregar tres columnas opcionales: `AprobadorAsignado` (una línea de texto), `ComentarioAprobador` (varias líneas de texto sin formato), `FechaDecision` (fecha y hora). No cambiar los nombres ni tipos de las columnas anteriores.

**Paso 2.** Comprobar que PA14 está activo y que la cuenta aprobadora está preparada en Approvals. No responder una aprobación generada en otro entorno o por otro participante.

### Tarea 2. Construir la aprobación (13 min)

**Paso 1.** Crear flujo de nube automatizado `PA15_DecisionSolicitud` con **SharePoint > Cuando se crea un elemento (When an item is created)**. Seleccionar el sitio y la lista de P14. No elegir el disparador de creación o modificación, porque la actualización de estado volvería a ejecutar el flujo. En este laboratorio, el registro de origen se crea solo mediante PA14 y existe una sola versión decisoria activa; comprobarlo antes de probar.

**Paso 2.** Inicializar en el nivel principal `varEstado` String = `Registrado` y `varComentario` String = cadena vacía. Agregar **Approvals > Start and wait for an approval** y renombrar `Solicitar_aprobacion`. Tipo `Approve/Reject - First to respond`; en Assigned to introducir la dirección interna autorizada. En Title incluir el token ID y Title del disparador; en Details agregar área, monto y justificación.

**Paso 3.** Agregar Condition después de `Solicitar_aprobacion`: seleccionar Outcome del paso de aprobación (no el campo de texto del formulario) y comparar con el texto exacto `Approve`. En Sí agregar Set variable, seleccionar `varEstado` y asignar `Aprobada`; en No agregar Set variable sobre la misma variable y asignar `Rechazada`. No agregar un segundo paso de aprobación ni escribir el resultado en el correo de antemano. La acción espera una de esas dos respuestas; una falla o timeout de la aprobación no equivale a rechazo.

**Paso 4.** Después de Condition, establecer `varComentario` con fx `coalesce(first(body('Solicitar_aprobacion')?['responses'])?['comments'],'')`. En ejecución con respuesta normal existe al menos una respuesta; revisar el campo real en la salida si la interfaz difiere. No seleccionar el arreglo completo Responses en un campo de texto.

### Tarea 3. Actualizar y notificar (10 min)

**Paso 1.** Después de Set variable agregar **SharePoint > Actualizar elemento (Update item)**, renombrar `Actualizar_decision`. Elegir sitio/lista de P14. En ID seleccionar **ID del disparador**; en Title seleccionar Title del disparador. Reutilizar los valores dinámicos del elemento original para Area, Prioridad, Monto, Justificacion, SolicitanteCorreo, InteresadosCorreo y RespuestaForms. No sustituirlos por constantes ni dejarlos vacíos si el diseñador los expone.

**Paso 2.** Asignar Estado = `varEstado`, ComentarioAprobador = `varComentario`, AprobadorAsignado = el mismo correo configurado en la aprobación, FechaDecision = fx `utcNow()`. Si un campo opcional no aparece, abrir parámetros avanzados.

**Paso 3.** Agregar **Enviar correo electrónico (V2)** después de la actualización, a SolicitanteCorreo del disparador, asunto `[PA15] Decisión de solicitud` con ID y cuerpo con estado y comentario. Guardar y activar solo PA15 como flujo de decisión.

### Tarea 4. Ejecutar dos decisiones (10 min)

**Paso 1.** Enviar dos solicitudes desde el formulario de P14, con Tipo Abastecimiento, Área Operaciones, Prioridad Media e interesados vacíos. En la primera usar monto 850 y justificación `OC-4101 - aprobar`; en la segunda monto 1500 y justificación `OC-4102 - rechazar`. Abrir el centro de aprobaciones o el correo del aprobador autorizado. Verificar ID y monto antes de responder Approve con comentario `Recepción autorizada` para OC-4101 y Reject con comentario `Revisar disponibilidad` para OC-4102. En esta versión todas las solicitudes nuevas requieren decisión humana, incluso las de 850; la aprobación por umbral se implementará en P18.

**Paso 2.** Abrir ambos elementos y sus historiales. Seguir cada ID desde Create item de PA14 hasta el disparador de PA15, la salida Outcome y Responses de Approvals, el Set variable ejecutado y `Actualizar_decision`. Comprobar este cambio de estado para cada caso:

| Campo | Antes (PA14) | Después (PA15) |
|---|---|---|
| ID, Title, Area, Prioridad, Monto, Justificacion, SolicitanteCorreo, InteresadosCorreo, RespuestaForms | Datos capturados | Mismos valores |
| Estado | Registrado | Estado obtenido de Outcome |
| AprobadorAsignado, ComentarioAprobador, FechaDecision | Vacíos | Correo autorizado, comentario real y fecha |

En la ejecución de rechazo debe omitirse la asignación de aprobado, y viceversa. No confundir los identificadores de Forms y SharePoint. Confirmar un único aviso de decisión por solicitud y distinguirlo del correo de registro PA14.

**Paso 3.** Si hay una aprobación pendiente, resolverla antes de P16. No crear otra ejecución para la misma solicitud. Conservar PA15 y sus historiales.

### Resultado esperado

Dos solicitudes creadas por Forms pasan por la aprobación y actualizan su propio elemento con estados diferentes. Las notificaciones y los comentarios muestran la decisión real; no se sobrescriben datos de captura.

**Continuidad:** PA16 crea una versión robusta a partir de PA15; conservar PA14 activo.

**Documentación de apoyo:** [Aprobaciones](https://learn.microsoft.com/en-us/power-automate/get-started-approvals).

[Volver al índice general](../../README.md)
