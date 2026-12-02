# Práctica 18. Implementación y prueba del caso integrador

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Construir un proceso integrado con variables, decisiones, iteración, conectores estándar, aprobación y manejo de errores.
- Ejecutar casos de prueba de extremo a extremo y corregir defectos.

## Duración aproximada:

- 75 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo base | `PA16_DecisionSolicitudRobusta` |
| Flujo integrador | `PA18_AbastecimientoIntegrado` |
| Entrada | Formulario y lista de P14; [política](../../Capitulo05/Practica17/recursos/PoliticaAbastecimiento.md) y diseño de P17 |
| Reutilizar | `TRY_Procesamiento`, `CATCH_NotificarError`, `Actualizar_decision`, columnas de P15 |
| Roles | Aprobador, contacto y responsable técnico autorizados; incluirlos en la lista de destinatarios permitidos |

## Instrucciones

Vas a convertir el diseño de P17 en un flujo de abastecimiento completo. No se parte de cero: PA14 registra los datos, PA16 aporta la aprobación, actualización y captura de errores. La tarea consiste en reemplazar la decisión global por las reglas del caso, conservar el registro y construir una iteración de avisos. Las pruebas empiezan en Forms y terminan en el mismo elemento de SharePoint.

### Tarea 1. Preparar la nueva versión (8 min)

**Paso 1.** Verificar que PA14 está activo y que PA16 no tiene ejecuciones pendientes ni una acción temporal de prueba. Desactivar PA16; PA15 debe seguir desactivado. Usar Guardar como para crear `PA18_AbastecimientoIntegrado` y desactivarlo mientras se edita. No enviar Forms hasta completar la nueva versión. Para aislar el caso de abastecimiento de otros tipos capturados por P14, abrir Configuración del disparador de SharePoint > Condiciones del desencadenador (Trigger conditions) y agregar `@equals(triggerBody()?['Title'],'Abastecimiento')` (en este campo se escribe con `@`). Confirmar que Title es la columna integrada de tipo de solicitud. Solo las solicitudes de ese tipo entrarán en PA18; PA14 conserva el registro de los demás tipos.

**Paso 2.** Abrir el diseño P17. Conservar disparador de creación, inicializaciones existentes, ámbitos TRY/CATCH y actualización de elemento. En el nivel principal, antes de TRY, agregar variables `varMonto` Float con Monto del disparador (usar `float(coalesce(triggerBody()?['Monto'],0))`), `varAprobador` String vacío, `varConteoAvisos` Integer = 0 y `varAvisados` Array vacío (fx `json('[]')`). Conservar las inicializaciones de varEstado y varComentario de PA16. Identificar en el diseño qué acciones modificarán cada variable y cuáles solo la consultarán.

**Paso 3.** Inicializar `varCorreosAutorizados` Array con las direcciones internas verificadas de contacto, aprobador e interesados permitidos, en minúsculas. Usar fx `json(...)` con un arreglo de cadenas, reemplazando sus elementos por las direcciones reales del laboratorio. No usar dominios de ejemplo.

### Tarea 2. Reemplazar la decisión global (21 min)

**Paso 1.** En TRY, revisar `Actualizar_decision`: cambiar el campo AprobadorAsignado al token de `varAprobador`; mantener ComentarioAprobador = `varComentario`, Estado = `varEstado` y FechaDecision = `utcNow()`. Conservar todos los campos del disparador, incluida RespuestaForms. No cambiar el ID dinámico.

**Paso 2.** Identificar las acciones de aprobación, condición y comentario heredadas de P15. Crear **antes de Actualizar_decision**, dentro de TRY, la primera Condition `Datos_completos`, con esta expresión en fx y comparación con `true` booleano:

```text
and(not(empty(trim(string(triggerBody()?['Title'])))),not(empty(trim(string(triggerBody()?['Area'])))),not(empty(trim(string(triggerBody()?['Prioridad'])))),not(empty(trim(string(triggerBody()?['Justificacion'])))),not(empty(trim(string(triggerBody()?['SolicitanteCorreo'])))),greater(variables('varMonto'),0))
```

Usar los nombres internos exactos creados en P14 (si el diseñador los muestra diferentes, seleccionar los valores dinámicos correspondientes). En No asignar `varEstado = Datos incompletos`, sin aprobación. El bloque original de aprobación se trasladará en los siguientes pasos; no guardar ni activar una versión con dos aprobaciones globales.

