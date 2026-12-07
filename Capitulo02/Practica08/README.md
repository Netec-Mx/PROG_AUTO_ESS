# Práctica 8. Ejecución, historial y depuración

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Ejecutar el flujo con datos distintos.
- Interpretar entradas y salidas de acciones en el historial.
- Introducir, diagnosticar y corregir un error guiado.

## Duración aproximada:

- 22 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo | `PA06_ClasificarSolicitud`, mejorado en P7 |
| Prueba guiada | Cambiar temporalmente el operador > por >= en `Requiere_revision` |
| Datos | Importes 1000, 1001 y 0; código distinto por ejecución |

## Instrucciones

Un flujo puede finalizar con estado Correcto y aun así tomar una decisión de negocio incorrecta. Vas a reproducir un defecto de frontera en PA06, localizarlo mediante el historial y corregirlo.

### Tarea 1. Reproducir el defecto (5 min)

**Paso 1.** Abrir PA06 en edición y verificar que la condición de importe positivo funciona. Cambiar únicamente el operador de `Requiere_revision` a **mayor o igual que 1000** y guardar.

**Paso 2.** Ejecutar el flujo con `SOL-2003`, solicitante Operaciones e importe 1000. Antes de abrir el resultado, predecir qué ruta debería tomar según la política. Revisar qué notificación llega, sin corregir aún.

### Tarea 2. Inspeccionar el historial (7 min)

**Paso 1.** Desde Mis flujos abrir PA06 y su historial. Seleccionar la ejecución de SOL-2003. Expandir el disparador (entradas reales), `Resumen_solicitud` (salida de texto), condición `Importe_invalido` y `Requiere_revision`. Para cada tarjeta abrir Entradas y Salidas y seguir el mismo importe a través de la ejecución. Si el diseñador no muestra el booleano de Condition explícitamente, deducirlo de la rama ejecutada y comprobar qué acción quedó omitida; no inferirlo solo del estado general.

**Paso 2.** Abrir las entradas/salidas de la condición y determinar la razón por la cual tomó la rama observada. Distinguir **Correcto** técnicamente de un resultado de negocio incorrecto. Localizar el comparador responsable.

### Tarea 3. Corregir y volver a probar (7 min)

**Paso 1.** Volver a Editar, restaurar el operador **mayor que 1000**, guardar y ejecutar un código nuevo con importe 1000. Comprobar la ruta automática.

**Paso 2.** Ejecutar con `SOL-2005` / 1001 y `SOL-2006` / 0. Comparar la ejecución corregida de 1000 con estos casos. Utilizar las siguientes comprobaciones directamente en el historial, sin crear un reporte adicional:

| Caso | Qué debes observar |
|---|---|
| 1000 antes de corregir | Importe real, operador incorrecto, rama tomada y correo |
| 1000 después de corregir | Mismo importe, operador restaurado y cambio de rama |
| 1001 | Resultado de la comparación y correo correspondiente |
| 0 | Validación previa, Terminate y condición de umbral omitida |

Comprobar los valores de entrada y salida de cada acción ejecutada y explicar por qué las demás fueron omitidas.

### Tarea 4. Cerrar la depuración (3 min)

**Paso 1.** Comparar el historial de antes/después de 1000. Explicar en una frase el defecto y cómo lo corregiste; comprobar que 1001 y 0 mantienen el comportamiento esperado. Dejar el flujo guardado con el operador correcto.

### Resultado esperado

Historial con la ejecución defectuosa y su nueva ejecución corregida, además de dos casos de contraste. Se puede demostrar qué dato y qué operador causaron el defecto.

**Continuidad:** La condición y la técnica de depuración servirán para P9–12.

[Volver al índice general](../../README.md)
