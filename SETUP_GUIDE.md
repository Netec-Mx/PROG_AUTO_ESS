# Setup Guide — Fundamentos de programación, automatización y Power Automate

## Propósito

Dejar preparado el entorno para las 19 prácticas, sin construir por adelantado los flujos, el formulario ni la lista que son parte de las competencias. La ruta utiliza exclusivamente flujos de nube, acciones integradas y conectores estándar. No requiere Power Automate Desktop, AI Builder ni conectores Premium.

## 1. Requisitos

- Equipo con navegador compatible actualizado, conexión a Internet, acceso HTTPS y capacidad para descargar y abrir archivos Office. Se recomienda 8 GB de RAM y pantalla de al menos 1366 × 768.
- Cuenta organizacional de Microsoft 365 con acceso a Word, Excel y PowerPoint para la Web, OneDrive empresarial, SharePoint, Outlook con buzón Exchange Online y Microsoft Forms.
- Microsoft 365 Copilot Chat disponible o asistente de IA autorizado por la organización para prácticas 1, 2, 4, 7 y 17. La revisión manual no reemplaza la actividad de IA. No se requiere Microsoft 365 Copilot Premium ni Copilot integrado en el diseñador de Power Automate.
- Entorno autorizado de Power Platform con permisos para crear, editar, activar y ejecutar flujos propios, crear conexiones estándar y consultar el historial; rol Environment Maker o equivalente cuando proceda. Aprovisionar y comprobar Approvals antes del curso (Dataverse subyacente, no el conector Premium de Dataverse).
- Sitio SharePoint de capacitación donde el participante pueda crear una lista y columnas, leer y actualizar elementos. No es necesario ser administrador global.
- Permisos de creación de formularios y recepción de respuestas de usuarios de la organización con identidad registrada.

## 2. Preparación del participante (antes de la primera sesión)

