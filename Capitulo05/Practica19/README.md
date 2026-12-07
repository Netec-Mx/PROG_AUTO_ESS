# Práctica 19. Presentación y evaluación del caso integrador

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Presentar el diseño y funcionamiento de la solución.
- Evaluar lógica, funcionamiento, validaciones, manejo de errores y documentación con una rúbrica observable.
- Recibir retroalimentación e identificar oportunidades de evolución hacia RPA.

## Duración aproximada:

- 25 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Insumos | Documento y diagrama de P17; formulario, lista, PA14 y PA18; historial de pruebas de P18 |
| Modalidad | Parejas: cada persona demuestra y evalúa a la otra; si se trabaja individualmente, autoevaluación con retroalimentación externa pendiente |
| Producto | Retroalimentación breve y puntuación en el documento de diseño |

## Instrucciones

El caso integrador no se considera terminado solo porque el diseñador permite guardar el flujo. Vas a demostrar que resuelve el proceso, cumple sus reglas, permite explicar sus errores y puede mantenerse. La evaluación se realizará en parejas para que todos participen dentro del tiempo. En trabajo individual, demostrar el proceso recorriendo los mismos artefactos, aplicar la rúbrica como autoevaluación y dejar explícito que la retroalimentación externa está pendiente; no inventarla.

### Tarea 1. Preparar la demostración (5 min)

**Paso 1.** Abrir el documento de diseño, el formulario, la lista de SharePoint y los historiales PA14/PA18. Localizar las ejecuciones de INT-01, INT-02 o INT-03, INT-04 y la de error de INT-05, además de la prueba inválida de PA14 (P14). Distinguir Response Id e ID de SharePoint.

**Paso 2.** Seleccionar una prueba positiva y una negativa o técnica que puedas explicar sin crear solicitudes adicionales. Tener disponible el diagrama y la configuración TRY/CATCH. Identificar en qué historial está la evidencia de cada criterio de la rúbrica: captura y creación (PA14), decisión y estado/avisos (PA18), validación negativa y alerta (PA14/PA18), diseño y corrección (Word/diagrama P17).

### Tarea 2. Presentar y evaluar en parejas (14 min)

**Paso 1.** Durante 7 minutos por persona, explicar qué problema resuelve el caso, qué entradas usa, cómo decide y cómo itera los interesados. Mostrar una ejecución correcta desde Forms hasta el elemento de SharePoint y otra ruta con rechazo o fallo. Abrir las tarjetas de entrada/salida de la condición decisiva, la actualización del elemento y el resumen de avisos; señalar en el diagrama los bloques que les corresponden. Mostrar además, de forma breve, el historial de una aprobación humana y del fallo técnico si no eran los dos casos elegidos. Explicar la corrección o comprobación de P18 y cómo se evita enviar a destinatarios no autorizados.

**Paso 2.** La persona evaluadora aplica la rúbrica mientras observa el flujo, el documento y el historial. No asignar una calificación alta si solo se muestra una captura de diseño sin resultado. Usar el máximo, la mitad del máximo o cero según los indicadores:

| Criterio | Máximo | Completo (máximo) | Parcial (mitad) | No demostrado (0) |
|---|---:|---|---|---|
| Lógica y diseño | 25 | Política, algoritmo, diagrama, rutas y variables coherentes | Una omisión sin alterar todas las rutas | Diseño no corresponde al flujo |
| Funcionamiento | 35 | Registro, decisión y avisos demostrables con IDs y estado; rutas de aprobación y rechazo | Parte del recorrido o una ruta sin evidencia | Sin ejecución verificable |
| Validaciones y errores | 25 | Dato inválido, límite y fallo técnico comprobables; TRY/CATCH y recuperación explicados | Alguna prueba pendiente, pero controles identificables | Controles ausentes o sin evidencia |
| Documentación | 15 | Diseño, casos y corrección/validación actualizados | Documento incompleto pero interpretable | Sin documentación útil |

Sumar los cuatro valores sobre 100 (se admiten medios puntos). En la sección Criterios de aceptación del Word, debajo de las pruebas, registrar únicamente los cuatro puntajes, el total y una evidencia concreta por criterio: por ejemplo, nombre de acción, caso INT e ID del elemento o sección del diseño. Para un criterio parcial o no demostrado, anotar qué faltó comprobar; no asignar el máximo por intención ni por tener el flujo guardado. Si alguna prueba no se pudo ejecutar, reconocerlo como evidencia pendiente.

### Tarea 3. Retroalimentación y evolución (6 min)

**Paso 1.** Intercambiar la retroalimentación en pareja: identificar una fortaleza verificable y una mejora concreta vinculada a una prueba o al diseño. Si trabajas individualmente, registrar la mejora identificada en la autoevaluación y distinguirla de una retroalimentación externa pendiente. Registrar la puntuación y la mejora en el documento de diseño.

**Paso 2.** Identificar una actividad del proceso que podría evolucionar hacia RPA de escritorio si no existe un conector autorizado (por ejemplo, captura en un sistema heredado). Justificar repetitividad, necesidad de interfaz y excepción humana; no implementar un robot ni ampliar el flujo.

**Paso 3.** Comprobar que el flujo final y su diseño quedan guardados. Desactivar PA14 y PA18 si ya no se utilizarán; conservar las ejecuciones y recursos para consulta.

### Resultado esperado

Presentación con evidencia de diseño, funcionamiento y control de errores, evaluación por pares con puntuación observable y retroalimentación. Se identifica una posibilidad razonada de evolución a RPA sin incorporar herramientas fuera del alcance.

**Continuidad:** Cierre del curso; conservar los artefactos construidos y desactivar las automatizaciones de laboratorio que ya no se usarán.

[Volver al índice general](../../README.md)
