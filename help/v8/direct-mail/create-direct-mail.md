---
audience: end-user
title: Creación de una entrega de correo directo
description: Obtenga información sobre cómo crear una entrega de correo directo con Adobe Campaign Web
exl-id: 9b5172b2-1880-4768-a33b-8a20ec5a30ab
TQID: 'https://experienceleague.adobe.com/ae0IUbZBdla45dSwwODEJg0Dd8rvA1TyR-fuzx2X6Vg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '537'
ht-degree: 23%
---
# Creación de una entrega de correo directo {#create-direct-mail}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una entrega de correo postal independiente eligiendo una plantilla, introduciendo sus propiedades y seleccionando una audiencia, de modo que esté listo para diseñar el contenido del archivo de extracción.

>[!ENDSHADEBOX]

Puede crear una entrega de correo postal independiente o crear una entrega de correo directo en el contexto de un flujo de trabajo de la campaña. Los pasos siguientes detallan el procedimiento para un envío de correo postal independiente (único). Si está trabajando en el contexto de un flujo de trabajo de campaña, los pasos de creación se detallan en [esta sección](../workflows/activities/channels.md#create-a-delivery-in-a-campaign-workflow).

Para crear un nuevo envío de correo postal independiente, siga estos pasos:

1. Vaya al menú **[!UICONTROL Envíos]** en el carril izquierdo y haga clic en el botón **[!UICONTROL Crear envío]**.

1. En la sección **[!UICONTROL Canal]**, elija **[!UICONTROL Correo directo]** como canal y seleccione una plantilla. [Más información sobre las plantillas](../msg/delivery-template.md)

1. Haga clic en el botón **[!UICONTROL Crear envío]** para confirmar.

   ![Captura de pantalla que muestra la creación de una entrega de correo directo](assets/dm-create.png){zoomable="yes"}

1. Escriba una **[!UICONTROL Etiqueta]** para la entrega y acceda a la lista desplegable de **[!UICONTROL Opciones adicionales]**. Si su entrega se basa en un esquema ampliado, hay **campos de opciones personalizadas** específicos disponibles.

   ![Captura de pantalla que muestra la configuración de propiedades para una entrega de correo directo](assets/dm-properties.png){zoomable="yes"}

   +++Configure las siguientes opciones según sus necesidades.
   * **[!UICONTROL Nombre interno]**: asignar un identificador único al envío.
   * **[!UICONTROL Carpeta]**: almacene el envío en una carpeta específica.
   * **[!UICONTROL Código de envío]**: organice los envíos con su propia convención de nomenclatura.
   * **[!UICONTROL Descripción]**: especifique una descripción para el envío.
   * **[!UICONTROL Naturaleza]**: especifique la naturaleza de la entrega con fines de clasificación.
   +++

1. Haga clic en el botón **[!UICONTROL Seleccionar público]** para dirigirse a un público destinatario existente o crear el suyo propio.

   * [Obtenga información sobre cómo seleccionar una audiencia existente](../audience/add-audience.md)
   * [Obtenga información sobre cómo crear una audiencia nueva](../audience/one-time-audience.md)

   ![Captura de pantalla que muestra la selección de audiencias para una entrega de correo directo](assets/dm-audience.png){zoomable="yes"}

   >[!NOTE]
   >
   >Los destinatarios del correo postal deben contener al menos sus nombres y direcciones postales. Se considera que una dirección está completa si el nombre, el campo de código postal y el campo de municipio o ciudad no están vacíos. Los destinatarios con direcciones incompletas se excluirán de los envíos de correo directo.

1. Active la opción **[!UICONTROL Habilitar grupo de control]** para establecer un grupo de control y medir el impacto de su envío. Los mensajes no se envían a ese grupo de control, por lo que puede comparar el comportamiento de la población que recibió el mensaje con el comportamiento de los contactos que no lo hicieron. [Aprenda a trabajar con grupos de control](../audience/control-group.md)

1. Haga clic en **[!UICONTROL Editar contenido]** para definir la información (columnas) que se exportarán al archivo de extracción. [Más información](content-direct-mail.md)

   ![Captura de pantalla que muestra la edición de contenido para una entrega de correo directo](assets/dm-content.png){zoomable="yes"}

1. Para programar su envío a una fecha y hora específicas, active la opción **[!UICONTROL Habilitar programación]**. Después de iniciar la entrega, el archivo de extracción se genera automáticamente en la fecha y hora exactas que defina. [Aprenda a programar envíos](../msg/gs-deliveries.md#gs-schedule).

   >[!NOTE]
   >
   >Cuando se realiza una entrega en el contexto de un flujo de trabajo, se debe utilizar la actividad **Planificador**. Más información sobre [esta página](../workflows/activities/scheduler.md).

1. Haga clic en **[!UICONTROL Configuración]** para acceder a las opciones avanzadas relacionadas con la plantilla de envíos. [Más información](../advanced-settings/delivery-settings.md)

   ![Captura de pantalla que muestra la configuración avanzada de un envío de correo postal](assets/dm-settings.png){zoomable="yes"}

1. Una vez que tu entrega de correo postal esté lista, haz clic en el botón **[!UICONTROL Revisar y enviar]** para validar y realizar la entrega y generar el archivo de extracción. [Obtenga información sobre cómo obtener una vista previa y enviar una entrega de correo directo](send-direct-mail.md)