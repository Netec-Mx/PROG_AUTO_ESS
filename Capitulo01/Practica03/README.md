# Práctica 3. Prueba de escritorio en Excel: variables, decisiones, contador y acumulador

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Recorrer casos de prueba del algoritmo de transferencias en Excel Online, registrando el estado anterior y posterior de las variables.
- Evaluar las condiciones de negocio y construir una decisión con la función SI.
- Actualizar un contador y un acumulador únicamente en la ruta de aprobación automática; contrastar los resultados previstos y obtenidos.

## Duración aproximada:

- 20 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Insumo | [SolicitudesTransferencia.xlsx](recursos/SolicitudesTransferencia.xlsx) |
| Referencia | Pseudocódigo y diagrama de P2 y [política de transferencias](../../Capitulo01/Practica01/recursos/PoliticaTransferencias.md) |
| Herramienta | Excel para la Web |
| Constantes | Hoja `Control`: B4 = límite diario (5000); B5 = umbral de revisión (1000) |
| Producto | `Prueba_Escritorio_TransferenciaInterna.xlsx` en Modulo-01 |

## Instrucciones

La mesa de operaciones necesita comprobar el algoritmo de evaluación antes de automatizarlo. Una **prueba de escritorio** simula su ejecución con entradas concretas, registra las decisiones y muestra cómo cambian las variables. Trabajarás con siete solicitudes del mismo lote diario y conservarás los datos de entrada. No se realizan transferencias.

El libro incluye una tabla estructurada, los datos de entrada, enlaces entre el estado de una fila y el de la siguiente, y una comprobación final. Las decisiones y las actualizaciones de las variables no están resueltas: las construirás en Excel.

### Tarea 1. Preparar el libro y anticipar las decisiones (3 min)

**Paso 1.** Descargar el libro, subirlo a OneDrive/Modulo-01 y abrirlo en Excel para la Web. Renombrarlo `Prueba_Escritorio_TransferenciaInterna.xlsx`. Mantener el pseudocódigo de P2 abierto.

**Paso 2.** Identificar los campos de la hoja **Prueba de escritorio**. Utilizar la barra horizontal para avanzar entre bloques; la primera columna permanece fija.

| Columnas | Qué contienen |
|---|---|
| A:F | Identificador y datos de entrada de cada solicitud. |
| G | Predicción del estado según el pseudocódigo. |
| H:J | Estado anterior: total diario, contador y acumulador. La primera fila inicia en 0; las siguientes recuperan los valores posteriores de la fila anterior. |
| K:P | Resultado booleano (VERDADERO/FALSO) de cada comprobación. K contiene la validación básica de datos; las otras condiciones se construirán. |
| Q:R | Estado obtenido por la fórmula y razón de la decisión. |
| S:U | Estado posterior de las tres variables. |
| V | Comparación automática entre estado previsto y obtenido. |

Las celdas azules son de trabajo; las grises son entradas y las violetas contienen datos iniciales o fórmulas auxiliares.

**Paso 3.** Recorrer mentalmente las siete filas, en orden, usando tu pseudocódigo y la política. Registrar en G2:G8 la salida prevista mediante la lista desplegable. Tener en cuenta el total ya autorizado al evaluar la siguiente solicitud; no consultar todavía la comprobación final.

### Tarea 2. Evaluar explícitamente las condiciones (5 min)

**Paso 1.** Observar la celda K2 (**Datos válidos**). Su fórmula comprueba que estén presentes las entradas, que los importes sean números, que el importe sea positivo y que saldo y total previo no sean negativos. Al seleccionar la celda, se puede revisar la fórmula en la barra de fórmulas.

**Paso 2.** Construir las comparaciones de la primera solicitud en las celdas L2:P2, utilizando las referencias siguientes. Una comparación iniciada con `=` devuelve un valor lógico. Por ejemplo, `=D2="Activa"` devuelve VERDADERO si la cuenta cumple esa condición; escribirla en L2 y comprobar su resultado.

| Celda | Condición que debes construir | Datos que intervienen |
|---|---|---|
| L2 | Cuenta activa | D2 = texto `Activa` |
| M2 | Destinatario habilitado | E2 = texto `Habilitado` |
| N2 | Saldo suficiente | F2 debe ser mayor o igual a C2 |
| O2 | Dentro del límite diario | H2 más C2 debe ser menor o igual a `Control!$B$4` |
| P2 | Requiere revisión manual | C2 debe ser mayor que `Control!$B$5` |

Para formar las comparaciones utilizar `=`, `>=`, `<=`, `>` y `+`. En N2, O2 y P2, comparar valores numéricos, no textos. En O2, el total potencial solo sirve para decidir; no es todavía un total autorizado.

