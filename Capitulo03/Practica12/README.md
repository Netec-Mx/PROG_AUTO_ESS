# Práctica 12. Decisiones múltiples y flujo programado

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Crear un flujo programado con recurrencia.
- Implementar decisiones múltiples con Switch.
- Verificar el resultado de las ramas y una ejecución periódica.

## Duración aproximada:

- 25 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo | `PA12_SeguimientoSolicitudes` |
| Disparador | Recurrence; cada 5 minutos durante la prueba |
| Datos de cola | Cuatro registros incluidos en la guía |
| Salida | Clasificación operativa en el historial; sin envío repetitivo de correos |

## Instrucciones

El equipo de operaciones necesita revisar periódicamente las solicitudes pendientes, distinguiendo atención urgente, normal, baja o no contemplada. Usarás una pequeña cola de seguimiento derivada de los registros de operaciones; no se crean solicitudes nuevas ni se modifican las anteriores.

### Tarea 1. Crear la programación (5 min)

**Paso 1.** En Power Automate elegir **Crear > Flujo de nube programado**, nombre indicado e intervalo de 5 minutos, con inicio cercano según la zona horaria mostrada. Abrir el diseñador y revisar Frecuencia = Minuto e Intervalo = 5. Si el plan impone un intervalo mayor, usar el permitido y documentar la limitación.

**Paso 2.** Agregar Compose `Cola_pendiente` mediante Expresión fx con `json(...)` y este arreglo:

```json
[{"Id":"SOL-002","Prioridad":"Urgente"},{"Id":"SOL-005","Prioridad":"Normal"},{"Id":"SEG-003","Prioridad":"Baja"},{"Id":"SEG-004","Prioridad":"Sin clasificar"}]
```

### Tarea 2. Construir Switch (12 min)

**Paso 1.** Agregar Apply to each con la salida de `Cola_pendiente`. Dentro del ciclo agregar **Control > Cambiar (Switch)**; en On usar fx `item()?['Prioridad']`.

**Paso 2.** Configurar tres casos de texto exactos: `Urgente`, `Normal`, `Baja`; mantener Default. Para cada caso, agregar Compose dentro de su propia rama. Construir la salida con el Id actual (fx `item()?['Id']`), el valor Prioridad del registro (fx `item()?['Prioridad']`) y la instrucción de seguimiento que corresponda. Elegir las instrucciones según la necesidad operativa: atención inmediata para urgente, atención estándar para normal, planificación para baja y corrección de clasificación para valores no reconocidos. No usar Id fijos ni un Compose fuera de Switch que genere siempre el mismo mensaje. No agregar condiciones independientes que puedan dispararse simultáneamente.

**Paso 3.** Guardar y activar. Verificar que cada caso tenga una única acción y que Default esté previsto.

### Tarea 3. Probar la recurrencia (8 min)

**Paso 1.** Consultar el historial tras una ejecución programada. Si está disponible, utilizar Probar manualmente para validar las ramas mientras llega la recurrencia; no confundir esta ejecución con la programada. Abrir las cuatro iteraciones y verificar que cada registro entra a un único caso, incluyendo Default. Comparar la entrada On de Switch con la prioridad del elemento y la salida del Compose ejecutado. Comprobar SOL-002, SOL-005, SEG-003 y SEG-004: los cuatro deben conservar su identificador y producir una instrucción distinta; las ramas no seleccionadas quedan omitidas. Esta comprobación demuestra decisiones múltiples sobre datos, no cuatro ejecuciones de prueba con el mismo valor.

**Paso 2.** Comprobar la fecha/hora de una activación programada; si todavía no se produjo, mantener el flujo activo mientras se inicia la siguiente actividad y revisar al llegar el intervalo real, sin detener todo el grupo. Una vez verificada, desactivar PA12 para evitar ejecuciones repetitivas. Si no ocurrió dentro de la sesión, registrar la limitación y no declarar comprobada la recurrencia.

### Resultado esperado

Flujo programado con Switch y cuatro recorridos observables; historial con activación por recurrencia cuando la frecuencia del entorno permite comprobarla.

**Continuidad:** La prioridad se conservará como dato en el proceso de solicitudes de Microsoft 365.

**Documentación de apoyo:** [Flujos de nube programados](https://learn.microsoft.com/en-us/power-automate/run-scheduled-tasks).

[Volver al índice general](../../README.md)
