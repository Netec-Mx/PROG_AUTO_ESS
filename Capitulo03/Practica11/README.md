# Práctica 11. Expresiones y operaciones con datos

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Aplicar expresiones de texto, fechas y números.
- Filtrar y transformar datos con Compose, Filter array y Select.
- Comprobar las salidas de cada operación.

## Duración aproximada:

- 35 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo | `PA11_ReporteOperaciones` |
| Entrada | [Operaciones.json](../../Capitulo03/Practica10/recursos/Operaciones.json) |
| Salida | Código, categoría en mayúsculas sin espacios, fecha dd/MM/yyyy, importe y valor con recargo de ejercicio 19 % (no regla fiscal) |

## Instrucciones

El equipo debe preparar un reporte de las operaciones aprobadas para revisar importes y categorías sin recorrer manualmente cada registro. Se utiliza exactamente el conjunto de datos anterior. El objetivo es transformar, no volver a aprobar ni alterar las operaciones originales.

### Tarea 1. Cargar el arreglo (6 min)

**Paso 1.** Crear flujo instantáneo manual sin entradas. Agregar Compose `Datos_operaciones` y cargar el JSON completo con `json(...)` mediante fx, de modo que su salida sea un Array (no texto). Si se copia un literal al campo, verificar en una ejecución que sea arreglo.

**Paso 2.** Examinar en el JSON SOL-001, SOL-002 y SOL-004. Identificar qué registro debe quedar fuera por su estado, qué categoría requiere normalización, qué importe llega como texto y qué fecha debe transformarse. El recargo del 19 % es únicamente un cálculo del ejercicio, no un impuesto real.

### Tarea 2. Filtrar los registros (8 min)

**Paso 1.** Agregar **Operaciones de datos > Filtrar matriz (Filter array)**, renombrar `Filtrar_aprobados`, usar como From la salida de `Datos_operaciones`. Configurar una condición por `item()?['Estado']` igual a `Aprobado`.

**Paso 2.** Agregar un segundo Filter array `Filtrar_importes_validos`, con From el Body del filtro anterior; comprobar `isFloat(trim(string(item()?['Importe'])),'en-US')` igual a booleano `true`. Así no se evalúa `float()` sobre texto inválido.

### Tarea 3. Transformar y calcular (12 min)

**Paso 1.** Agregar **Operaciones de datos > Seleccionar (Select)**, renombrar `Seleccionar_reporte`. En From usar Body de `Filtrar_importes_validos`. En Map crear cinco claves en la columna izquierda y, para cada valor de la derecha, seleccionar fx y construir la expresión correspondiente. En Select, `item()` representa un registro del arreglo filtrado, no el arreglo completo. Usar estas pistas y el [apoyo de sintaxis](../../REFERENCIA_TECNICA.md):

| Clave | Campo / función a utilizar |
|---|---|
| Codigo | `item()?['Id']` |
| CategoriaNormalizada | `toUpper()` y `trim()` sobre `Categoria` |
| FechaFormato | `formatDateTime()` con `dd/MM/yyyy` sobre `FechaSolicitud` |
| Importe | `float()` sobre `trim(string(...))`, locale `en-US` |
| ImporteConRecargo | `mul()` con el importe convertido y `1.19` |

Introducir cada valor mediante fx. Como ejemplo de sintaxis para una operación anidada: `toUpper(trim(item()?['Categoria']))`. Para la fecha, usar el campo FechaSolicitud como primer argumento y el patrón indicado como segundo. Para el importe, reutilizar la conversión de P10; para el recargo, multiplicar esa conversión por 1.19. Construir las expresiones y comprobar que las dos últimas claves son números, no cadenas. No copiar un arreglo de salida ya calculado.

**Paso 2.** Agregar Compose `Cantidad_aprobados` con `length(body('Seleccionar_reporte'))`. Guardar.

### Tarea 4. Verificar el reporte (9 min)

**Paso 1.** Ejecutar y abrir las salidas de Compose, los filtros y Select. Comparar las salidas de las cuatro operaciones por etapa: Compose conserva los seis registros originales; el primer Filter array conserva únicamente aprobados; el segundo excluye importes no convertibles; Select conserva el número de registros válidos pero cambia su estructura a cinco claves. En SOL-001 verificar texto limpio, fecha presentada como 01/10/2026, importe numérico (sin comillas en la salida JSON) y recargo calculado. En SOL-004 comprobar el cálculo manual 1500 × 1,19 = 1785. Confirmar que `Cantidad_aprobados` coincide con el número de objetos del reporte y no con una constante.

**Paso 2.** Cambiar temporalmente el importe de SOL-001 a `"no-numero"` en Compose; ejecutar y confirmar que el segundo filtro lo excluye antes de Select. Restaurar el arreglo original y guardar; volver a ejecutar para verificar que regresan los cuatro objetos y el recuento original. Si una expresión falla, localizar si el problema es de tipo, nombre del campo o argumento de la función, corregirla y repetir.

### Resultado esperado

Reporte de cuatro operaciones aprobadas, con datos normalizados, fechas y valores calculados. La prueba de importe no convertible demuestra que Filter array protege la transformación.

**Continuidad:** Los estados y prioridades de operaciones se retoman en P12 para el seguimiento programado.

**Documentación de apoyo:** [Operaciones de datos](https://learn.microsoft.com/en-us/power-automate/data-operations) y [funciones](https://learn.microsoft.com/en-us/azure/logic-apps/workflow-definition-language-functions-reference).

[Volver al índice general](../../README.md)
