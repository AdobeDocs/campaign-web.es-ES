---
audience: end-user
title: Introducción a envíos externos
description: Obtenga información sobre cómo crear y enviar envíos externos con Adobe Campaign Web
exl-id: 08fe9333-aa35-4acf-ba41-4c6895049bbc
TQID: 'https://experienceleague.adobe.com/PssWyAdLFJ02--DZtt2AOjtbyoVcYip-cJvSqrr0aH4'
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
source-wordcount: '502'
ht-degree: 8%
---
# Envíos externos {#gs-direct-mail}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear una cuenta externa de [!UICONTROL Enrutamiento] dedicada y, a continuación, a crear y enviar una entrega externa para que un proveedor pueda enviar mensajes push, SMS o correo electrónico personalizados de forma masiva desde un archivo de extracción.

>[!ENDSHADEBOX]

Adobe Campaign le permite administrar los envíos creados fuera de Campaign para enviar correos electrónicos personalizados, mensajes SMS o notificaciones push (iOS y Android) de forma masiva a través de un sistema externo.

<!--The supported channels are Email, Mobile (SMS), and Push (iOS and Android).-->

Al crear un envío externo, Adobe Campaign genera automáticamente un archivo de extracción que contiene todos los perfiles de destino y los datos seleccionados. Este archivo se envía al servidor de su elección, que administra el proceso de envío.

## Crear una cuenta externa dedicada {#routing-external-account}

Se debe configurar una cuenta externa específica para usarla en los envíos externos. Debe ser del tipo **[!UICONTROL Routing]**.

>[!NOTE]
>
>Aprenda a crear una cuenta externa de tipo enrutamiento en [esta sección](../administration/external-account.md#routing).

Por ejemplo, seleccione el canal **[!UICONTROL Móvil (SMS)]** para la cuenta externa. **[!UICONTROL Externo]** está seleccionado de manera predeterminada como **[!UICONTROL Modo de envío]**.

![Configuración del modo de envío de cuenta externa](../administration/assets/external-account-delivery-mode.png){zoomable="yes"}

## Creación y envío de la entrega externa {#create-external-delivery}

Una vez configurada la cuenta externa específica, cree la entrega externa. Siga los pasos a continuación.

1. Cree una entrega. [Descubra cómo](create-deliveries.md)

   Tiene tres opciones:

   * **En un flujo de trabajo**: agrega una actividad de canal externo (correo electrónico, SMS o push) al flujo de trabajo. Para obtener instrucciones detalladas sobre cómo configurar el flujo de trabajo, consulte [esta página](../workflows/gs-workflow-creation.md).
   * **En una campaña**: después de crear una campaña, puede crear un envío externo de correo electrónico, SMS o canal push. Para obtener más información sobre la configuración de la campaña, consulte [esta página](../campaigns/gs-campaigns.md).
   * **Envío independiente**: Capte clientes de forma directa e instantánea con un envío externo individual. [Aprenda a crear un envío](../msg/gs-deliveries.md)

1. En la entrega o plantilla de entrega [settings](../advanced-settings/delivery-settings.md), seleccione la cuenta externa creada para el canal de su elección (en este ejemplo, el canal SMS) y guarde.

   ![Configuración de enrutamiento de envío externo](assets/external-delivery-routing.png){zoomable="yes"}

   >[!NOTE]
   >
   >Si va a crear una entrega, asegúrese de haber seleccionado una [plantilla de entrega](delivery-template.md) con una cuenta externa del tipo **[!UICONTROL Enrutamiento]**. De lo contrario, no podrá seleccionar la cuenta dedicada creada [arriba](#routing-external-account).

1. En la sección de la entrega **[!UICONTROL Contenido]**, haga clic en **[!UICONTROL Editar contenido]**.

   ![Editar contenido en envío externo](assets/external-delivery-edit-content.png){zoomable="yes"}

1. A diferencia de una entrega estándar, no diseña el contenido del mensaje en sí. En su lugar, defina las propiedades y columnas del archivo que se enviarán al sistema externo.

   ![Configuración de propiedades de archivo para envío externo](assets/external-delivery-file-properties.png){zoomable="yes"}

   Siga los mismos pasos que al diseñar el contenido del archivo de extracción generado por [envíos de correo directo](../direct-mail/content-direct-mail.md):

   * Defina las propiedades del archivo de extracción. [Más información](../direct-mail/content-direct-mail.md#properties)
   * Select muestra las columnas que contienen la información que se va a exportar al archivo. [Más información](../direct-mail/content-direct-mail.md#content)

1. Previsualice el archivo y envíe pruebas<!--not in UI right now - to check-->. [Descubra cómo](../direct-mail/send-direct-mail.md#preview-dm)

   ![Simular envío externo](assets/external-delivery-simulate.png){zoomable="yes"}

1. Realice la entrega para generar el archivo de extracción. [Descubra cómo](../direct-mail/send-direct-mail.md#send-dm)

Una vez entregado el envío, el archivo de extracción se genera automáticamente y se exporta a la ubicación especificada en la [cuenta externa](../administration/external-account.md#create-ext-account) seleccionada en la configuración de la plantilla de envío.

Rastree los KPI de la página de envío y los datos del menú **[!UICONTROL Registros]**.