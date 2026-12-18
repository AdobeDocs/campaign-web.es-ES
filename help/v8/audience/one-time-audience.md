---
audience: end-user
title: Creación de una audiencia única para una entrega
description: Obtenga información sobre cómo crear una audiencia única para una entrega.
exl-id: 6f2da017-90d6-497d-bbbd-293775da00e9
TQID: 'https://experienceleague.adobe.com/96G-USwsSAOJUSeXTpgpCTgeCNfwgIBHorvcxvObcuw'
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
source-wordcount: '289'
ht-degree: 12%
---
# Crear un público único {#one-time}

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo consultar perfiles de base de datos con el modelador de consultas, confirmar la población resultante como su destino de entrega y, opcionalmente, definir un grupo de control para que pueda dirigir una entrega sin guardar una audiencia reutilizable.

>[!ENDSHADEBOX]

En esta sección se explica cómo crear una audiencia al crear una nueva entrega. En esta situación, los perfiles incluidos en la audiencia de envío se segmentan consultando la base de datos con el modelador de consultas. La audiencia resultante se utiliza una sola vez para este envío y no se guarda en la lista de audiencias.

Al definir el objetivo principal de una entrega, también puede:
* [Select tiene una audiencia existente](add-audience.md) de la lista **[!UICONTROL Audiencias]**.
* [Cargar una audiencia desde un archivo externo](file-audience.md) (solo para correos electrónicos).

Para crear una nueva audiencia única para una entrega, siga estos pasos:

1. En la sección **Público** del asistente de creación de envíos, haga clic en el botón **[!UICONTROL Seleccionar el público]**.

   [Captura de pantalla que muestra la sección Audiencia del asistente de creación de entregas con el botón Audiencia de Select resaltado](assets/segment-builder0.png){zoomable="yes"}

1. Select **Cree su propio** para abrir el modelador de consultas. El modelador de consultas permite definir la población objetivo filtrando los datos contenidos en la base de datos. [Aprenda a utilizar el modelador de consultas](../query/query-modeler-overview.md).

   [Captura de pantalla que muestra la interfaz del modelador de consultas](assets/query-modeler.png){zoomable="yes"}

1. Una vez que la consulta esté lista, haga clic en **Confirmar** para usar la audiencia resultante como destinatario principal de la entrega.

   También puede establecer un grupo de control para medir el impacto de sus campañas. El grupo de control no recibe el mensaje. Esto le permite comparar el comportamiento de la población que recibió el mensaje con el comportamiento de los contactos que no lo hicieron. [Más información](control-group.md).