---
audience: end-user
title: Introducción a los públicos
description: Aprenda a trabajar con audiencias en Adobe Campaign Web
exl-id: ce0785a0-6af5-4ea1-ace7-0ce9d3ff065f
TQID: 'https://experienceleague.adobe.com/KGSuhMYvY3J-PVy6xB-XLHyQOkOvYFen8Lzn4cS0nTQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '453'
ht-degree: 24%
---
# Introducción a los públicos {#monitor-manage}

>[!CONTEXTUALHELP]
>id="acw_audiences_properties"
>title="Propiedades"
>abstract="Aquí puede encontrar un resumen de las propiedades del público, como su origen o su carpeta de almacenamiento. Haga clic en el vínculo en la sección **Último flujo de trabajo** para abrir el flujo de trabajo que se ha utilizado para crear el público."

>[!CONTEXTUALHELP]
>id="acw_audiences_count"
>title="Tamaño de público"
>abstract="Aquí puede encontrar el número total de perfiles dentro del público. Haga clic en el botón **Calcular** para actualizar y volver a calcular los resultados del público."

>[!CONTEXTUALHELP]
>id="acw_audiences_targeting"
>title="Direccionamiento"
>abstract="Direccionamiento"

>[!CONTEXTUALHELP]
>id="acw_audiences_workflow_error_data_execution"
>title="Error de público"
>abstract="Los datos de público no están disponibles. Espere al final de la ejecución del flujo de trabajo."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a examinar las audiencias disponibles y sus orígenes en la web de Campaign, a inspeccionar las propiedades de las audiencias y los recuentos de perfiles, y a personalizar la vista de datos para que pueda examinar quién pertenece a cada audiencia.

>[!ENDSHADEBOX]

La audiencia es el destinatario principal del envío: los perfiles que reciben los mensajes. Se puede acceder a la lista de audiencias disponibles para usar en Campaign Web desde el menú **[!UICONTROL Audiencias]**.

![Captura de pantalla que muestra la lista de audiencias disponibles en Campaign Web.](assets/audiences-list.png){zoomable="yes"}

Las audiencias pueden proceder de varias fuentes. La columna **[!UICONTROL Origen]** indica dónde se ha creado una audiencia determinada:

* **[!UICONTROL Adobe Campaign]**: estas audiencias se han creado en la [interfaz de usuario web de Adobe Campaign](create-audience.md) o en la [consola de cliente de Adobe Campaign v8](https://experienceleague.adobe.com/docs/campaign/campaign-v8/audience/create-audiences/create-audiences.html?lang=es){target="_blank"}.

* **[!UICONTROL Adobe Experience Platform:]** Estas audiencias se han creado en Adobe Experience Platform y se integran en el sitio web de Campaign mediante la integración de orígenes y destinos de Adobe. Aprenda a configurar esta integración en la [documentación de Campaign v8 (consola de cliente)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/ac-aep/ac-aep.html?lang=es){target="_blank"}.

  ➡️ [Descubra esta función en vídeo](#video)

Para obtener información adicional sobre una audiencia, ábrala en la lista. Se muestran las propiedades de la audiencia junto con el número de perfiles incluidos en la audiencia. Actualice la recuento de público en cualquier momento con el botón **[!UICONTROL Calcular]**.

Para obtener una vista previa del esquema temporal de una audiencia, haga clic en el botón **[!UICONTROL Vista previa del esquema]** en la sección Propiedades.

La ficha **[!UICONTROL Datos]** le permite visualizar los perfiles que forman parte de la audiencia. Personalice esta vista añadiendo columnas adicionales o utilice filtros avanzados para restringir los datos mostrados.

![Captura de pantalla que muestra detalles de audiencia, incluidos perfiles y opciones de personalización.](assets/audiences-details.png){zoomable="yes"}

Para duplicar o eliminar una audiencia, haga clic en el botón **[!UICONTROL Más acción]** disponible en la lista de audiencias junto al nombre de la audiencia o dentro de una pantalla de detalles de audiencia.

## Vídeos explicativos {#video}

Obtenga información sobre cómo crear un destino para utilizar una audiencia de Experience Platform en la interfaz de usuario web de Adobe Campaign.

>[!VIDEO](https://video.tv.adobe.com/v/3427635?quality=12)

Encontrará información detallada sobre cómo configurar la integración de orígenes y destinos de Adobe en la [documentación de Campaign v8 (consola de cliente)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/connect/ac-aep/ac-aep.html?lang=es){target="_blank"}.