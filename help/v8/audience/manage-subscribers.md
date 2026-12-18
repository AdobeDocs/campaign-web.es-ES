---
audience: end-user
title: Administración de los suscriptores
description: Obtenga información sobre cómo administrar y entregar a los suscriptores de un servicio en Adobe Campaign Web
exl-id: cf72d27e-365c-4edc-b661-a67c148f0eeb
TQID: 'https://experienceleague.adobe.com/4-ZuptAIqEcFECF-a-ocCGG8kImzn-OHp34UnSToF9c'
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
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 0%
---
# Administración de los suscriptores {#manage-subscribers}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar perfiles a un servicio de suscripción existente y a enviar mensajes de confirmación; a continuación, elimine los suscriptores de forma manual o automática para que pueda mantener con exactitud sus listas de suscriptores.

>[!ENDSHADEBOX]

Una vez que [haya creado un servicio](manage-services.md#create-service), puede agregar suscriptores, cancelar la suscripción de destinatarios y enviar mensajes a los suscriptores de ese servicio.

La administración de suscriptores se detalla en esta página. Para aprender a enviar mensajes a los suscriptores, consulte [esta sección](../msg/send-to-subscribers.md).

## Añadir suscriptores a su servicio {#add-subscribers}

Para añadir suscriptores manualmente, siga los pasos a continuación.

1. Select tiene un servicio existente de la lista **[!UICONTROL Servicios de suscripción]**.

1. Vaya a la ficha **[!UICONTROL Suscriptores]** y haga clic en **[!UICONTROL Agregar suscriptores]**.

   ![Captura de pantalla que muestra la ficha Suscriptores en la interfaz de servicios de suscripción.](assets/service-subscribers-tab.png){zoomable="yes"}

1. Select los perfiles que deseas agregar de la lista y haz clic en **[!UICONTROL Confirmar]**.

   ![Captura de pantalla que muestra la interfaz de selección de perfiles para agregar suscriptores.](assets/service-subscribers-select-profiles.png){zoomable="yes"}

1. Haga clic en **[!UICONTROL Enviar]**<!--if you click cancel, does it mean that no message is sent but recipients are still subscribed, or they are not subscribed? it's 2 different actions in the console)--> para que los destinatarios seleccionados reciban la suscripción [mensaje de confirmación](manage-services.md#create-confirmation-message) que definió al [crear el servicio](manage-services.md#create-service).

   ![Captura de pantalla que muestra la interfaz de mensajes de confirmación para agregar suscriptores.](assets/service-subscribers-confirmation-msg.png){zoomable="yes"}

   >[!NOTE]
   >
   >Si selecciona **[!UICONTROL Cancelar]**, no se enviará ningún mensaje de confirmación a los perfiles seleccionados, pero están suscritos.

Los perfiles agregados se muestran en la ficha **[!UICONTROL Suscriptores]**. Ahora están suscritos a su servicio.

## Eliminación de suscriptores del servicio {#remove-subscribers}

### Cancelar la suscripción manual de perfiles {#manual-unsubscription}

Una vez que [agregaste suscriptores](#add-subscribers) a tu servicio, puedes cancelar manualmente la suscripción de cada uno de ellos. Siga los pasos a continuación.

1. Select tiene un servicio existente de la lista **[!UICONTROL Servicios de suscripción]**.

1. Haga clic en el icono de tres puntos junto al nombre del destinatario deseado y seleccione **[!UICONTROL Eliminar]**.

   ![Captura de pantalla que muestra la opción de eliminación para cancelar la suscripción de perfiles.](assets/service-subscribers-delete.png){zoomable="yes"}

1. Confirme la eliminación.

1. Haga clic en **[!UICONTROL Enviar]** para que el destinatario seleccionado reciba el [mensaje de confirmación](manage-services.md#create-confirmation-message) de baja que definió al [crear el servicio](manage-services.md#create-service).

   ![Captura de pantalla que muestra la interfaz de mensajes de confirmación para cancelar la suscripción de perfiles.](assets/service-subscribers-delete-confirmation.png){zoomable="yes"}

El destinatario se eliminó de la ficha **[!UICONTROL Suscriptores]** y ya no está suscrito a su servicio.

### Cancelar automáticamente la suscripción de destinatarios {#automatic-unsubscription}

Un servicio de suscripción puede tener una duración limitada. La suscripción a los perfiles se cancela automáticamente cuando caduca el período de validez.

Este período se especificó al [crear el servicio](manage-services.md#create-service). En **[!UICONTROL Opciones adicionales]**, deshabilite la opción **[!UICONTROL Período de validez ilimitado]** y defina un período de validez para el servicio.

![Captura de pantalla que muestra la configuración del período de validez de un servicio de suscripción.](assets/service-create-validity-period.png){zoomable="yes"}

Una vez que caduca la duración especificada, se cancela la suscripción de forma automática a todos los suscriptores de ese servicio.