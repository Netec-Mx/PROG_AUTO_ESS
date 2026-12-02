# Área de operaciones bancarias | Política de evaluación de transferencias internas

**Solicitud de mejora.** La mesa de operaciones recibe solicitudes de transferencias entre cuentas operativas. Antes de derivarlas al sistema transaccional debe determinar si la solicitud puede continuar, requiere un analista o se rechaza. La actividad de capacitación termina en la evaluación y no efectúa movimientos de dinero. Los límites son unidades monetarias de trabajo, no normativa bancaria.

## Condiciones de operación

- Cada solicitud incluye código, cuenta de origen, estado de esa cuenta, importe, saldo disponible, total ya autorizado durante el día y estado del destinatario. Los campos requeridos no pueden estar vacíos; los valores monetarios deben ser numéricos, el importe positivo y el saldo y total previo no negativos.
- La cuenta de origen debe estar Activa y el destinatario Habilitado. El saldo debe cubrir el importe. El máximo diario autorizado es 5000; se compara la suma del total anterior y el importe solicitado. Un total previo superior a 5000 impide continuar.
- Después de comprobar todas las restricciones, las solicitudes de más de 1000 deben remitirse al analista; las de hasta 1000 pueden aprobarse automáticamente. Las solicitudes que incumplen una restricción se rechazan. Las tres salidas son **Aprobada automáticamente**, **En revisión manual** y **Rechazada**; todas incluyen una razón.
- En la prueba por lote se parte de total diario, contador y acumulador iguales a cero. Solo una aprobación automática aumenta los tres; una revisión manual todavía no ha autorizado fondos. El saldo disponible se suministra para cada solicitud y no se modifica en el ejercicio.

## Solicitud recibida (ejemplo para analizar)

| Campo | Valor |
|---|---|
| Identificador | SOL-1001 |
| Cuenta de origen | CTA-ORIG-01 |
| Estado de cuenta | Activa |
| Importe | 850 |
| Saldo disponible | 2500 |
| Total diario previo | 3200 |
| Estado de destinatario | Habilitado |

**Trabajo del analista:** decidir la secuencia de validación, identificar excepciones, predecir el resultado y explicar por qué. La política no prescribe un algoritmo ni el orden de sus instrucciones.