**Paso 3.** Comprobar la primera solicitud. Interpretar el significado de cada VERDADERO/FALSO. Las columnas K:O muestran comprobaciones independientes; si alguna restricción falla, el algoritmo rechaza y no aplica la ruta de revisión, aunque P sea verdadero.

### Tarea 3. Construir la decisión y actualizar el estado (8 min)

**Paso 1.** En Q2 construir una fórmula `SI` que utilice el resultado de las condiciones anteriores. Si todas las comprobaciones K2:O2 son verdaderas, evaluar P2 para decidir entre revisión manual y aprobación automática; de lo contrario, devolver `Rechazada`. Utilizar exactamente las salidas de la política: `Aprobada automáticamente`, `En revisión manual` y `Rechazada`.

Apoyo de sintaxis (ejemplo de otro proceso): `=SI(Y(B2;C2);SI(D2;"Revisar";"Aceptar");"Rechazar")`. Adaptar las referencias y los textos al ejercicio. `Y` comprueba que todos sus argumentos sean verdaderos. En una interfaz en inglés, utilizar IF y AND; si Excel usa comas como separador de argumentos, sustituir los puntos y coma por comas.

**Paso 2.** Construir las tres fórmulas de actualización en S2:U2. Utilizar `SI` para elegir entre incrementar y conservar el valor anterior. La condición debe ser que Q2 sea igual a `Aprobada automáticamente`.

| Variable | Valor anterior | Si hay aprobación automática | Si hay rechazo o revisión |
|---|---|---|---|
| Total diario (S2) | H2 | Sumar C2 al total anterior | Conservar H2 |
| Contador (T2) | I2 | Incrementar en una unidad | Conservar I2 |
| Acumulador (U2) | J2 | Sumar C2 al acumulador anterior | Conservar J2 |

Ejemplo de patrón en otro proceso: `=SI(B2="Aceptada";C2+1;C2)`. Construir tus propias fórmulas utilizando las referencias de la tabla. No escribir un contador fijo ni sumar importes de solicitudes que aún no se han autorizado.

**Paso 3.** Comprobar que Q2 y S2:U2 tengan valores antes de continuar. Seleccionar L2:U8 y utilizar **Inicio > Rellenar > Hacia abajo** (o Ctrl+D) para extender las fórmulas de la primera fila al resto de las solicitudes. Si Excel ya las propagó como columnas calculadas de la tabla, verificar que existan en las siete filas. No ordenar el lote: H:J dependen de S:U de la fila anterior.

**Paso 4.** Recorrer las siete filas y escribir en R la razón de cada decisión: primera restricción que incumple la solicitud, motivo de revisión o cumplimiento de todas las reglas. Contrastar que las celdas H:J y S:U reflejen el estado anterior y posterior de cada ejecución. Si una fila muestra una discrepancia en V, revisar primero las condiciones y después la fórmula de decisión; corregir el algoritmo o la fórmula según la política, no los datos de entrada.

### Tarea 4. Verificar el resultado (4 min)

**Paso 1.** Revisar SOL-005: calcular mentalmente el total potencial con H y C y comparar con el límite diario. Si se supera el límite, las tres variables posteriores deben conservar su valor anterior. Revisar SOL-006 para comprobar que la revisión manual tampoco autoriza fondos. Revisar SOL-007 para comprobar el tratamiento del umbral exacto de 1000.

**Paso 2.** Abrir la hoja **Control**. Comparar las aprobaciones y la suma calculadas independientemente con el contador, el acumulador y el total diario de la última fila. La referencia del lote original es **2 aprobaciones automáticas y 1800 unidades monetarias aprobadas**; los siete estados deben coincidir con las previsiones verificadas. Localizar y corregir cualquier diferencia antes de guardar.

**Paso 3.** Guardar el libro. Si sobra tiempo, cambiar temporalmente el destinatario de SOL-007 a `Bloqueado` y comprobar que la decisión y las tres variables se recalculan. Restaurar `Habilitado` y verificar de nuevo el lote original.

### Resultado esperado

El Excel contiene siete casos recorridos, con predicciones, seis comprobaciones lógicas visibles, estados obtenidos, razones y valores anteriores y posteriores de total, contador y acumulador. El contador y el acumulador se actualizan mediante fórmulas condicionales en lugar de introducir valores resueltos. La hoja Control contrasta los resultados con un recuento y suma independientes.

**Continuidad:** Conservar el libro y el diagrama de P2. La traza muestra qué decisiones y operaciones repetitivas pueden analizarse como candidatas a automatización en P4 y qué variables habrá que implementar en Power Automate.

[Volver al índice general](../../README.md)
