---
audience: end-user
title: Añadir un vínculo a la página espejo
description: Aprenda a añadir y administrar el vínculo a la página espejo
exl-id: 0c22357f-0465-4fdc-833e-5fda5805fe42
TQID: 'https://experienceleague.adobe.com/iigr3vwibRH-qRbWaTXszxTuJqgdFJG6QEC1T9Z487s'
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
  - id: beb7a3c1-66ab-4786-b879-7621375b3c40
    internal-label: Email marketing
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '440'
ht-degree: 17%
---
# Página espejo {#mirror-page}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar una versión en línea de su correo electrónico insertando el bloque personalizado Vínculo a página espejo y cómo Adobe Campaign controla la generación de páginas espejo para que los destinatarios puedan seguir viendo el mensaje cuando se produzcan problemas de procesamiento.

>[!ENDSHADEBOX]

La página espejo es una versión en línea de su correo electrónico. Añadir un vínculo a la página espejo es una buena práctica para el marketing por correo electrónico. Los usuarios pueden acceder a la página espejo de un correo electrónico, por ejemplo, si experimentan problemas de procesamiento o imágenes rotas al verlo en su bandeja de entrada. También se recomienda proporcionar una versión en línea por motivos de accesibilidad o para fomentar el uso compartido en medios sociales.

La página espejo generada por Adobe Campaign incluye todos los datos de personalización.

![Muestra de un vínculo reflejado en un correo electrónico](assets/mirror-page-link.png){width="600"}

## Añadir un vínculo a la página espejo {#link-to-mirror-page}

En Adobe Campaign, inserte un vínculo a la página espejo en el contenido del correo electrónico utilizando el **bloque de personalización** específico. El bloque de personalización integrado **Vínculo a página espejo** inserta el siguiente código en el contenido del correo electrónico: `<%@ include view='MirrorPage' %>`.

Para añadir un vínculo a una página espejo en el correo electrónico, siga estos pasos:

1. Select un elemento (texto o imagen) y haga clic en **[!UICONTROL Insertar vínculo]** desde la barra de herramientas contextual.

   ![Barra de herramientas contextual que muestra la opción Insertar vínculo](assets/message-tracking-mirror-page.png){zoomable="yes"}

1. Seleccione el icono **[!UICONTROL Añadir personalización]** para acceder al menú de personalización.

   ![Menú Personalization en Adobe Campaign](assets/message-tracking-mirror-page_2.png){zoomable="yes"}

1. En el menú **[!UICONTROL Fragmentos]**, seleccione **[!UICONTROL URL de página espejo]** y haga clic en **[!UICONTROL Agregar]**. [Aprenda a utilizar fragmentos de expresiones](../content/use-expression-fragments.md)

   ![Opción de URL de página espejo en el menú Fragmentos](assets/message-tracking-mirror-page_3.png){zoomable="yes"}

La página espejo se crea automáticamente.

Cuando se envía el correo electrónico, los destinatarios que hacen clic en el vínculo de la página espejo ven el contenido del correo electrónico en su explorador web predeterminado.

De manera predeterminada, el período de retención de una página espejo es de **60 días**. Después de este período, la página espejo ya no está disponible.

>[!CAUTION]
>
>* Los vínculos de la página espejo se generan automáticamente y no se pueden editar. Incluyen todos los datos personalizados cifrados necesarios para procesar el correo electrónico original. El uso de atributos personalizados con valores grandes puede generar direcciones URL de página espejo largas, lo que puede impedir que el vínculo funcione en exploradores web con una longitud de URL máxima.
>
>* En la prueba enviada a los perfiles de prueba, el vínculo a la página espejo no está activo. Solo está activo en los mensajes finales.

## Generación de páginas espejo {#mirror-page-generation}

De forma predeterminada, Adobe Campaign genera automáticamente la página espejo si el contenido del correo electrónico no está vacío y contiene un vínculo a la página espejo (también conocido como vínculo espejo).

Controle el modo de generación de la página espejo de correo electrónico mediante las opciones disponibles en las propiedades de entrega. [Más información](../advanced-settings/delivery-settings.md#mirror)