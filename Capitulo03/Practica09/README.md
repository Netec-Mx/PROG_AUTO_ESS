# Práctica 9. Automatización de una tarea con variables y condición de negocio

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Construir un flujo instantáneo con variables y condición de negocio.
- Probar y corregir la lógica con valores menores, iguales y mayores al límite.

## Duración aproximada:

- 35 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo | `PA09_EvaluarSolicitudOperacion` |
| Entradas | `Solicitud` Texto, `Area` Texto, `Monto` Número |
| Variables | `varMonto` Float, `varLimite` Float = 1000, `varResultado` String |
| Datos | OC-4101 / Operaciones / 850; OC-4102 / Tecnología / 1000; OC-4103 / Servicio / 1500; OC-4104 / Operaciones / 0 |

## Instrucciones

El banco aplica la misma idea de umbrales a las solicitudes de abastecimiento de sus áreas. A diferencia de una transferencia, aquí se evalúa el importe estimado de un pedido de insumos. El resultado es preliminar: dentro de política o requiere revisión. Usarás variables para separar el valor de entrada, el límite y el resultado.

### Tarea 1. Diseñar la decisión (5 min)

**Paso 1.** Revisar el alcance: monto positivo y menor o igual a 1000 está dentro de política; superior requiere revisión; monto no positivo se marca inválido. Predecir los resultados de las cuatro solicitudes.

**Paso 2.** Abrir Power Automate y crear un nuevo flujo instantáneo con disparador manual.

### Tarea 2. Construir variables y condiciones (16 min)

**Paso 1.** Agregar las tres entradas en el disparador con los tipos de la tabla. En el nivel principal agregar tres acciones **Inicializar variable** (una por variable). Completar Nombre, Tipo y Valor de acuerdo con esta tabla; insertar el token Monto real en el primer valor y convertirlo con `float()` si el editor requiere un Float.

| Variable | Tipo | Estado inicial | Papel durante la ejecución |
|---|---|---|---|
| varMonto | Float | Monto recibido | Se lee en ambas decisiones; no se modifica |
| varLimite | Float | 1000 | Valor de comparación; permanece fijo |
| varResultado | String | Pendiente de evaluación | Cambia según la rama que se ejecuta |

No escribir una constante para varMonto ni inicializar varResultado directamente con el resultado esperado.

**Paso 2.** Agregar una Condition que compruebe `varMonto > 0`. En la rama No utilizar **Establecer variable (Set variable)** para asignar `Monto inválido` a `varResultado`.

**Paso 3.** En la rama Sí agregar otra Condition, usando los tokens de variables para comparar `varMonto` con `varLimite`. Elegir el operador que incluya exactamente 1000 dentro de política. Si la comparación resulta verdadera, usar Set variable para asignar `Dentro de política`; si es falsa, asignar `Requiere revisión`. Mantener `Monto inválido` solo en la rama No de la primera condición. No sobrescribir la variable después de las condiciones.

### Tarea 3. Producir una salida (6 min)

**Paso 1.** Fuera de ambas condiciones agregar Compose `Resumen_evaluacion` con código, área, monto, límite y variable de resultado mediante contenido dinámico. No crear un segundo `varResultado` ni establecerlo fuera de sus ramas.

**Paso 2.** Guardar y revisar que el Compose esté después del bloque completo.

### Tarea 4. Ejecutar y corregir (8 min)

**Paso 1.** Ejecutar las cuatro solicitudes de la tabla. Para OC-4102 (1000), abrir las tres inicializaciones, las dos condiciones, la única acción Set variable ejecutada y `Resumen_evaluacion`: comprobar varMonto=1000, varLimite=1000, resultado inicial Pendiente de evaluación y resultado final según la regla. Repetir la comprobación de rama y resumen para 850, 1500 y 0. En 0 la segunda condición debe estar omitida; en las demás debe ejecutarse. Verificar que cada ejecución empieza con el estado inicial y que solo una ruta asigna el resultado. Contrastar con tus cuatro predicciones.

**Paso 2.** Si una rama difiere de la predicción, corregir el operador o el tipo de variable; repetir el caso afectado y conservar el resultado.

### Resultado esperado

Flujo independiente que devuelve un resumen con datos y decisión para cada solicitud, utilizando variables de entrada, límite y resultado, y valida la frontera de 1000.

**Continuidad:** En P10 y P11 se procesarán lotes de solicitudes, en lugar de evaluarlas una por una.

**Documentación de apoyo:** [Variables de Power Automate](https://learn.microsoft.com/en-us/power-automate/create-variable-store-values).

[Volver al índice general](../../README.md)
