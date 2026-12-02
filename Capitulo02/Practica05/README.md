# Práctica 5. Recorrido por el portal y las plantillas

## Objetivo de la práctica:

Al finalizar la práctica, serás capaz de:
- Explorar portal, plantillas y diseñador.
- Identificar disparadores, acciones, controles y conexiones.
- Relacionar componentes del diseñador con el diagrama de P2.

## Duración aproximada:

- 20 minutos.

## Tabla de ayuda:

| Elemento | Valor / uso |
|---|---|
| Preparación común | [Setup Guide](../../SETUP_GUIDE.md) |
| Herramienta | [Power Automate](https://make.powerautomate.com/) |
| Entrada | Diagrama de P2 |
| Entorno | El asignado en la Setup Guide |

## Instrucciones

El diagrama de P2 tiene un inicio, actividades, decisiones y salidas. En Power Automate esos elementos se traducen en disparadores, acciones, controles y resultados. Reconocerás la interfaz antes de construir el primer flujo.

### Tarea 1. Explorar el portal (5 min)

**Paso 1.** Abrir Power Automate y seleccionar el entorno autorizado. Localizar **Inicio**, **Crear**, **Mis flujos**, **Plantillas** (si se muestra) y **Conexiones** en el menú; usar **Más** para opciones no visibles.

**Paso 2.** Abrir Mis flujos y distinguir flujos automatizados, instantáneos y programados. Verificar que las conexiones previstas estén disponibles.

### Tarea 2. Examinar una plantilla (5 min)

**Paso 1.** Buscar en Plantillas `email notification`, `approval` o `correo`. Si no aparece en el menú, usar Más o la sección de plantillas de Crear. Abrir una plantilla que utilice Outlook o Approvals y revisar el título y los conectores; elegir una que muestre un evento y una acción. Si la interfaz exige Continuar para ver el diseño, seleccionar únicamente conexiones propias ya verificadas y abrir el diseñador sin activar ni ejecutar el flujo. Si el catálogo está bloqueado por la organización, consultar el [recorrido oficial de plantillas](https://learn.microsoft.com/en-us/power-automate/get-started-logic-template) y reconocer sus componentes; dejar explícito que la exploración del catálogo queda pendiente. No dar por ejecutada una actividad que el entorno impide.

**Paso 2.** Identificar el nombre real del disparador y de una acción en la plantilla abierta. Señalar qué dato recibe la acción del evento y qué salida produce. Explicar qué parte del proceso de transferencias se podría representar con esos dos componentes. No asumir que una plantilla es el flujo final del curso.

### Tarea 3. Reconocer el diseñador (7 min)

**Paso 1.** Ir a **Crear > Flujo de nube instantáneo**, elegir **Desencadenar un flujo manualmente / Manually trigger a flow**, nombrar `PA05_Exploracion` y abrir el diseñador.

**Paso 2.** Usar el signo + para localizar **Operación de datos > Redactar (Compose)** y **Control > Condición (Condition)**. Agregar ambos con datos simples de orientación. Escribir `SOL-1001` en Compose. En Condition, seleccionar Salidas/Outputs de Compose mediante contenido dinámico en el campo izquierdo, operador es igual a, y `SOL-1001` en el derecho. Identificar qué dato circula entre las acciones y en qué rama se continuaría; no se trata de aprobar una transferencia. Expandir las ramas Sí/No y localizar el selector de contenido dinámico y Expresión. No es necesario ejecutar ni enviar mensajes.

**Paso 3.** Abrir el menú de una acción y localizar Renombrar, Configuración y Eliminar. Localizar Guardar, Probar y el comprobador de flujo.

### Tarea 4. Relacionar los elementos (3 min)

**Paso 1.** Abrir el diagrama de P2 y localizar en paralelo los componentes del diseñador. Aplicar la correspondencia a tu propio diagrama, no solo memorizar nombres:

| Elemento del diagrama | Qué localizar en el diseñador |
|---|---|
| Inicio y dato recibido | Disparador manual y sus entradas |
| Operación de preparación | Compose y el valor que recibe |
| Decisión por umbral | Condition, operandos y operador |
| Dos rutas | Ramas Sí/No, dónde irían los avisos de P6 |

Señalar en cada herramienta el elemento concreto y explicar qué información pasa del disparador a Compose y de Compose a Condition. Comprobar que no confundiste una acción con un disparador o un control.

**Paso 2.** Salir sin guardar el borrador o, si se guardó, desactivar y eliminar `PA05_Exploracion`. Si la plantilla de la Tarea 2 creó una copia, desactivar y eliminar únicamente esa copia propia. No modificar otro flujo.

### Resultado esperado

Reconocimiento del portal, una plantilla y el diseñador real, identificando visualmente el disparador, Compose, Condition y ramas en relación con el diagrama anterior.

**Continuidad:** En P6 crearás el primer flujo funcional con entradas y notificaciones reales.

[Volver al índice general](../../README.md)