**Paso 3.** En Sí agregar una Condition de límite: `varMonto > 5000`. En Sí asignar `varEstado = Rechazada por límite`. En No agregar otra Condition para decidir si `varMonto > 1000`. Determinar las dos rutas a partir de la política. En la rama No (hasta 1000), agregar Set variable `varEstado` con `Aprobada automáticamente`. En Sí (más de 1000 y hasta 5000), mover/copiar o reconstruir el bloque de aprobación de P15: Start and wait, Condition de Outcome, Set variable de estado en cada rama y Set variable de comentario después de esa condición. Si copias acciones, conservar Update item fuera del árbol, con dependencia del bloque Datos_completos completo y no de una acción interna que puede omitirse. Retirar el bloque global una vez construido el nuevo bloque y volver a seleccionar el token Outcome si cambió el nombre interno.

**Paso 4.** En la rama humana, antes de Start and wait for an approval, asignar `varAprobador` a la dirección interna autorizada y configurar `Solicitar_aprobacion` con ese token (tipo Approve/Reject - First to respond). Conservar la condición de Outcome, estados y comentario; revisar el nombre interno utilizado en `body(...)` si el bloque copiado cambió de nombre. En las ramas sin aprobación dejar comentario y aprobador vacíos. Eliminar el bloque original global; debe existir una sola acción Start and wait dentro de la ruta humana.

**Paso 5.** Verificar que `Actualizar_decision` esté después del árbol completo, pero dentro de TRY; así cualquier resultado actualiza el mismo elemento una vez. No agregar otra actualización en cada rama. Guardar.

### Tarea 3. Construir la iteración y avisos (17 min)

**Paso 1.** Después de `Actualizar_decision`, aún en TRY, ajustar el correo heredado a asunto `[PA18] Decisión` y mantener ID y estado. Agregar una Condition antes de ese correo: el contacto normalizado debe existir en `varCorreosAutorizados`. Usar `contains(variables('varCorreosAutorizados'),toLower(trim(string(triggerBody()?['SolicitanteCorreo']))))` comparado con true. En Sí mover o recrear el correo heredado, con Para igual al token de SolicitanteCorreo del disparador. Eliminar la acción original si quedó fuera de Condition, para que no se envíen avisos sin autorización. Después del correo, en la misma rama, incrementar `varConteoAvisos` en 1 y usar **Anexar a variable de matriz** para agregar a `varAvisados` el contacto normalizado con `toLower(trim(string(triggerBody()?['SolicitanteCorreo'])))`. En No no agregar ninguna acción. Mantener estas acciones juntas y en orden, con ejecución posterior correcta; no contar envíos omitidos o fallidos.

**Paso 2.** Después de esa condición agregar Apply to each `Recorrer_interesados`, entrada mediante fx `split(coalesce(triggerBody()?['InteresadosCorreo'],''),';')`. Mantener ejecución secuencial. Dentro agregar Compose `Correo_normalizado` con `toLower(trim(item()))`. El arreglo de entrada es el resultado de split, incluso si contiene una cadena vacía; la condición posterior descartará ese caso. Revisar el contador antes de entrar al ciclo: comienza en cero y solo aumenta tras un envío exitoso al contacto o a un interesado.

**Paso 3.** Agregar Condition dentro del ciclo. La dirección no puede estar vacía, debe pertenecer a `varCorreosAutorizados` y no debe existir en `varAvisados`. Construir la condición combinando `not(empty(...))`, pertenencia a la lista autorizada y ausencia en la lista de avisados; reutilizar los patrones de P10–11. Comprobar la expresión con esta referencia técnica (los nombres deben coincidir con tu flujo):

```text
and(not(empty(outputs('Correo_normalizado'))),contains(variables('varCorreosAutorizados'),outputs('Correo_normalizado')),not(contains(variables('varAvisados'),outputs('Correo_normalizado'))))
```

Comparar con `true` booleano. En Sí enviar correo al interesado (solo ID y estado, sin justificación ni monto), luego anexar ese correo normalizado a `varAvisados` e incrementar `varConteoAvisos`. En No no realizar envíos.

**Paso 4.** Fuera del ciclo, dentro de TRY, agregar Compose `Resumen_integrador` con ID, estado y contador. Mantener CATCH después del ámbito TRY, con ejecución posterior solo en fallo o timeout y alerta técnica; cambiar prefijo del asunto a `[PA18] Error técnico`. Si PA16 conserva Terminate fuera del ámbito, confirmar que depende solo del CATCH exitoso, nunca de TRY exitoso. Comprobar que Update item mantiene el reintento de P16 y que no se reintenta una aprobación humana.

### Tarea 4. Ejecutar casos de aceptación (21 min)

