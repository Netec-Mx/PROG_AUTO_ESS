# Práctica 2. Pseudocódigo y diagrama de flujo con apoyo de Copilot Chat

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Transformar el algoritmo propio en pseudocódigo estructurado.
- Representar decisiones y rutas alternativas en un diagrama de flujo.
- Contrastar ambas representaciones con Copilot Chat y corregir diferencias.

## Duración aproximada:

- 35 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Entrada | `Algoritmo_TransferenciaInterna.docx` de P1 y [política](../../Capitulo01/Practica01/recursos/PoliticaTransferencias.md) |
| Lienzo editable | [LienzoPseudocodigoDiagrama.pptx](recursos/LienzoPseudocodigoDiagrama.pptx) |
| Producto | `Pseudocodigo_y_Flujo_TransferenciaInterna.pptx` en Modulo-01 |

## Instrucciones

El documento de la práctica anterior contiene instrucciones en lenguaje natural. Ahora vas a representar esas instrucciones de dos maneras equivalentes: pseudocódigo y diagrama de flujo. El diagrama será la referencia que utilizarás en el diseñador de Power Automate.

### Tarea 1. Preparar la representación (4 min)

**Paso 1.** Abrir el Word de P1. Descargar el lienzo, subirlo a OneDrive/Modulo-01 y abrirlo en PowerPoint para la Web. Renombrar el archivo según la tabla de ayuda.

**Paso 2.** Identificar las entradas, salidas y variables de control que deben mantenerse con el mismo significado en ambas representaciones.

### Tarea 2. Redactar pseudocódigo (10 min)

**Paso 1.** En la primera diapositiva escribir el pseudocódigo con `INICIO`, `LEER`, `SI`, `ENTONCES`, `SINO`, `FIN SI`, `MOSTRAR` y `FIN`. Usar las instrucciones y condiciones de tu algoritmo, no pedir a Copilot que las resuelva primero.

**Paso 2.** Expresar con comparaciones las reglas de monto, saldo, total diario y umbral. Utilizar nombres consistentes y sangría para distinguir ramas. Para cada condición, escribir la comparación que produce verdadero/falso, no una frase ambigua como «validar datos». Aplicar el patrón `SI <condición> ENTONCES ... SINO ... FIN SI`; cuando una restricción falla, asignar estado/razón y terminar ese recorrido. Representar las asignaciones con `variable ← valor`; decidir cuáles se realizan solo al aprobar. Usar el algoritmo de P1 como origen de la lógica, no el resultado que genere la IA.

**Paso 3.** Comprobar que la revisión y los rechazos no cambien contador ni acumulador; asegurar que la salida contiene una razón.

### Tarea 3. Dibujar las rutas (11 min)

**Paso 1.** En la segunda diapositiva utilizar las figuras editables del lienzo (no están conectadas). Mover, duplicar o eliminar los rombos y rectángulos según tu diseño; rotular cada uno con una decisión o una acción. Utilizar **Insertar > Formas > Líneas > Conector** para unirlos. Escribir Sí y No junto a cada bifurcación. Usar una figura de inicio/fin para los extremos, rectángulos para operaciones, rombos para decisiones y flechas para el orden. Cada rombo debe contener la misma pregunta que su comparación en el pseudocódigo. Si faltan figuras, duplicar una del mismo tipo y cambiar únicamente el texto.

**Paso 2.** Organizar las rutas de rechazo sin líneas cruzadas: pueden converger en una salida común con la razón asignada. Dibujar la ruta de revisión y la de aprobación con sus cambios de variables. Cerrar todas las rutas en un fin.

**Paso 3.** Recorrer con el dedo las flechas desde la entrada hasta cada posible salida y contrastarlas con el pseudocódigo.

### Tarea 4. Contrastar con Copilot Chat (6 min)

**Paso 1.** Pegar la política y el pseudocódigo en Copilot Chat y describir las rutas dibujadas. Enviar:

```text
A partir de este algoritmo y pseudocódigo, propone una representación de flujo en texto con cada decisión y sus ramas. Compárala con las rutas que describo, sin modificar la política. Identifica una omisión o diferencia y una prueba para comprobarla.
```

**Paso 2.** Comparar decisión por decisión: identificar si cada comparación, rama Sí/No, razón de salida y actualización de variables de la propuesta coincide con tu diagrama. En la primera diapositiva, anotar una diferencia concreta (o una coincidencia que comprobaste), la regla de la política que la sustenta y tu decisión. Si detectas una omisión, corregir ambas representaciones, no solo el dibujo.

### Tarea 5. Verificar los límites (4 min)

**Paso 1.** Recorrer con ambas representaciones tres casos independientes: importes 1000 y 1001, saldo 2500, cuenta Activa, destinatario Habilitado, total previo 3000; repetir el caso de 1000 con destinatario Bloqueado. Contador y acumulador empiezan en cero en cada prueba. En cada ruta señalar el rombo decisivo, la salida y si las tres variables se actualizan o conservan. Comprobar que el pseudocódigo y las flechas llevan a la misma decisión; ajustar si difieren.

**Paso 2.** Guardar el archivo y comprobar que los textos, decisiones y flechas sean legibles.

### Resultado esperado

Una presentación editable con pseudocódigo propio y diagrama que conserva la lógica de P1, distingue al menos las tres salidas y sus cambios de estado, y recoge una revisión crítica de Copilot Chat.

**Continuidad:** El pseudocódigo y diagrama se usarán para la prueba de escritorio (P3) y el recorrido por el portal (P5).

[Volver al índice general](../../README.md)
