---
audience: end-user
title: Creación de la versión de texto de un correo electrónico
description: Aprenda a crear la versión de texto de un correo electrónico
exl-id: 8d0ce346-64a6-4adf-9f2d-36a900db797f
TQID: 'https://experienceleague.adobe.com/L-EicaQ7CH2Glyh-Ikx6d0skrx5vh-lDoA8D4ziH06E'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 36%
---
# Creación de la versión de texto de un correo electrónico {#text-version-email}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a usar la sincronización de correo electrónico Designer de [!UICONTROL texto sin formato] con contenido de HTML y, a continuación, deshabilite [!UICONTROL Sincronizar con HTML] para editar la versión de texto de forma independiente, que se usa cuando el contenido de HTML no se puede mostrar.

>[!ENDSHADEBOX]

Se recomienda crear una versión de texto del cuerpo del correo electrónico, que se utiliza cuando no se puede mostrar el contenido HTML.

De forma predeterminada, el Diseñador de correo electrónico crea una versión de **[!UICONTROL Texto sin formato]** del correo electrónico, incluidos los campos de personalización. Esta versión se genera automáticamente y se sincroniza con la versión de HTML del contenido.

Si prefiere utilizar contenido diferente para la versión de texto sin formato, siga los pasos a continuación:

1. En el correo electrónico, seleccione la pestaña **[!UICONTROL Texto sin formato]**.

   ![Captura de pantalla que muestra la ficha Texto sin formato en la interfaz de Designer de correo electrónico.](assets/text_version_3.png){zoomable="yes"}

1. Utilice la opción **[!UICONTROL Sincronizar con HTML]** para deshabilitar la sincronización.

   ![Captura de pantalla que muestra la opción Sincronizar con HTML en la pestaña Texto sin formato.](assets/text_version_1.png){zoomable="yes"}

1. Haga clic en la marca de verificación para confirmar su elección.

   ![Captura de pantalla que muestra el botón de marca de verificación para confirmar la desactivación de la sincronización.](assets/text_version_2.png){zoomable="yes"}

1. Edite la versión de texto sin formato como desee.

>[!CAUTION]
>
>* Los cambios realizados en la vista **[!UICONTROL Texto sin formato]** no se reflejan en la vista de HTML.
>
>* Si vuelve a habilitar la opción **[!UICONTROL Sincronizar con HTML]** después de actualizar el contenido de texto sin formato, los cambios se perderán y se reemplazarán con el contenido de texto generado a partir de la versión de HTML.