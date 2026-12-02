# Práctica 16. Manejo de errores y alertas

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Agregar ámbitos TRY/CATCH a un flujo existente.
- Configurar Run after y reintentos en una acción adecuada.
- Provocar una falla controlada, comprobar la alerta y restaurar la solución.

## Duración aproximada:

- 35 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo base | `PA15_DecisionSolicitud` |
| Flujo robusto | `PA16_DecisionSolicitudRobusta` |
| Alerta | Correo interno del responsable técnico de Setup Guide |
| Reintento | Update item: fijo, 2 reintentos, intervalo PT10S si el conector lo permite |

## Instrucciones

El flujo de decisión funciona en condiciones normales, pero una conexión o actualización puede fallar. Construirás una versión robusta con ámbitos TRY y CATCH, ejecución posterior y una política de reintentos prudente. El objetivo es detectar y comunicar fallas técnicas sin convertirlas en un rechazo de negocio ni reenviar aprobaciones.

### Tarea 1. Crear una versión aislada (6 min)

**Paso 1.** Abrir PA15 y comprobar que no tenga aprobaciones pendientes. Desactivarlo en Mis flujos. Usar **Guardar como / Save as** para crear `PA16_DecisionSolicitudRobusta` (o crear un nuevo flujo y copiar sus acciones si el entorno no ofrece Guardar como). Verificar que PA16 quede desactivado mientras editas.

**Paso 2.** Conservar las dos variables inicializadas y el disparador de creación en el nivel principal. No editar PA15 directamente ni enviar nuevas respuestas hasta activar una única versión.

### Tarea 2. Organizar el procesamiento y los reintentos (12 min)

**Paso 1.** Agregar Scope `TRY_Procesamiento` después de las inicializaciones. Mover o copiar dentro las acciones de aprobación, Condition, Set variable de comentario, `Actualizar_decision` y aviso final, en el mismo orden. Usar el menú de copiar/cortar y pegar del diseñador si no permite arrastrar. Si se copian, eliminar el bloque original después de revisar las referencias dinámicas; no dejar dos acciones de aprobación. Si el diseñador no admite copiar la condición con sus ramas, reconstruirlas dentro del ámbito con las acciones y el mapeo de P15, en este orden: aprobación, condición de Outcome (Set variable en cada rama), Set variable del comentario, Update item y Enviar correo. Antes de guardar retirar las acciones originales y comprobar el nombre interno de la nueva aprobación.

**Paso 2.** En `Actualizar_decision` abrir Configuración > Directiva de reintentos. Seleccionar intervalo fijo, conteo 2 e intervalo `PT10S` si está disponible. Revisar la configuración guardada: significa hasta dos reintentos adicionales de una actualización ante errores transitorios que admitan reintento; no significa que toda falla se reintente ni que se repita la aprobación. La prueba de Get item inexistente comprobará la ruta CATCH, no simula una recuperación transitoria de Update item. Si el conector no expone esa configuración, conservar su política predeterminada. Como alternativa, agregar dentro de TRY, antes de la aprobación, un Get item de SharePoint con el ID real del disparador y configurar allí la misma política si está disponible. Registrar en qué acción se configuró y retirar únicamente el Get item temporal de ID inexistente en la prueba de error. Si ninguna acción expone la directiva, reconocer esa limitación del entorno. No configurar reintentos agresivos en Start and wait for an approval.

**Paso 3.** Revisar el comprobador de flujo y las referencias del comentario a la acción `Solicitar_aprobacion`. Si la copia le asignó otro nombre interno, usar el nombre real y volver a seleccionar contenido dinámico cuando corresponda.

### Tarea 3. Configurar la captura (7 min)

**Paso 1.** En el nivel principal, después de TRY, agregar Scope `CATCH_NotificarError`. En Configuración / Run after del CATCH, seleccionar TRY **ha producido un error** y **ha agotado el tiempo**; quitar Correcto y Omitido. Comprobar en el diseñador que CATCH es hermano de TRY, no un hijo, y que su dependencia apunta a TRY, no al correo interno. En el paso siguiente se incorporará la alerta; Terminate, si se usa, quedará restringido a la ruta técnica.

**Paso 2.** Dentro de CATCH agregar Enviar correo (V2) al responsable técnico autorizado. Asunto `[PA16] Error técnico` con ID del disparador y cuerpo con nombre del flujo, ID, `workflow()?['run']?['name']` y referencia al historial. El estado de negocio existente se conserva; no actualizarlo como Rechazada.

**Paso 3.** Agregar Terminate / Finalizar dentro de CATCH con estado Failed y mensaje `Revisar historial del proceso`; si no está disponible dentro del Scope, colocar Terminate al nivel principal después de CATCH con Run after correcto de CATCH. Guardar.

### Tarea 4. Probar falla y recuperar (10 min)

**Paso 1.** Activar PA16 (PA15 permanece desactivado). Crear temporalmente **SharePoint > Obtener elemento (Get item)** al principio de TRY, antes de la aprobación; seleccionar misma lista y un ID que no exista, por ejemplo 2147483647 después de confirmar que no es un elemento real. En la prueba configurar reintentos Ninguno para Get item si está disponible. Guardar.

**Paso 2.** Enviar desde Forms una nueva solicitud válida con justificación `Prueba tecnica PA16`. Abrir historial y expandir TRY: comprobar el ID inexistente en entradas de Get item y el código/mensaje real del error en salidas; las acciones de aprobación y actualización deben estar omitidas. Expandir CATCH y comprobar el destinatario, el ID y el identificador de ejecución del correo. Comprobar que el elemento de la prueba conserva Registrado (no Rechazada) y que no hay una solicitud de aprobación nueva. Verificar el estado fallido de la ejecución si se agregó Terminate. No afirmar que se ejecutaron reintentos de Update item, puesto que en esta prueba no se alcanza esa acción.

**Paso 3.** Eliminar Get item temporal, guardar y enviar una nueva solicitud válida; aprobarla desde la cuenta autorizada. Verificar TRY correcto, CATCH omitido, Update item ejecutado con el mismo ID y estado actualizado; comprobar que el correo de error no se envía en la recuperación. Abrir Configuración de Update item y confirmar que la política de reintento sigue definida. El error controlado queda retirado, y la ejecución normal demuestra recuperación. Si la aprobación tarda, conservar la ejecución pendiente y completarla antes de copiar el flujo en P18. Desactivar PA16 únicamente cuando se vaya a iniciar la siguiente versión.

### Resultado esperado

Flujo con TRY y CATCH independientes, Run after de fallos/timeout y configuración de reintentos de una acción segura. La prueba evidencia la alerta técnica y la recuperación después de retirar el defecto, sin duplicar la aprobación ni sobrescribir decisiones previas.

**Continuidad:** Conservar PA16, PA14, lista y pruebas para el caso integrador.

**Documentación de apoyo:** [Variables](https://learn.microsoft.com/en-us/power-automate/create-variable-store-values), [Aprobaciones](https://learn.microsoft.com/en-us/power-automate/get-started-approvals) y [manejo de errores](https://learn.microsoft.com/en-us/power-automate/guidance/coding-guidelines/error-handling).

[Volver al índice general](../../README.md)
