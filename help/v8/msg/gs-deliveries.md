---
product: campaign
title: Acceso a los envíos
description: Obtenga información sobre cómo acceder y administrar los envíos en Campaign Web
feature: Email, Push, SMS, Cross Channel Orchestration
role: User
level: Beginner
exl-id: 3afff35c-c15f-46f8-b791-9bad5e38ea44
TQID: 'https://experienceleague.adobe.com/P9OIAwfErA7-JDq-nlxKBelTAR0vn8QVVcghdIxyth4'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
subfeature_v2:
  - id: a4657621-810c-498b-8a27-7ced9c176dda
    internal-label: Push notifications
  - id: b1bd1421-1927-4c59-9bc6-ce292360e43b
    internal-label: SMS Messaging
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: f4a1136890e690d81132a520fa2cbd957109a225
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 36%
---
# Acceso a los envíos {#work-with-deliveries}

>[!CONTEXTUALHELP]
>id="acw_deliveries_list"
>title="Entregas"
>abstract="Un envío es una comunicación que se envía a un público a través de un canal específico: correo electrónico, SMS o Push. En esta pantalla, puede editar, duplicar y eliminar los envíos existentes. También puede ver los informes de los envíos completados. Haga clic en el botón **Crear envío** para añadir un nuevo envío."

## Acceso a los envíos {#access}

>[!CONTEXTUALHELP]
>id="acw_deliveries_additional_target"
>title="Destino adicional"
>abstract="Estas reglas solo pueden modificarse en la consola del cliente."

Se puede acceder a los envíos desde el menú **[!UICONTROL Envíos]** del panel de navegación izquierdo. Todos los envíos creados desde la consola de cliente o la interfaz de usuario web aparecen en esta lista. Desde esta pantalla, puede monitorizar todas las entregas existentes, duplicarlas o eliminarlas, o crear otras nuevas.

![Lista de envíos mostrados en la interfaz](assets/deliveries-list.png)

Para abrir una entrega, haga clic en su nombre en la lista. La entrega se abre, lo que le permite realizar varias acciones, como editar sus parámetros, comprobar su ejecución o monitorizar su rendimiento mediante informes dedicados.

![Pantalla de detalles de envío que muestra parámetros e informes](assets/delivery-details.png)

Si abre una entrega creada en la consola del cliente, pueden mostrarse dos secciones nuevas para la audiencia. Estos parámetros solo se pueden modificar en la consola.

* **[!UICONTROL Destino adicional]**: indica que se han configurado varios destinos para este envío.

* **[!UICONTROL Destino de prueba adicional]**: indica que se ha definido una condición dinámica para los destinos de prueba en este envío.

![Mensaje de advertencia sobre la configuración de destino adicional](assets/target-warning-audience.png){zoomable="yes"}

## Duplicación de un envío {#delivery-duplicate}

Puede crear una copia de un envío existente, ya sea desde la lista de envíos o desde el panel de control de envíos.

Para duplicar un envío de la lista de envíos, siga estos pasos:

1. Haga clic en el botón de tres puntos de la derecha, junto al nombre del envío que desea duplicar.
1. Seleccione **[!UICONTROL Duplicar]**.
1. Confirme la duplicación. El nuevo panel de envío se abre en la pantalla central.

Para duplicar un envío desde su panel de control, siga estos pasos:

1. Abra la entrega y haga clic en el botón **[!UICONTROL ...Más]** en la sección superior de la pantalla.
1. Seleccione **[!UICONTROL Duplicar]**.
1. Confirme la duplicación. La nueva entrega reemplaza la entrega actual en la pantalla central.

## Eliminación de un envío {#delivery-delete}

Las entregas se eliminan de la lista de entregas, ya sea de la entrada de entrega principal en el carril izquierdo o de la lista de entregas de una campaña.

Para eliminar un envío de la lista de envíos, siga estos pasos:

1. Haga clic en el botón de tres puntos de la derecha, junto al nombre de la entrega que desea eliminar.
1. Seleccione **[!UICONTROL Delete]**.
1. Confirme la eliminación.

![Eliminando un envío de la interfaz de la lista de envíos](assets/delete-delivery-from-list.png)

Todas los envíos están disponibles en estas listas, pero los envíos creados en un flujo de trabajo no se pueden eliminar de allí. Para eliminar una entrega creada en el contexto de un flujo de trabajo, elimine la actividad de entrega del flujo de trabajo.

Para eliminar un envío de un flujo de trabajo, siga estos pasos:

1. Select activa la actividad envío.
1. Haga clic en el icono **[!UICONTROL Eliminar]** en el panel derecho.
1. Confirme la eliminación. Si la entrega tiene nodos secundarios, elija eliminarlos también o mantenerlos.

![Eliminando una actividad de envío dentro de un flujo de trabajo](assets/delete-delivery-from-wf.png)