---
audience: end-user
title: Configuración y administración del proceso de aprobación
description: Obtenga información sobre cómo administrar las aprobaciones de campañas de marketing en Campaign Web
feature: Approvals, Campaigns
exl-id: 8140f904-ec0a-44e1-981f-0e050d3c9cdb
TQID: 'https://experienceleague.adobe.com/Gpk7fY-VSFdgvgJo2STGjJ8-mHBkVZnp8cD-bFZrWpU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: ce296ecd-3d06-45ab-83c3-37214e8ce31c
    internal-label: Approvals
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1001'
ht-degree: 11%
---
# Administración del proceso de aprobación {#campaign-approvals}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn2"
>title="Tipos de aprobación adicionales"
>abstract="Ahora es posible requerir aprobaciones de presupuesto y de inicio de entrega para las entregas de Campaign, además de aprobaciones de contenido y de público destinatario."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=es" text="Consulte las notas de la versión"

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar las opciones de aprobación, enviar contenido o destinatarios para su aprobación, aprobar o rechazar envíos y realizar un seguimiento de su estado para poder garantizar el control de calidad antes de que se envíen los envíos de la campaña.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Las aprobaciones solo están disponibles para campañas y envíos creados dentro de una campaña.

El proceso de aprobación ayuda a coordinar varias partes interesadas y garantiza el control de calidad antes de realizar los envíos. Utilice aprobaciones cuando su organización requiera que equipos diferentes lo validen, como administradores de marketing que revisan contenido o analistas de datos que validan públicos destinatarios.

Cuando las aprobaciones están habilitadas, debe enviar el contenido o el destino para la aprobación. Los revisores designados reciben notificaciones por correo electrónico que solicitan validación y pueden aprobarlas o rechazarlas directamente desde la interfaz de usuario web. No se pueden realizar envíos hasta que se hayan concedido todas las aprobaciones necesarias. Puede activar:

* **Aprobación de contenido**: valide el contenido, el diseño y la personalización del mensaje. Puede añadir un paso de edición antes de la aprobación de contenido, gestionado por un operador designado, y un paso de aprobación para un revisor externo una vez que el contenido se haya aprobado internamente.
* **Aprobación de destino**: valide la audiencia y los criterios de segmentación
* **Aprobación de presupuesto**: valide el presupuesto del envío
* **Inicio de la entrega**: restringir quién puede comenzar a enviar la entrega a un revisor específico
* **Confirmación de envío**: se requiere una confirmación final antes de enviar

## Configuración de la aprobación {#configure-approvals}

La configuración de aprobación se hereda de la plantilla de campaña y se puede modificar para campañas individuales. La misma sección **[!UICONTROL Aprobaciones]** también está disponible en la configuración de una entrega creada dentro de una campaña, lo que le permite anular la configuración de nivel de campaña solo para esa entrega.

Siga estos pasos para configurar la aprobación en el nivel de campaña:

1. Abra su campaña o plantilla de campaña o cree una nueva desde el menú **[!UICONTROL Campañas]**.

1. Haga clic en el botón **[!UICONTROL Configuración]** en la parte superior derecha del panel de campañas.

1. En la sección **[!UICONTROL Aprobaciones]**, configure las siguientes opciones:

   ![Captura de pantalla que muestra la configuración de aprobación de la campaña](assets/approvals1.png){zoomable="yes"}

   >[!NOTE]
   >
   > Si decide habilitar una opción de aprobación, haga clic en el icono de carpeta en el campo **[!UICONTROL Revisor]** para seleccionar un operador o grupo de operadores.

1. Configurar **[!UICONTROL aprobación de contenido]**: cuando está habilitado, el contenido de la entrega debe aprobarse antes de enviarse. Cuando esta opción está habilitada, se muestran dos campos:

   * **[!UICONTROL Asignar edición de contenido]**: agrega un paso de edición antes de la aprobación de contenido. Se notifica a un operador designado, como un administrador web, que edite el contenido y, a continuación, lo pone a disposición para su aprobación.
   * **[!UICONTROL Aprobación de contenido externo]**: agrega un paso de aprobación para un revisor externo, como un socio o proveedor, que valida la representación del envío (por ejemplo, la coherencia de la marca) una vez que el contenido se ha aprobado internamente.

1. Defina la **[!UICONTROL aprobación de destino]**: cuando esté habilitada, la audiencia de destino de entrega debe aprobarse.

1. Establezca **[!UICONTROL Budget approval]**: cuando esté habilitado, se debe aprobar el presupuesto de entrega. Esta opción requiere que ya se haya asignado un presupuesto a la campaña, que actualmente se realiza desde la consola del cliente.

1. Establezca **[!UICONTROL Delivery start]**: restrinja el inicio de la entrega a un operador o grupo de operadores específico. Si un operador no autorizado intenta realizar la entrega, ve un error que indica que no está autorizado para realizar esta acción.

