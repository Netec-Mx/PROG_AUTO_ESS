# Práctica 1. De un problema a un algoritmo con apoyo de Copilot Chat

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Definir objetivo, entradas, salidas y restricciones del proceso.
- Redactar un algoritmo propio en lenguaje natural.
- Detectar vacíos y excepciones con Copilot Chat y validar sus sugerencias.

## Duración aproximada:

- 25 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Política operativa | [PoliticaTransferencias.md](recursos/PoliticaTransferencias.md) |
| Archivo de trabajo | [HojaTrabajoAlgoritmo.docx](recursos/HojaTrabajoAlgoritmo.docx) |
| Aplicaciones | Word para la Web y Microsoft 365 Copilot Chat (o asistente autorizado) |
| Producto | `Algoritmo_TransferenciaInterna.docx` en Modulo-01 |

## Instrucciones

La mesa de operaciones bancarias necesita un procedimiento uniforme para evaluar transferencias internas. Vas a actuar como analista: interpretar la política, convertirla en instrucciones y revisar las excepciones con Copilot Chat. La política es el insumo del problema, no una solución. No se ejecutan transferencias.

### Tarea 1. Analizar la solicitud (5 min)

**Paso 1.** Leer la política y el ejemplo SOL-1001. Identificar qué decisión debe tomar operaciones y qué información necesita antes de decidir.

**Paso 2.** Descargar la hoja de trabajo, subirla a OneDrive/Modulo-01, abrirla en Word para la Web y renombrarla `Algoritmo_TransferenciaInterna.docx`. Completar la sección Objetivo con una frase que indique qué se decide, para quién y para qué. En Entradas y salidas, crear una lista con el nombre, tipo (texto, número o booleano) y significado de cada dato de la política. Distinguir los datos recibidos de los que calcula el algoritmo. Para la salida, definir una decisión y su razón; incluir el estado posterior de total diario, contador y acumulador. No copiar la política completa.

### Tarea 2. Construir el algoritmo (9 min)

**Paso 1.** En Restricciones y excepciones, separar las comprobaciones que bloquean la operación de la decisión por umbral. Convertir cada restricción en una pregunta que pueda responderse Sí/No. En el mismo apartado, indicar de dónde sale el valor inicial del total diario, qué cuenta el contador y qué suma el acumulador. Decidir cuándo deben conservarse o cambiarse. Para la prueba de escritorio posterior, se parte de cero en el lote; para SOL-1001 el total previo es el de la política.

**Paso 2.** Escribir una secuencia ordenada de instrucciones en lenguaje natural. Usar el patrón «Leer datos → evaluar una pregunta → elegir una ruta → producir resultado» para ordenar tus instrucciones. Incluir una salida con razón para cada rechazo, revisión y aprobación; especificar qué hacer con cada variable y dónde finaliza cada ruta. Evitar que un rechazo siga evaluando otras decisiones. No usar todavía funciones de Excel o sintaxis de Power Automate.

**Paso 3.** Revisar el recorrido: ¿se verifica el saldo antes de autorizar?, ¿qué pasa exactamente al llegar a 1000 o al límite diario? No copiar el texto de la política como algoritmo.

### Tarea 3. Detectar vacíos con IA (7 min)

**Paso 1.** Abrir Copilot Chat, pegar las condiciones de operación de la política, tu objetivo, restricciones y algoritmo y enviar este prompt después de añadir tus propias decisiones:

```text
Actúa como revisor de lógica de procesos bancarios. Contrasta el algoritmo que adjunto con la política indicada. Identifica hasta tres datos faltantes, excepciones o decisiones ambiguas. Para cada uno explica el riesgo y propone un caso de prueba. No reemplaces mi algoritmo ni inventes reglas.
```

**Paso 2.** Comparar las propuestas con la política; registrar en la hoja una recomendación aceptada, ajustada o descartada y explicar el motivo. Corregir el algoritmo si una observación válida afecta el resultado.

### Tarea 4. Comprobar el diseño (4 min)

**Paso 1.** Usar la tabla Pruebas de la hoja. Recorrer SOL-1001 con los datos de la política, iniciando contador y acumulador en 0. Para la segunda fila, mantener esos datos pero cambiar únicamente el importe a 1001; ambas pruebas son independientes (total previo 3200). Predecir la ruta, seguir tus instrucciones paso a paso y anotar decisión, razón y los tres valores finales. Si el total diario o el contador cambian en una revisión, localizar la instrucción que los cambia y corregirla. Comparar con la política, no con una respuesta de Copilot sin verificar.

**Paso 2.** Guardar el documento. Comprobar que otra persona podría seguir las instrucciones y obtener una decisión única sin agregar información.

### Resultado esperado

Un algoritmo propio con objetivo, entradas, salidas, restricciones, secuencia verificable y revisión crítica de IA. Los dos casos demuestran que las decisiones y los cambios de variables respetan la política.

**Continuidad:** Usar ese mismo documento en P2, sin cambiar la política.

**Documentación de apoyo:** [Copilot Chat](https://m365.cloud.microsoft/chat).

[Volver al índice general](../../README.md)
