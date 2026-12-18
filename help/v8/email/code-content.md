---
audience: end-user
title: Codifique su propio contenido de correo electrónico
description: Aprenda a codificar su propio contenido de correo electrónico
exl-id: a387bff6-3dc8-421c-9efd-043c16694ef0
TQID: 'https://experienceleague.adobe.com/PPrenfLb4utuqvAsrSitbtZzDHcCehzrOMK4R7L2EMw'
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
source-wordcount: '209'
ht-degree: 10%
---
# Codifique su propio contenido de correo electrónico {#code-content}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a escribir HTML sin procesar usando [!UICONTROL Codifique su propio código] en el Designer de correo electrónico, agregue personalización desde el panel izquierdo y previsualice el resultado con perfiles de prueba para poder generar contenido de correo electrónico directamente en el código.

>[!ENDSHADEBOX]

Use el modo **[!UICONTROL Codifique su propio]** para importar HTML sin procesar y codifique el contenido de su correo electrónico.

>[!CAUTION]
>
>Este método requiere conocimientos de HTML.

>[!IMPORTANT]
>
>No use la etiqueta HTML `<base>` en el contenido del correo electrónico. Por motivos de seguridad, esta etiqueta no es compatible y puede evitar que el contenido se cargue en el editor de contenido. En su lugar, utilice direcciones URL absolutas para los vínculos y los recursos externos.

1. En la página de inicio de [Enviar correo electrónico a Designer](get-started-email-designer.md), seleccione **[!UICONTROL Codifique su propio código]**.

   ![Captura de pantalla que muestra la opción &quot;Codifique usted mismo&quot; en la página de inicio de Designer de correo electrónico](assets/code-your-own.png){zoomable="yes"}

1. Introduzca o pegue el código HTML sin procesar en el lienzo principal.

1. Utilice el panel izquierdo para acceder a las funciones de personalización. [Más información](../personalization/gs-personalization.md)

   ![Captura de pantalla que muestra el editor de código con opciones de personalización en el panel izquierdo](assets/code-editor-personalization.png){zoomable="yes"}

1. Haga clic en el botón **[!UICONTROL Simular contenido]** para obtener una vista previa del diseño y la personalización del mensaje mediante perfiles de prueba. [Más información](../preview-test/preview-test.md)

1. Una vez completado el código, haz clic en **[!UICONTROL Guardar y cerrar]** para volver a la pantalla de creación de mensajes y finalizar el mensaje.