1. Establezca **[!UICONTROL Confirmar la entrega antes de enviarla]**: requiere una confirmación manual final antes de enviarla, incluso después de completar todas las demás aprobaciones.

>[!NOTE]
>
>* Si no se especifica ningún revisor, el propietario de la campaña se asigna como revisor.
>* Los revisores necesitan los permisos adecuados para aprobar los envíos. Solo los usuarios identificados en la lista de revisores pueden aprobar.

## Enviar para aprobación {#submit-approval}

Después de crear la entrega, siga estos pasos para enviar contenido y destinatario para su aprobación.

>[!NOTE]
>
>Las aprobaciones se aplican si la entrega se creó directamente en la campaña o a través de un flujo de trabajo de la campaña.

1. En el panel de envío, haga clic en el botón **[!UICONTROL Enviar contenido]**. Los revisores designados pueden aprobarlo o rechazarlo. Consulte esta [sección](#approve-reject).

   ![Captura de pantalla que muestra el botón Enviar contenido](assets/approvals2.png){zoomable="yes"}

   El estado de aprobación cambia a pendiente en la sección **[!UICONTROL Properties]** del panel de envío. Consulte esta [sección](#track-approvals).

1. Una vez aprobado el contenido, haga clic en el botón **[!UICONTROL Preparar]** para preparar el objetivo de la entrega. El sistema prepara la audiencia y los criterios de segmentación.

1. Haga clic en el botón **[!UICONTROL Enviar destino]**. Los revisores designados pueden aprobarlo o rechazarlo. Consulte esta [sección](#approve-reject).

   ![Captura de pantalla que muestra el botón Enviar destino](assets/approvals5.png){zoomable="yes"}

   El estado de aprobación cambia a pending. Consulte esta [sección](#track-approvals).

1. Si la aprobación del presupuesto está habilitada, envíe el presupuesto para su aprobación siguiendo el mismo principio. Los revisores designados pueden aprobarlo o rechazarlo. Consulte esta [sección](#approve-reject).

1. Una vez aprobado el objetivo y, si procede, el presupuesto, la preparación se reanuda y se puede realizar la entrega.

>[!NOTE]
>Si se rechaza una aprobación, el propietario de la entrega debe realizar todos los cambios necesarios en el contenido o el destino según los comentarios del revisor y volver a enviar para su aprobación.

## Aprobar o rechazar {#approve-reject}

Los revisores designados pueden aprobar o rechazar envíos de contenido, objetivos y presupuestos. Consulte esta [sección](#submit-approval).

>[!NOTE]
>Para que se envíe la notificación por correo electrónico, la dirección del revisor debe configurarse en la instancia de.

1. Cuando reciba el correo electrónico de notificación, abra la entrega que requiera aprobación directamente desde la interfaz de usuario web.

1. Revise el contenido o la información de destino.

1. Haga clic en el botón **[!UICONTROL Aprobar contenido]**, **[!UICONTROL Aprobar destino]** o **[!UICONTROL Aprobar presupuesto]**.

   ![Captura de pantalla que muestra el botón Aprobar contenido en el panel de envío](assets/approvals3.png){zoomable="yes"}

1. Haga clic en **[!UICONTROL Aprobar]** o **[!UICONTROL Rechazar]**.

1. Opcionalmente, agregue **[!UICONTROL Comment]** para explicar su decisión.

   ![Captura de pantalla que muestra el diálogo de aprobación con los botones Aprobar, Rechazar y el campo Comentario](assets/approvals4.png){zoomable="yes"}

1. Confirme su decisión. El estado de aprobación se actualiza inmediatamente en el panel de envío. Consulte esta [sección](#track-approvals).

## Seguimiento del estado de aprobación {#track-approvals}

El estado de aprobación es visible en la sección **[!UICONTROL Propiedades]** del panel de envío. El estado muestra qué aprobaciones están esperando y su estado actual:

![Captura de pantalla que muestra el estado de aprobación](assets/approvals5.png){zoomable="yes"}

* **[!UICONTROL En edición]**: el contenido o el destino aún no se ha enviado para su aprobación
* **[!UICONTROL Aprobación pendiente]**: el contenido o el destino está a la espera de revisión
* **[!UICONTROL Aprobado]**: el revisor ha aprobado el contenido o el destino
* **[!UICONTROL Rechazado]**: el revisor ha rechazado el contenido o el destino

La sección de aprobación muestra todas las aprobaciones y actualizaciones habilitadas en tiempo real a medida que los revisores validan o rechazan cada paso.

## Temas relacionados {#related}

* [Creación de campañas](create-campaigns.md)
* [Administración de campañas](manage-campaigns.md)