1. Abrir [Microsoft 365](https://www.microsoft365.com/), [Power Automate](https://make.powerautomate.com/), [Forms](https://forms.office.com/) y [Copilot Chat](https://m365.cloud.microsoft/chat). Completar autenticación y MFA. Verificar que es posible crear archivos en Word, Excel, PowerPoint y OneDrive. Enviar un mensaje de prueba al propio buzón autorizado.
2. Crear en OneDrive una carpeta `Laboratorio-FPA-PA` y dentro las subcarpetas `Modulo-01`, `Modulo-02`, `Modulo-03`, `Modulo-04` y `Modulo-05`. Guardar allí los productos de cada capítulo, y descargar los insumos desde los enlaces de las prácticas cuando se indiquen. Abrirlos en las aplicaciones web a partir de OneDrive, no editar el recurso público original.
3. Seleccionar el entorno de laboratorio en Power Automate. Abrir **Conexiones** (puede encontrarse en Más) y crear/verificar conexiones con Office 365 Outlook, OneDrive para la Empresa, Microsoft Forms, SharePoint y Approvals. Si alguna no se encuentra, se podrá crear al agregar su acción; una política DLP que la bloquee debe ser resuelta por el administrador antes de iniciar el laboratorio que la necesita.
4. Confirmar el sitio SharePoint autorizado y un alias corto alfanumérico único por participante, por ejemplo `AB01`. En un entorno compartido, agregar ese sufijo a cada flujo, formulario y lista. En la guía se usan nombres base; por ejemplo `SolicitudesOperacion_AB01`. Elegir siempre los recursos propios, nunca los de otra persona. Los flujos deben estar en el mismo entorno donde se probará Approvals.
5. Identificar tres roles: **Solicitante** (cuenta que responderá Forms y recibirá avisos), **Aprobador** (cuenta autorizada que pueda responder Approvals), **Responsable técnico** (destinatario de alertas). Se admite usar la cuenta propia para los tres roles en un laboratorio individual; si se trabaja en pareja, usar las dos cuentas de laboratorio autorizadas. Anotar las direcciones verificadas en un documento local propio, no en el repositorio. No utilizar direcciones de ejemplo ni datos reales de clientes.
6. Abrir el centro de aprobaciones de Power Automate y comprobar que funciona para el aprobador. Si es el primer uso del entorno, TI debe completar el aprovisionamiento y realizar una prueba de aprobación antes de clase. Esto no sustituye la creación del flujo de la práctica 15.
7. Verificar que el sitio SharePoint permite crear listas: abrir **Contenido del sitio > Nuevo > Lista** sin crear la lista definitiva. En Forms, abrir la interfaz de creación y comprobar la disponibilidad de **Solo personas de mi organización pueden responder** y registro de nombre. No crear el formulario definitivo antes de P14.

## 3. Convenciones para los flujos

- La guía incluye el nombre de acciones en español y en inglés. Usar la búsqueda del diseñador y el conector indicado, no una acción homónima de otro conector. La interfaz puede variar por idioma y despliegue.
- En parámetros de acciones, utilizar el selector de contenido dinámico (rayo) para datos de disparadores/conectores; en **Expresión (fx)** introducir funciones sin `@` inicial. Para una acción renombrada, comprobar que el nombre interno que muestra la expresión coincida (los espacios suelen convertirse en guiones bajos). Renombrar antes de crear referencias. No escribir manualmente IDs de preguntas de Forms ni nombres internos del disparador si el selector ofrece su valor.
- Los valores de ejemplo de importes son unidades monetarias de trabajo. En entradas numéricas de prueba utilizar punto decimal sin separador de miles; la expresión `float(texto,'en-US')` corresponde a esa convención. No ejecutar conversión antes de validar el texto con `isFloat()`.
- Inicializar variables en el nivel principal; no dentro de Scope, condición o bucle. Los bucles que modifican variables se ejecutan secuencialmente. Los flujos PA15, PA16 y PA18 son versiones alternativas: solo una activa sobre la misma lista. Desactivar la anterior y esperar a que terminen sus ejecuciones antes de activar la siguiente. PA14 permanece activo durante el caso integrador.
- Guardar el flujo, comprobar errores del diseñador y usar **Probar** o generar el evento real. Los disparadores por correo y las recurrencias pueden tardar según el entorno; consultar el historial y no repetir envíos hasta comprobar si existe una ejecución en curso. No afirmar que un flujo se probó si no se ejecutó.
- Las pruebas se realizan con archivos y cuentas de laboratorio. Usar solo datos operativos del caso, nunca credenciales ni información de clientes. Enviar notificaciones únicamente a los destinatarios autorizados. Desactivar flujos programados y de recepción al terminar sus prácticas. Al finalizar P19, desactivar PA14 y PA18 si no se utilizarán más.

## 4. Referencias oficiales de apoyo

- [Introducción a flujos de nube](https://learn.microsoft.com/es-es/power-automate/overview-cloud)
- [Variables y ciclos](https://learn.microsoft.com/en-us/power-automate/create-variable-store-values)
- [Operaciones de datos](https://learn.microsoft.com/en-us/power-automate/data-operations)
- [Funciones de expresiones](https://learn.microsoft.com/en-us/azure/logic-apps/workflow-definition-language-functions-reference)
- [Conector Office 365 Outlook](https://learn.microsoft.com/en-us/connectors/office365/)
- [Conector OneDrive para la Empresa](https://learn.microsoft.com/en-us/connectors/onedriveforbusiness/)
- [Conector Microsoft Forms](https://learn.microsoft.com/en-us/connectors/microsoftforms/)
- [Conector SharePoint](https://learn.microsoft.com/en-us/connectors/sharepointonline/)
- [Preparar y usar Approvals](https://learn.microsoft.com/en-us/power-automate/get-started-approvals)
- [Crear flujos de nube programados](https://learn.microsoft.com/en-us/power-automate/run-scheduled-tasks)

[Volver al índice](README.md)
