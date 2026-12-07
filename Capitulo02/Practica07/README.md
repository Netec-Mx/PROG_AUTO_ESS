# Práctica 7. Construir y revisar un flujo con apoyo de IA

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Redactar un prompt contextualizado para mejorar un flujo con IA.
- Evaluar las propuestas, corregir errores y aplicar una mejora.
- Probar el comportamiento y documentar lo aprendido.

## Duración aproximada:

- 30 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Consulta técnica | [Referencia de expresiones y diseñador](../../REFERENCIA_TECNICA.md) |
| Flujo de partida | `PA06_ClasificarSolicitud` (P6) |
| IA | Copilot en Power Automate si está disponible; Microsoft 365 Copilot Chat o asistente autorizado como alternativa |
| Producto | Flujo mejorado y nota breve `RevisionIA_PA06.docx` en Modulo-02 |

## Instrucciones

El flujo PA06 resuelve la decisión básica, pero admite un importe cero o negativo y presenta el nombre del solicitante exactamente como fue digitado. Revisarás ese defecto con IA y aplicarás una mejora que pueda ejecutarse con las mismas acciones estándar.

### Tarea 1. Establecer la línea base (5 min)

**Paso 1.** Abrir PA06 en Mis flujos y revisar disparador, Compose y Condition. Identificar qué pasaría si se introduce `0`: el flujo original no valida el dominio de importes.

**Paso 2.** Definir la mejora: rechazar importes no positivos antes de la clasificación y quitar espacios innecesarios del nombre que aparece en el resumen.

### Tarea 2. Redactar y revisar la propuesta de IA (7 min)

**Paso 1.** Redactar un prompt con el nombre del flujo, entradas, reglas, acciones actuales, conectores estándar y tres casos de aceptación. Construir tu propio prompt completando este esquema con la configuración observada en PA06, las dos mejoras y los datos de prueba. No enviar los campos entre corchetes sin completar:

```text
Contexto: [qué hace mi flujo y qué acciones contiene].
Problema observado: [qué sucede con un importe no positivo y un nombre con espacios].
Reglas que deben conservarse: [umbral y rutas de negocio].
Cambio solicitado: [qué validar y qué normalizar, en qué momento].
Restricciones: solo acciones integradas y conectores estándar.
Entrega: propuesta de cambios mínimos con ubicación, expresiones y pruebas para 850, 0 y 1200. No cambies el umbral ni agregues conectores Premium.
```

**Paso 2.** Enviar el prompt a Copilot del diseñador si está habilitado o a Copilot Chat. Comparar sus sugerencias con el flujo real y la política. Descartar acciones inexistentes o cambios de umbral; si una expresión no es válida, consultar la referencia de funciones.

### Tarea 3. Implementar y corregir (12 min)

**Paso 1.** Editar PA06. En `Resumen_solicitud`, conservar las etiquetas y los tokens de Solicitud e Importe. Sustituir únicamente el token Solicitante por una expresión `trim()` que reciba ese valor dinámico: seleccionar fx, escribir `trim(`, insertar el token Solicitante desde el selector y cerrar `)`. Si el editor no permite mezclar fx y texto directamente, agregar un Compose anterior `Solicitante_normalizado` con la expresión y usar su salida en el resumen. Comprobar que no se borraron los otros datos.

**Paso 2.** Agregar una Condition `Importe_invalido` **antes** de `Requiere_revision` (entre Compose y la condición existente). Comparar el token Importe con el operador **menor o igual que** y el número `0`. En Sí agregar Compose `Dato_invalido` con un mensaje de rechazo y, a continuación, **Control > Finalizar (Terminate)** con estado Correcto/Succeeded. En No no agregar acciones. Mantener la condición `Requiere_revision` después del bloque de validación. Así, cuando el importe no es positivo, Terminate finaliza la ejecución antes de las notificaciones, sin mover ni duplicar las acciones de P6.

**Paso 3.** Guardar y corregir cualquier referencia o error del comprobador. Verificar que el umbral se mantiene.

### Tarea 4. Probar y documentar (6 min)

**Paso 1.** Ejecutar con `SOL-IA01`, nombre `  Operaciones  ` e importe 850; abrir Compose y comprobar que los espacios de los extremos desaparecieron y que el aviso contiene el nombre limpio. Ejecutar `SOL-IA02`, importe 0; comprobar que `Importe_invalido` es verdadero, se ejecuta Terminate y `Requiere_revision` y los dos avisos quedan omitidos. Ejecutar `SOL-IA03`, importe 1200 para comprobar que la ruta de revisión se conserva. Si un resultado difiere, corregir la configuración y repetir con otro código.

**Paso 2.** Crear una nota Word breve con el prompt que realmente redactaste, una sugerencia concreta de IA, el motivo de aceptarla o rechazarla (regla o referencia técnica), el cambio aplicado y los resultados observados. Distinguir lo que sugirió la IA de lo que implementaste y comprobaste. Guardarla sin elaborar una bitácora extensa.

### Resultado esperado

PA06 conserva las rutas originales y bloquea importes inválidos antes de notificar; la salida normalizada y la nota documentan la revisión con IA.

**Continuidad:** Conservar PA06 y su historial para P8.

**Documentación de apoyo:** [Funciones de expresiones](https://learn.microsoft.com/en-us/azure/logic-apps/workflow-definition-language-functions-reference).

[Volver al índice general](../../README.md)
