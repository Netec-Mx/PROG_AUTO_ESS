# Práctica 17. Diseño del caso integrador

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Definir entradas, salidas, reglas y excepciones del proceso integrador.
- Representar el proceso con algoritmo y diagrama de flujo.
- Contrastar el diseño con Copilot Chat y establecer pruebas de aceptación.

## Duración aproximada:

- 20 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Política | [PoliticaAbastecimiento.md](recursos/PoliticaAbastecimiento.md) |
| Hoja de trabajo | [HojaDisenoIntegrador.docx](recursos/HojaDisenoIntegrador.docx) |
| Recursos previos | Formulario/lista P14, PA16, técnica de diagrama P2 |
| Producto | `Diseno_Abastecimiento.docx` en Modulo-05 |

## Instrucciones

El responsable de abastecimiento quiere que las solicitudes de menor importe se atiendan sin espera, mientras las de mayor importe requieren una decisión humana. Para el caso integrador utilizarás Forms, SharePoint, el flujo robusto de P16 y la política de abastecimiento. El diseño debe guiar la implementación de P18, no convertirse en un documento extenso.

### Tarea 1. Delimitar la solución (3 min)

**Paso 1.** Leer la política de abastecimiento. Descargar la hoja de diseño, subirla a OneDrive/Modulo-05, abrirla y renombrarla. Completar Entradas y salidas de la hoja: identificar qué pregunta de Forms alimenta cada columna de P14, qué dato se toma del respondedor autenticado, qué ID identifica el registro y qué campos de decisión se añadieron en P15. Definir las salidas del caso: registro actualizado, aviso(s) y alerta técnica cuando corresponda. No volver a crear el formulario ni la lista.

**Paso 2.** Distinguir el correo de registro PA14 del aviso de decisión, y la decisión humana de la aprobación automática.

### Tarea 2. Diseñar algoritmo y diagrama (10 min)

**Paso 1.** En Reglas y excepciones delimitar el tipo Abastecimiento; transformar cada requisito de la política en una pregunta y su ruta: datos incompletos, límite superior, umbral de intervención humana, resultado de Approvals, contacto permitido, duplicado y fallo técnico. Redactar en Algoritmo una secuencia corta que utilice esas decisiones y especifique cuándo actualizar el mismo elemento y cuándo recorrer interesados. Definir el estado de decisión, comentario y aprobador; el contador de avisos y el conjunto de avisados empiezan vacíos o en cero. Indicar qué dato cambia al decidir y al enviar cada aviso. No entregar a la IA la tarea de crear el algoritmo desde cero.

**Paso 2.** Abrir [el lienzo editable de P2](../../Capitulo01/Practica02/recursos/LienzoPseudocodigoDiagrama.pptx), subir una copia a Modulo-05 y reutilizar únicamente sus figuras; también se puede duplicar la diapositiva de figuras de tu propio archivo de P2. Nombrar el archivo `Diagrama_Abastecimiento.pptx`. Representar inicio, validación, bifurcaciones por monto, decisión humana, actualización y notificación, bucle de interesados y ruta de error. Conectar las figuras y rotular Sí/No. Para ahorrar tiempo, usar un solo bloque de actualización y un bloque de iteración, sin dibujar cada acción del conector; marcar la ruta técnica separada. Conservar el archivo del diagrama junto al Word y escribir su nombre en la sección Diagrama. No dibujar de nuevo el diagrama de transferencia.

### Tarea 3. Revisar con Copilot Chat (4 min)

**Paso 1.** Enviar tu algoritmo y una descripción del diagrama junto a la política:

```text
Revisa mi diseño de solicitudes de abastecimiento. Contrasta cada ruta con los límites 1000 y 5000, la aprobación humana, la iteración de interesados y el manejo de errores. Identifica una omisión y una prueba para detectarla, sin introducir reglas ni conectores adicionales.
```

**Paso 2.** Comparar la propuesta con el diseño y la política. Registrar una observación y la razón de aceptarla o descartarla; ajustar algoritmo y diagrama si procede.

### Tarea 4. Plantear pruebas (3 min)

**Paso 1.** Completar la tabla de la hoja con resultados previstos para monto 850, las dos decisiones humanas de 2500 (anotarlas por separado en esa fila), 5001 y falla técnica. Para cada caso INT-01 a INT-05 de la política indicar estado final, si se crea aprobación, si se actualiza el registro y si se envía aviso o alerta. En INT-01 prever cuántos contactos únicos autorizados se notifican; en INT-05 explicar por qué un fallo no debe marcarse como rechazo. Guardar el Word y el diagrama. P18 deberá contrastar la implementación con estas predicciones.

### Resultado esperado

Diseño breve de un proceso integrado con entradas, salidas, reglas y excepciones; algoritmo y diagrama propios, revisión crítica de Copilot Chat y criterios de aceptación. El diseño distingue las cinco rutas de estado y el tratamiento técnico.

**Continuidad:** P18 implementa exactamente este diseño en una nueva versión de PA16; conservar la política y el documento.

[Volver al índice general](../../README.md)
