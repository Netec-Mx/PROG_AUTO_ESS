# Práctica 6. Del algoritmo al primer flujo

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Crear un flujo instantáneo con entradas manuales, procesamiento y condición.
- Configurar dos resultados mediante Outlook y verificar conexiones.
- Ejecutar casos de prueba y contrastar el comportamiento.

## Duración aproximada:

- 55 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo | `PA06_ClasificarSolicitud` |
| Disparador | Manual; `Solicitud` Texto, `Solicitante` Texto, `Importe` Número |
| Regla | Importe > 1000: revisión; importe positivo <= 1000: continúa a ruta automática, después de prevalidación |
| Destino | Tu buzón interno autorizado; Office 365 Outlook |

## Instrucciones

La evaluación completa de transferencias tiene varias decisiones. El equipo va a automatizar primero la derivación de una solicitud **ya prevalidada** según su importe. La verificación de cuenta, saldo y límite diario sigue a cargo del paso previo del proceso. Así el primer flujo implementa exactamente un fragmento del algoritmo de P1–2, no una aprobación bancaria completa.

### Tarea 1. Verificar el entorno y preparar la lógica (8 min)

**Paso 1.** Abrir Power Automate, seleccionar el entorno y comprobar que la conexión Office 365 Outlook corresponde a tu buzón. En el diagrama P2 localizar la decisión de umbral posterior a las validaciones.

**Paso 2.** Predecir la ruta para SOL-2001 (1200) y SOL-2002 (850), ambas positivas y previamente validadas. Identificar en tu diagrama qué dato determina la rama. En el diseñador vas a construir una entrada manual, un resumen que procese las tres entradas, una comparación y dos salidas diferentes; no automatizar todavía el saldo, el límite diario ni una transferencia real.

### Tarea 2. Crear entradas y procesamiento (15 min)

**Paso 1.** Ir a **Crear > Flujo de nube instantáneo**. Nombrar `PA06_ClasificarSolicitud` y elegir el disparador manual. En la tarjeta del disparador, seleccionar **Agregar una entrada > Texto** para `Solicitud` y `Solicitante`; agregar **Número** para `Importe`. No usar Texto para importe. Mantener las tres entradas requeridas si el diseñador ofrece la opción; si no, introducirlas siempre en las pruebas.

**Paso 2.** Agregar **Operaciones de datos > Redactar (Compose)**. Renombrar `Resumen_solicitud`. En Entradas construir un resumen de tres líneas (Solicitud, Solicitante e Importe). Después de cada etiqueta insertar el token real correspondiente desde contenido dinámico, no un ejemplo de importe ni el nombre literal del campo. Esta operación transforma las tres entradas en una sola salida de texto que se reutilizará en los avisos; comprobar que el diseñador muestra tres tokens.

**Paso 3.** Guardar y comprobar que el diseñador no muestre advertencias por entradas o conexión.

### Tarea 3. Construir la condición y las notificaciones (18 min)

**Paso 1.** Agregar **Control > Condición** después de Compose. En la izquierda seleccionar el contenido dinámico `Importe`; a partir de tu diagrama elegir el operador que envíe a revisión solo los importes superiores a 1000. En la derecha introducir `1000` como número (Expresión `1000` si el editor lo interpreta como texto). Comprobar que el operador elegido excluye el valor exacto de 1000 de la revisión. Renombrar `Requiere_revision`.

**Paso 2.** En la rama Sí, agregar **Office 365 Outlook > Enviar un correo electrónico (V2)**. En Para usar el buzón autorizado; en asunto escribir `[PA06] Revisión requerida` e insertar `Solicitud`; en cuerpo insertar la salida de `Resumen_solicitud` y explicar que debe intervenir un analista.

**Paso 3.** En la rama No, agregar otra acción Enviar correo (V2), al mismo destinatario, con asunto `[PA06] Ruta automática` y el mismo resumen; aclarar que corresponde a una solicitud previamente validada, sin transferencia efectiva.

**Paso 4.** Comprobar que ambas acciones están en ramas distintas, no después de la condición. Guardar.

### Tarea 4. Ejecutar y comprobar (14 min)

**Paso 1.** Seleccionar **Probar > Manualmente > Probar / Ejecutar flujo**. Ingresar `SOL-2001`, `Operaciones`, `1200`. Abrir historial de ejecuciones de Mis flujos, seleccionar la ejecución y expandir el disparador, `Resumen_solicitud`, `Requiere_revision` y la acción de correo realizada. Confirmar la entrada numérica 1200, que la salida de Compose contiene los tres valores introducidos, que Condition resulta verdadera y que solo se ejecutó el correo de revisión. Abrir el mensaje recibido y comprobar código e importe; el correo debe consumir la salida de Compose, no valores escritos de antemano.

**Paso 2.** Repetir con `SOL-2002`, `Operaciones`, `850`. Confirmar rama No, mensaje distinto y rama Sí omitida. Abrir Compose en el historial de esta segunda ejecución: el texto debe cambiar al código y monto de esta ejecución. Comparar las dos ejecuciones con tu predicción; en ambas debe existir exactamente un aviso de la ruta correspondiente. Si la condición no corresponde, verificar el tipo Número y operador. Si falla Outlook, reparar la conexión y probar con un nuevo código.

**Paso 3.** Conservar ambos resultados en el historial. Guardar el flujo sin introducir más controles todavía: la validación de entradas será la mejora de P7.

### Resultado esperado

Flujo instantáneo propio con tres entradas, Compose, una condición numérica y dos avisos mutuamente excluyentes. Las dos ejecuciones demuestran la ruta esperada y permiten revisar los datos dinámicos.

**Continuidad:** Mantener PA06 disponible para P7 y P8.

**Documentación de apoyo:** [Flujos de nube](https://learn.microsoft.com/es-es/power-automate/overview-cloud) y [Outlook](https://learn.microsoft.com/en-us/connectors/office365/).

[Volver al índice general](../../README.md)
