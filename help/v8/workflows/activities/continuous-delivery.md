---
audience: end-user
title: Uso de una actividad de flujo de trabajo Entrega continua
description: Descubra más información sobre cómo utilizar la actividad del flujo de trabajo Entrega continua
exl-id: 659bddcb-280c-4623-8115-6f975515d1a2
TQID: 'https://experienceleague.adobe.com/uWGhvUmHdS0ixFI4d-uEPgpxSnZoOwNRMbn8aZfqA98'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '277'
ht-degree: 21%
---
# Envío continuo {#continuous-delivery}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar destinatarios a un único envío existente con Envío continuo y seleccione una plantilla de envío, de modo que el envío y los registros de seguimiento permanecen asociados a una instancia de envío para la creación de informes más sencilla.

>[!ENDSHADEBOX]

La actividad **Envío continuo** le permite agregar nuevos destinatarios a un envío existente. Este tipo de envío evita tener que crear uno nuevo cada vez, lo que resulta más eficaz para las alertas de bajo volumen o las notificaciones enviadas cuando es necesario.

Un envío continuo crea una sola instancia de envío. Todos los registros de envío (broadLog) y los registros de seguimiento hacen referencia a este envío, lo que simplifica la monitorización y la creación de informes.

## Configuración de la actividad Entrega continua {#configure}

1. Agregue una actividad **Envío continuo** a su lienzo de flujo de trabajo.

   ![Captura de pantalla que muestra la actividad de entrega continua](../assets/continuous-delivery.png){zoomable="yes"}

1. Escriba una **[!UICONTROL etiqueta]** personalizada para la actividad (opcional). De forma predeterminada, tiene la etiqueta &quot;Envío continuo&quot;.

1. Junto al campo **[!UICONTROL Plantilla]**, haga clic en el icono de búsqueda para seleccionar una plantilla de envío. Solo se pueden seleccionar plantillas (no envíos estándar). La plantilla define el canal de entrega, el contenido y la configuración.

1. En **[!UICONTROL Opciones de segmentación]**, elija cómo se define la población objetivo:

   * **[!UICONTROL Especificado por los eventos entrantes]**: el destino proviene de la transición entrante (de actividades de flujo ascendente como Generar audiencia o Consulta incremental). Esta es la opción más común.

   * **[!UICONTROL Especificado en la plantilla de envíos]**: el destino se define en la propia plantilla.

   * **[!UICONTROL Archivo especificado en el evento de entrada]**: el destino se proporciona a través de un archivo pasado a través del flujo de trabajo.

La actividad envío continuo genera automáticamente una transición saliente para continuar el flujo de trabajo.

## Temas relacionados {#related}

* [Acerca de las actividades de flujo de trabajo](about-activities.md)
* [Envío automatizado](automated-delivery.md)
* [Actividades de correo electrónico, SMS, push, correo directo](channels.md)
* [Plantillas de envíos](../../msg/delivery-template.md)
