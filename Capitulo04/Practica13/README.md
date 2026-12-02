# Práctica 13. Procesamiento de correos y archivos adjuntos

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Automatizar recepción de correos y guardado de adjuntos.
- Estandarizar nombres, notificar el resultado y comprobar el procesamiento.
- Comprobar una falla controlada del archivado sin reenviar el mensaje automáticamente.

## Duración aproximada:

- 55 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo | `PA13_ArchivarAdjuntos` |
| Entrada | [OrdenesRecepcion.xlsx](recursos/OrdenesRecepcion.xlsx) y [NotaRecepcion.txt](recursos/NotaRecepcion.txt) |
| Carpeta destino | OneDrive empresarial: `/Laboratorio-FPA-PA/Modulo-04/Adjuntos` |
| Filtro de entrada | `[P13-ENTRADA]` en asunto; avisos de salida usan `[P13-RESULTADO]` |

## Instrucciones

El área de abastecimiento recibe soportes de recepción por correo y necesita archivarlos con un nombre único para localizarlos después. Vas a enviar dos documentos desde tu buzón autorizado, automatizar su almacenamiento y confirmar el resultado. Esta actividad prepara el manejo de adjuntos y trazabilidad, sin procesar archivos financieros de clientes.

### Tarea 1. Preparar los archivos y el buzón (7 min)

**Paso 1.** Descargar los dos archivos de entrada. Abrirlos para reconocer su contenido, sin modificar los nombres. Crear en OneDrive/Modulo-04 la subcarpeta `Adjuntos`; comprobar que puedes guardar archivos en ella.

**Paso 2.** En Outlook web confirmar que el buzón de conexión es tuyo y que puedes recibir los mensajes de prueba. No mover mensajes de producción ni utilizar una carpeta compartida sin autorización.

### Tarea 2. Configurar la recepción (10 min)

**Paso 1.** En Power Automate crear **Flujo de nube automatizado** `PA13_ArchivarAdjuntos`. Elegir Office 365 Outlook **Cuando llega un nuevo correo electrónico (V3) / When a new email arrives (V3)**.

**Paso 2.** Configurar Carpeta = Bandeja de entrada, Filtro de asunto = `[P13-ENTRADA]`, Solo con datos adjuntos = No, Incluir datos adjuntos = Sí. Utilizar archivos pequeños del laboratorio. En filtro De, utilizar el correo propio autorizado si está disponible.

**Paso 3.** Mantener abierto el diseñador y continuar con la construcción; guardar después de agregar las acciones. Los mensajes de resultado tendrán un prefijo diferente para impedir que el propio flujo vuelva a activarse.

### Tarea 3. Construir el archivado (18 min)

**Paso 1.** Agregar **Control > Ámbito (Scope)**, renombrar `Procesamiento_adjuntos`. Dentro agregar **Operaciones de datos > Filtrar matriz (Filter array)**, renombrar `Adjuntos_archivables`. En From usar fx `coalesce(triggerBody()?['attachments'],json('[]'))`, que devuelve el arreglo de adjuntos del correo V3 o un arreglo vacío. En la condición del filtro usar fx `item()?['isInline']` igual a `false` booleano; así se excluyen imágenes en línea como firmas. Usar las propiedades del esquema V3 documentadas al final de la guía.

**Paso 2.** Después del filtro, dentro de Scope, agregar Condition que compare fx `length(body('Adjuntos_archivables'))` con el número 0, operador mayor que. En Sí agregar **Apply to each** sobre Body de `Adjuntos_archivables`. Mantener las acciones de archivado dentro del ciclo, no fuera. En No no crear archivos. Esta comprobación evita anunciar un archivado exitoso si el correo solo incluye imágenes en línea.