**Paso 1.** Guardar y revisar el comprobador. Activar solo PA18 como versión decisoria; PA14 sigue activo. Enviar desde Forms los casos INT-01 a INT-04 de P17 usando justificación con el código correspondiente, tipo Abastecimiento, área Operaciones, prioridad Media. Dejar Interesados vacío en INT-02 a INT-04. Para INT-01 introducir el correo del propio solicitante dos veces (una con espacios), separado por `;`; si tienes otro interesado autorizado, agregarlo dos veces. Añadir al final un `;` para comprobar que se descarta el vacío. No introducir una dirección de terceros no autorizados. El conteo esperado se deduce del número de destinatarios únicos autorizados, incluyendo al solicitante.

**Paso 2.** Mientras se procesan, abrir el historial de PA14 y relacionar Response Id de Forms con el ID de SharePoint de `Crear_solicitud`. En el historial de PA18 localizar las ejecuciones por el ID del disparador. Responder la aprobación de INT-02 con Approve y la de INT-03 con Reject; comprobar que INT-01 e INT-04 no generan aprobación humana.

**Paso 3.** Revisar el estado final de los cuatro elementos, los comentarios y aprobador cuando corresponda, la conservación de campos y el resumen de avisos. En cada ejecución observar la inicialización de varEstado, varMonto y contador; las condiciones del árbol, el Set variable realizado, la entrada y salida de Actualizar_decision y Resumen_integrador. Para INT-01 abrir las iteraciones de `Recorrer_interesados`: comprobar Correo_normalizado, la condición de autorización/duplicado y si se ejecutaron u omitieron el correo, Append e Increment. Contrastar el contador con los envíos finales realmente exitosos (no incluir la confirmación PA14 ni los mensajes de Approvals). Verificar que no se notifique dos veces al mismo correo, que la lista de interesados vacía (INT-02 a INT-04) no produzca envío adicional y que PA15/PA16 no tengan nuevas ejecuciones. Recuperar del historial PA14 la prueba no numérica de P14: el flujo decisorio no debe activarse porque no se creó elemento. Contrastar los resultados con tu diseño de P17. Si el tiempo lo permite, probar de forma aislada la defensa de PA18 creando en la lista un elemento de laboratorio con monto 0 y contacto propio autorizado, sin usarlo como sustituto de los casos desde Forms; debe quedar Datos incompletos, sin aprobación.

**Paso 4.** Para INT-05, esperar a que terminen las ejecuciones anteriores. Insertar temporalmente Get item con ID inexistente al comienzo de TRY, antes de las decisiones (misma técnica de P16). Enviar una respuesta válida con código INT-05; comprobar fallo TRY en Get item, CATCH ejecutado con ID de elemento y ejecución, aviso técnico y ausencia de aprobación; comprobar que el estado del elemento sigue Registrado y que no se envió aviso de decisión. No confundir este fallo con Rechazada por límite. Retirar la acción temporal y guardar. Enviar un nuevo caso válido de 850 para comprobar recuperación si el tiempo y el entorno lo permiten. No usar Resubmit de una aprobación anterior.

### Tarea 5. Corregir y cerrar (8 min)

**Paso 1.** Si algún resultado contradice la política, identificar el paso afectado en el historial, corregirlo en el diseñador y repetir el caso con una respuesta nueva. Si todo coincide, verificar la eliminación del defecto temporal INT-05 y que la configuración normal quedó restaurada. Registrar brevemente en tu diseño una corrección o la comprobación de que no fue necesaria.

**Paso 2.** Conservar el diseño, la lista y las ejecuciones de PA14 y PA18. Confirmar PA14 activo, PA18 única versión decisoria activa y PA15/PA16 desactivados. No inventar un resultado de una ejecución que aún esté pendiente.

### Resultado esperado

Proceso que captura mediante Forms, registra con PA14, decide con PA18, actualiza el elemento original y notifica a contactos autorizados sin duplicados. Se comprueban aprobación automática, aprobación humana, rechazo humano, rechazo por límite y alerta de error, con variables e iteración observables en el historial. La trazabilidad usa dos IDs distintos: Response Id de Forms e ID de SharePoint; este último relaciona PA14 con PA18.

**Continuidad:** Conservar los resultados reales para presentarlos y evaluarlos en P19.

**Documentación de apoyo:** [Expresiones](https://learn.microsoft.com/en-us/azure/logic-apps/workflow-definition-language-functions-reference), [variables](https://learn.microsoft.com/en-us/power-automate/create-variable-store-values) y [Approvals](https://learn.microsoft.com/en-us/power-automate/get-started-approvals).

[Volver al índice general](../../README.md)
