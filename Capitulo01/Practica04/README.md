# Práctica 4. Identificación de candidatos a RPA

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Clasificar tareas según potencial de automatización, intervención humana y excepciones.
- Distinguir flujos de nube de RPA sobre interfaces.
- Contrastar criterios de clasificación con Copilot Chat.

## Duración aproximada:

- 15 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Insumo | [MatrizCandidatosRPA.xlsx](recursos/MatrizCandidatosRPA.xlsx) |
| Herramientas | Excel para la Web y Copilot Chat |
| Producto | `Matriz_RPA_TransferenciaInterna.xlsx` en Modulo-01 |

## Instrucciones

No todas las tareas de la mesa de operaciones deben convertirse en un flujo o en un robot. La matriz contiene actividades y condiciones de operación, no respuestas. Evaluarás dónde aporta valor automatizar y dónde es indispensable mantener intervención humana.

### Tarea 1. Interpretar la matriz (3 min)

**Paso 1.** Descargar, subir a OneDrive y abrir la matriz en Excel. Leer las diez actividades y sus contextos. En la columna C utilizar Alto, Medio o Bajo: alto si la tarea es repetitiva, digital y tiene reglas claras; medio si depende de acceso, calidad de datos o excepciones; bajo si predomina el juicio humano. El potencial no significa que ya exista acceso o permiso.

**Paso 2.** Distinguir RPA (interacción repetitiva con interfaz de una aplicación, especialmente heredada) de un flujo de nube (integración mediante eventos y conectores). No suponer que toda tarea repetitiva requiere robot.

### Tarea 2. Clasificar los candidatos (7 min)

**Paso 1.** Completar las columnas C:G de la hoja Evaluación para las diez actividades. Usar valores breves (una etiqueta y frases de pocas palabras), no párrafos; concentrar el razonamiento en las excepciones y la justificación. En cada fila aplicar estos criterios, basándote en el contexto de A:B:

| Columna | Decisión que debes tomar |
|---|---|
| C. Potencial | Alto, Medio o Bajo, según las reglas de la tarea anterior |
| D. Intervención humana | Ninguna en el caso normal, Solo ante excepción o Siempre; indicar qué intervención |
| E. Excepción o riesgo | Un dato, acceso, ambigüedad o condición concreta que impida automatizar sin revisión |
| F. Enfoque | Nube si existe integración autorizada; RPA si debe operarse una interfaz repetitiva sin integración; Mixto si combina automatización y control humano; Manual si no procede automatizar |
| G. Justificación | Una razón vinculada al contexto, no repetir simplemente el valor de C |

Ejemplo de otro proceso: para clasificar documentos por un campo fijo, una excepción podría ser un archivo ilegible; el enfoque depende de si existe un conector o solo una interfaz. Aplicar el mismo razonamiento a las filas del banco. Separar notificar una revisión de decidirla.

**Paso 2.** Elegir dos tareas prioritarias y una que deba permanecer humana. Comprobar en G que las elegidas tienen reglas claras y una forma de acceso autorizada, o dejar el enfoque condicionado a esa verificación. Identificar al menos una candidata a RPA de interfaz si la ausencia de integración se confirma; no dar por hecho que el sistema transaccional es accesible.

### Tarea 3. Contrastar y priorizar (5 min)

**Paso 1.** Copiar las columnas A:G de tres filas (una candidata a nube, otra con acceso por confirmar y otra con intervención humana) y enviarlas a Copilot Chat:

```text
Revisa estas tres clasificaciones de tareas. Evalúa repetitividad, estabilidad de reglas, acceso a los datos, intervención humana y excepciones. Distingue integración de nube de RPA sobre interfaces. Señala una clasificación discutible y explica por qué. No inventes permisos ni accesos.
```

**Paso 2.** Contrastar la respuesta con el contexto de las filas; corregir una clasificación si está justificado o anotar la razón de conservarla. Seleccionar como primera automatización de nube la evaluación/notificación de una solicitud ya prevalidada (siempre que la matriz justifique el alcance). Guardar. Verificar que las diez filas tienen C:G diligenciadas y que ninguna tarea con excepción de juicio humano quedó marcada como ejecución totalmente automática sin justificarlo.

### Resultado esperado

Matriz diligenciada con justificación y excepciones para diez actividades, una clasificación contrastada con IA y candidatos de nube y RPA diferenciados.

**Continuidad:** La primera automatización de nube trabajará una decisión de la política de transferencias, sin consultar sistemas bancarios reales.

**Documentación de apoyo:** [Flujos de nube](https://learn.microsoft.com/es-es/power-automate/overview-cloud) y [flujos de escritorio](https://learn.microsoft.com/es-es/power-automate/desktop-flows/introduction).

[Volver al índice general](../../README.md)
