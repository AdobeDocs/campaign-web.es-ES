---
audience: end-user
title: Importar el contenido de su correo electrónico
description: Obtenga información sobre cómo importar contenido de correo electrónico
exl-id: ef9c8e6f-f422-404e-9ebb-a89d1bd45e7f
TQID: 'https://experienceleague.adobe.com/tBeOFkGoxZ-QYEt6dse2-1KSiE318onNSEtGTYzTCO8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '370'
ht-degree: 23%
---
# Importar el contenido de su correo electrónico {#existing-content}

>[!CONTEXTUALHELP]
>id="acw_deliveries_email_import_content"
>title="Usar contenido de correo electrónico existente"
>abstract="El Diseñador de correo electrónico le permite importar contenido HTML existente. Este contenido puede ser un archivo HTML con una hoja de estilos incorporada o una carpeta .zip con el archivo HTML, la hoja de estilos (.css) y las imágenes."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a importar un archivo HTML o un paquete ZIP en el Designer de correo electrónico, a convertir el contenido para editarlo y a guardar el correo electrónico resultante como plantilla, de modo que pueda reutilizar el contenido de HTML que ya tenga.

>[!ENDSHADEBOX]

Puede importar contenido existente de HTML en Designer de correo electrónico. Este contenido puede ser el siguiente:

* Un **archivo HTML** con una hoja de estilo incorporada.
* Una carpeta **.zip** con el archivo HTML, la hoja de estilo (.css) y las imágenes.

>[!NOTE]
>
>No hay restricciones en la estructura de archivos .zip. Sin embargo, las referencias deben ser relativas y ajustarse a la estructura de árbol de la carpeta .zip.

>[!IMPORTANT]
>
>No use la etiqueta HTML `<base>` en el contenido del correo electrónico. Por motivos de seguridad, esta etiqueta no es compatible y puede evitar que el contenido se cargue en el editor de contenido. En su lugar, utilice direcciones URL absolutas para los vínculos y los recursos externos.

➡️ [Descubra esta función en vídeo](#video)

Para importar un archivo con contenido de HTML, siga los pasos a continuación.

1. En la página de inicio de [Enviar correo electrónico a Designer](get-started-email-designer.md), seleccione **[!UICONTROL Importar HTML]**.

   ![Captura de pantalla que muestra la opción Importar HTML en la página de inicio de Designer de correo electrónico.](assets/html-import.png){zoomable="yes"}

1. Arrastre y suelte el archivo HTML o .zip que contiene el contenido de HTML y haga clic en **[!UICONTROL Importar]**.

1. Una vez cargado el contenido de HTML, el contenido estará en **[!UICONTROL modo de compatibilidad]**.

   En este modo, puede personalizar el texto, agregar vínculos o incluir recursos en el contenido.

   ![Captura de pantalla que muestra el contenido subido de HTML en modo de compatibilidad.](assets/html-imported.png){zoomable="yes"}

1. Para aprovechar los componentes de contenido de Email Designer, accede a la pestaña **[!UICONTROL HTML converter]** y haz clic en **[!UICONTROL Convert]**.

   ![Captura de pantalla que muestra la ficha Convertidor de HTML y el botón Convertir.](assets/html-imported-2.png){zoomable="yes"}

   >[!NOTE]
   >
   >El uso de una etiqueta `<table>` como primera capa de un archivo HTML puede causar la pérdida de estilo, incluida la configuración del fondo y el ancho en la etiqueta de la capa superior.

1. Personalice el archivo importado según sea necesario con las funcionalidades de Designer de correo electrónico. [Más información](content-components.md)

## Vídeos explicativos {#video}

Obtenga información sobre cómo crear un mensaje de correo electrónico cargando HTML, haciéndolo compatible con el Designer de correo electrónico y convirtiéndolo en una plantilla.

>[!VIDEO](https://video.tv.adobe.com/v/3447035/?captions=spa&quality=12)