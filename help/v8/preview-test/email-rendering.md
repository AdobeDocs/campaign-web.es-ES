---
audience: end-user
title: Prueba de representación de correo electrónico
description: Obtenga información sobre cómo probar el procesamiento de correo electrónico en la interfaz de usuario web de Campaign
exl-id: 5cdbce8b-3969-470d-8019-1edc58433146
TQID: 'https://experienceleague.adobe.com/EY2zw8-EfxmTKS3kCcigZY5f-piIO7S2s-gT8knFbeY'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '282'
ht-degree: 2%
---
# Prueba de representación de correo electrónico {#email-rendering}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a cumplir los requisitos previos para el procesamiento de correo electrónico en [!DNL Adobe Campaign], conecte su cuenta de Litmus y ejecute pruebas que muestren vistas previas en clientes de escritorio, móviles y basados en web, de modo que el mensaje se muestre de forma óptima para los destinatarios.

>[!ENDSHADEBOX]

Antes de enviar el correo electrónico, asegúrese de que el mensaje se muestre de forma óptima para los destinatarios en varios clientes y dispositivos web.

Para lograr esto, usa tu cuenta de **Litmus** en [!DNL Adobe Campaign] para previsualizar tu procesamiento de correo electrónico al instante en diferentes contextos. Esto le permite comprobar la compatibilidad con las principales aplicaciones de escritorio, servicios de correo web, dispositivos móviles y mucho más.

>[!CAUTION]
>
>El uso del procesamiento de correo electrónico en Campaign envía una prueba a un sistema de terceros. Al conectar su cuenta de Litmus con [!DNL Campaign], reconoce que Adobe no es responsable de ningún dato que pueda enviar a ese tercero. La política de retención de datos de correo electrónico de Litmus se aplica a estos correos electrónicos, incluidos los datos de personalización que pueden incluirse en estas pruebas. Para acceder o eliminar estos datos, póngase en contacto directamente con Litmus.

Para acceder a las funcionalidades de procesamiento de correo electrónico, complete los siguientes requisitos previos:

* Tener una cuenta de Litmus.
* Perfiles de Select o perfiles de prueba. Aprenda en [esta sección](preview-content.md).

A continuación, siga los pasos a continuación.

1. En la pantalla [Editar contenido](../email/edit-content.md) o en el [Designer de correo electrónico](../email/get-started-email-designer.md), haga clic en el botón **[!UICONTROL Simular contenido]**.

1. Select presionó el botón **[!UICONTROL Procesar correo electrónico]**.

   ![Botón Simular contenido en el editor de correo electrónico](assets/simulate-rendering-button.png){zoomable="yes"}

1. Haga clic en **Conectar su cuenta de Litmus** en la sección superior derecha.

   ![Opción de conexión a cuenta Litmus en la interfaz de procesamiento de correo electrónico](assets/simulate-rendering-litmus.png){zoomable="yes"}

1. Introduzca sus credenciales de e inicie sesión.

   ![Pantalla de inicio de sesión de cuenta Litmus](assets/simulate-rendering-credentials.png){zoomable="yes"}

1. Haga clic en el botón **Ejecutar prueba** para generar vistas previas de correo electrónico.

1. Revise el contenido de su correo electrónico en clientes populares de escritorio, móviles y web.

   ![Vistas previas de procesamiento de correo electrónico en diferentes clientes](assets/simulate-rendering-previews.png){zoomable="yes"}

<!--
TO CHECK IF user is directed to Litmus or if the email rendering is shown directly in the Campaign UI.

CONTENT ABOVE COPIED FROM AJO

If not redirecting to Litmus:

To test the email rendering, follow these steps:

1. Access the email content creation screen, then click **[!UICONTROL Simulate content]**.

1. Click the **[!UICONTROL Render email]** button.

    The left pane provides various desktop, mobile, and web-based email clients. Select the desired email client to display a preview of your email in the right pane. 

    ![Preview pane showing email rendering across selected clients](assets/render-context.png){zoomable="yes"}

    >[!NOTE]
    >
    >The email clients list provides a sample of the major mail clients. Additional email clients are available from the filter button next to the top search bar.

 
-->