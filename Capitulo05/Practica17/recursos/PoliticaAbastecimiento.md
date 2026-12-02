# Mesa de operaciones | Solicitud de abastecimiento

La mesa ya dispone de un formulario que registra solicitudes (P14) y de una aprobación con alerta técnica (P15–16). El responsable desea reducir el tiempo de atención de pedidos de bajo monto sin perder trazabilidad. El caso final reutiliza esos recursos y se limita a solicitudes de tipo Abastecimiento; las demás solicitudes quedan registradas por PA14 y no se someten a estas reglas de monto.

## Reglas de negocio

- El formulario captura tipo, área, prioridad, monto, justificación e interesados. La identidad de contacto proviene del respondedor autenticado. El registro se crea únicamente para datos válidos (P14). El flujo decisorio vuelve a verificar los datos indispensables; si faltan, registra `Datos incompletos` sin aprobación. No efectúa compras ni transacciones financieras.
- Para solicitudes válidas: monto de hasta 1000 inclusive se aprueba automáticamente; monto superior a 1000 y hasta 5000 inclusive necesita una aprobación humana; monto superior a 5000 se rechaza por límite. La aprobación humana puede terminar en `Aprobada` o `Rechazada`.
- Las salidas son `Aprobada automáticamente`, `Aprobada`, `Rechazada`, `Rechazada por límite` o `Datos incompletos`. El registro mantiene sus datos de origen. Cuando existe decisión humana, se registra aprobador y comentario; en otras rutas ambos quedan vacíos. FechaDecision identifica el cierre.
- Enviar aviso final al solicitante y a cada interesado interno autorizado. Separar direcciones con `;`, normalizar espacios y mayúsculas/minúsculas, omitir vacíos, destinatarios no autorizados y duplicados. Contar los avisos enviados correctamente en esa ejecución, no en todo el día. No reenviar el correo de registro.
- Ante un fallo técnico, TRY/CATCH alerta al responsable con el identificador del elemento y de ejecución. No equivale a rechazo; conservar decisiones existentes y no repetir aprobaciones automáticamente. Solo PA18 será la versión decisoria activa durante el caso final.

## Casos de aceptación

| Código | Monto | Datos | Acción humana a realizar en la prueba |
|---|---:|---|---|
| INT-01 | 850 | Completos, interesados autorizados | Ninguna |
| INT-02 | 2500 | Completos | Aprobar |
| INT-03 | 2500 | Completos | Rechazar |
| INT-04 | 5001 | Completos | Ninguna |
| INT-05 | 850 | Completos; introducir falla controlada antes de decidir | Ninguna |

Los casos definen entradas y decisiones humanas de prueba; el participante predice y verifica estados, avisos y registro final.
