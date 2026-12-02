# Práctica 10. Contador y acumulador sobre un conjunto de datos

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Definir un arreglo de datos en el flujo.
- Recorrer los registros con Apply to each y aplicar una condición.
- Generar un contador y un acumulador de importes aprobados, y probarlos.

## Duración aproximada:

- 45 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo | `PA10_ConsolidarOperaciones` |
| Datos | [Operaciones.json](recursos/Operaciones.json) — seis registros, mismo esquema para P11 |
| Variables | `varRegistros` Array, `varContadorAprobados` Integer, `varImporteAcumulado` Float |
| Condición | Estado = `Aprobado`, importe convertible; conservar los pendientes sin cambios |

## Instrucciones

La mesa necesita calcular cuántas operaciones de abastecimiento ya están aprobadas y su importe total, sin sumar registros pendientes. El arreglo conserva seis registros de operaciones. El estado refleja la decisión ya registrada, no una nueva aprobación. Vas a construir un procesamiento por lote dentro de Power Automate.

### Tarea 1. Analizar el conjunto (5 min)

**Paso 1.** Abrir el JSON en el navegador o editor de texto. Identificar Id, Categoría, Estado, Importe, fecha y prioridad. Observar que SOL-001 tiene importe como texto y los demás son números. Recorrer los seis registros en orden. Como en la prueba de escritorio P3, prever para cada elemento si la condición será verdadera y si el contador y acumulador aumentarán o permanecerán iguales. Calcular el consolidado sin escribirlo en el flujo. El conjunto se almacenará dentro del flujo; no dependerá de un archivo externo durante la ejecución.

**Paso 2.** Crear un flujo instantáneo manual con el nombre indicado; no necesita entradas.

### Tarea 2. Inicializar datos y variables (9 min)

**Paso 1.** Agregar **Inicializar variable**: Nombre `varRegistros`, tipo Array. Descargar y abrir el JSON; copiar el arreglo completo al campo Valor. Si el campo no reconoce el literal como arreglo, utilizar Expresión `json(...)` envolviendo el texto JSON completo en comillas simples; no agregar comillas dobles alrededor del arreglo. Verificar que el valor sea Array, no String.

**Paso 2.** Agregar otras dos inicializaciones en el nivel principal: `varContadorAprobados` Integer = 0 y `varImporteAcumulado` Float = 0. Guardar.

### Tarea 3. Recorrer y consolidar (18 min)

**Paso 1.** Agregar **Control > Aplicar a cada uno (Apply to each)**, renombrar `Recorrer_registros` y elegir `varRegistros` como entrada. Mantener la concurrencia desactivada. Como primera acción dentro del ciclo agregar Compose `Estado_antes`: en Entradas escribir etiquetas Id, Contador y Acumulador e insertar, respectivamente, `item()?['Id']` mediante fx y los dos tokens de variables. Esta salida conserva una instantánea antes de decidir, no modifica las variables.

**Paso 2.** Dentro del ciclo, después de Estado_antes, agregar Condition. En el primer campo, mediante fx, utilizar `item()?['Estado']`; comparar con `Aprobado`. En la rama Sí agregar una segunda Condition que compruebe que el importe es convertible mediante `isFloat(trim(string(item()?['Importe'])),'en-US')` comparado con `true` (booleano). No convertir a número antes de esa comprobación.

**Paso 3.** Dentro de la rama válida agregar **Incrementar variable (Increment variable)** y elegir `varContadorAprobados`; valor 1. Agregar otra acción Increment variable, elegir `varImporteAcumulado` y construir el valor numérico a partir de `Importe` del elemento actual, utilizando el patrón de validación anterior y `float(trim(string(item()?['Importe'])),'en-US')`. No usar Set variable con autorreferencia. Mantener las ramas negativas sin incremento. Después de la condición exterior, aún dentro de Apply to each, agregar Compose `Estado_despues` con los mismos tres tokens/etiquetas de Estado_antes; así se pueden contrastar ambas instantáneas incluso cuando se omiten los incrementos.

**Paso 4.** Fuera del ciclo agregar Compose `Resumen_consolidado` que muestre contador y acumulador mediante sus tokens. Guardar.

### Tarea 4. Comprobar el consolidado (9 min)

**Paso 1.** Ejecutar el flujo. En el historial abrir `Recorrer_registros` y navegar por sus seis iteraciones. En cada una revisar Estado_antes, las condiciones, las acciones Increment variable ejecutadas u omitidas y Estado_despues. Comprobar que un aprobado válido aumenta el contador en una unidad y el acumulador en su importe; un pendiente conserva ambos. El estado posterior de una iteración debe coincidir con el anterior de la siguiente. Revisar especialmente SOL-001 (importe textual) y SOL-002 (pendiente). Revisar `Resumen_consolidado` y compararlo con el cálculo manual, no con un número fijo ingresado en Compose. El control de aceptación del conjunto original es 4 aprobados y 4000,50 acumulados.

**Paso 2.** Cambiar temporalmente el estado de SOL-002 a `Aprobado` y su Importe a `"no-numero"` dentro del arreglo. Guardar y ejecutar; el registro no debe contarse ni provocar una conversión fallida.

### Tarea 5. Restaurar y cerrar (4 min)

**Paso 1.** Restaurar los datos del archivo de entrada, guardar y repetir si la prueba de validación no coincidió. Verificar que la acumulación se reinicia por ejecución y no se comparte con otros flujos.

### Resultado esperado

Flujo con seis iteraciones, contador 4 y acumulador 4000,50 para el arreglo original. La prueba de dato no numérico no altera el consolidado ni provoca fallo de conversión.

**Continuidad:** P11 reutiliza el mismo archivo de operaciones; conservar el arreglo y los resultados originales.

**Documentación de apoyo:** [Variables](https://learn.microsoft.com/en-us/power-automate/create-variable-store-values) y [funciones](https://learn.microsoft.com/en-us/azure/logic-apps/workflow-definition-language-functions-reference).

[Volver al índice general](../../README.md)