**Paso 3.** Dentro de Apply to each agregar **OneDrive para la Empresa > Crear archivo (Create file)**. Seleccionar la carpeta Adjuntos con el selector. En Nombre, construir una expresión que combine fecha/hora, un identificador único y el nombre original (incluida la extensión). Usar `concat()`, `formatDateTime(utcNow(),'yyyyMMdd-HHmmss')`, `guid()` e `item()?['name']`, separados por guiones. Como patrón, `concat('prefijo','-', 'documento.txt')` une tres textos; adaptar sus argumentos a la fecha, identificador y nombre del adjunto actual. En Contenido del archivo utilizar fx `base64ToBinary(item()?['contentBytes'])`, ya que el esquema de adjuntos de V3 devuelve los bytes codificados en base64. No usar el cuerpo del mensaje ni el texto del nombre como contenido. Si se utiliza un token de contenido binario que proporciona el diseñador para el elemento filtrado, no aplicar una segunda conversión. Comprobar después que ambos archivos se abren.

**Paso 4.** Después del ciclo, aún dentro de la rama Sí, enviar un correo (V2) al buzón propio con asunto `[P13-RESULTADO] Archivado completado`, cuerpo con asunto original, ruta destino y cantidad de adjuntos archivables mediante fx `length(body('Adjuntos_archivables'))`. En la rama No usar Compose `Sin_adjuntos` con un mensaje informativo; no crear archivos ni enviar una confirmación de archivado exitoso. Guardar.

### Tarea 4. Configurar y probar la captura de errores (10 min)

**Paso 1.** Al nivel principal, después de `Procesamiento_adjuntos`, agregar Scope `CATCH_Adjuntos`. En su Configuración / Ejecutar después seleccionar únicamente **ha producido un error** y **ha agotado el tiempo** para el ámbito anterior. Dentro, enviar correo al responsable técnico autorizado con asunto `[P13-RESULTADO] Error de archivado`, asunto original e identificador de ejecución (`workflow()?['run']?['name']`).

**Paso 2.** Guardar y comprobar que PA13 esté activo; en Outlook redactar un correo dirigido a tu propio buzón, asunto `[P13-ENTRADA] Recepcion OC-4103`, adjuntar ambos archivos y enviarlo. Revisar historial: disparador con el asunto y adjuntos reales, Filter array con dos archivos no inline, dos iteraciones Create file, salida de cada acción con nombre e identificador y un aviso de resultado con cantidad 2. Abrir la carpeta de OneDrive, comprobar la extensión y contenido de ambos archivos comparándolos con los originales; que la ejecución sea Correcta no demuestra por sí solo que los archivos sean utilizables. Enviar otro mensaje con asunto `[P13-ENTRADA] Sin archivo` sin adjuntos; comprobar filtro vacío, rama No y cero archivos nuevos.

### Tarea 5. Provocar un fallo y restaurar (10 min)

**Paso 1.** Cuando terminen las ejecuciones, agregar temporalmente dentro de `Procesamiento_adjuntos`, antes de `Adjuntos_archivables`, **OneDrive para la Empresa > Obtener metadatos de archivo mediante ruta** apuntando a un archivo inexistente en Adjuntos (`NoExiste_P13.txt`); confirmar primero que no existe. Configurar política de reintento Ninguno para esa acción si está disponible. Guardar.

**Paso 2.** Enviar un nuevo correo con `[P13-ENTRADA] Prueba error` y un adjunto. Verificar en historial fallo de Get metadata, acciones de archivado omitidas, fallo del ámbito y ejecución de CATCH; comprobar alerta con identificador de ejecución, sin archivos nuevos ni aviso de éxito. No confundir una ruta sin adjuntos (correcta) con un fallo técnico. Eliminar la acción temporal, guardar y enviar una nueva prueba corta para comprobar recuperación si el tiempo lo permite.

**Paso 3.** Desactivar PA13 al finalizar para no procesar otros mensajes. No usar Reenviar ejecución de correos que ya generaron archivos.

### Resultado esperado

El flujo guarda los dos adjuntos con nombres estandarizados y diferentes, notifica el resultado y no se activa por sus propios avisos. El historial muestra el recorrido sin adjuntos y el fallo controlado con alerta cuando el entorno permite completar las pruebas.

**Continuidad:** Los soportes de recepción y su proceso contextualizan las solicitudes de abastecimiento de P14–18.

**Documentación de apoyo:** [Outlook](https://learn.microsoft.com/en-us/connectors/office365/) y [OneDrive para la Empresa](https://learn.microsoft.com/en-us/connectors/onedriveforbusiness/).

[Volver al índice general](../../README.md)
