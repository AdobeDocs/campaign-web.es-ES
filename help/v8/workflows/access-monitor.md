---
audience: end-user
title: Creación de flujos de trabajo con la web de Adobe Campaign
description: Aprenda a crear flujos de trabajo con la web de Adobe Campaign
exl-id: 2a9b7e52-2b8b-4293-9b4d-a228ba95bed3
TQID: 'https://experienceleague.adobe.com/Xb9IpNhdTmJ3Ho8r8-cWUhVioaSjvMTnFkfk5zexYOA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '398'
ht-degree: 15%
---
# Acceso y administración de flujos de trabajo {#access-monitor}

>[!CONTEXTUALHELP]
>id="acw_targeting_workflow_list"
>title="Flujos de trabajo"
>abstract="En esta pantalla, puede acceder a la lista completa de flujos de trabajo de la campaña e independientes, comprobar su estado actual, las fechas de última/siguiente ejecución y crear un nuevo flujo de trabajo. Vaya a la pestaña “Plantillas” para acceder a las plantillas de flujo de trabajo disponibles."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a examinar los flujos de trabajo independientes y de campaña desde el menú Flujos de trabajo, revisar sus estados de ejecución y abrir plantillas de flujo de trabajo desde la pestaña Plantillas para poder encontrar rápidamente lo que necesita.

>[!ENDSHADEBOX]

El menú **[!UICONTROL Flujos de trabajo]** proporciona acceso a la lista completa de flujos de trabajo. Esta lista incluye **flujos de trabajo independientes**, creados a partir de esta pantalla, y **flujos de trabajo de campaña**, creados dentro de una campaña.

![Pantalla de lista de flujos de trabajo que muestra flujos de trabajo independientes y de campaña](assets/workflow-list.png){zoomable="yes"}

Cada flujo de trabajo de la lista muestra información sobre su [estado actual](#status), la última vez que se ejecutó o modificó, y la siguiente fecha y hora de ejecución programada.

Personalice las columnas mostradas haciendo clic en el icono **[!UICONTROL Configurar columna para un diseño personalizado]** ubicado en la esquina superior derecha de la lista. Esto le permite agregar información adicional a la lista, como la última actividad con error para cada flujo de trabajo o la dimensión de segmentación aplicada.

Además, hay disponible una barra de búsqueda y filtros para simplificar la búsqueda dentro de la lista. Por ejemplo, filtre los flujos de trabajo para mostrar solo los que pertenecen a una campaña o los procesados durante un intervalo de fechas específico.

Para duplicar o eliminar un flujo de trabajo, haga clic en el botón de puntos suspensivos y luego seleccione **[!UICONTROL Duplicar]** o **[!UICONTROL Eliminar]**.

>[!NOTE]
>
>Puede duplicar un flujo de trabajo en curso, pero no puede eliminarlo.

## Estados de los flujos de trabajo {#status}

Los flujos de trabajo pueden tener varios estados:

* **[!UICONTROL Borrador]**: el flujo de trabajo se ha creado y guardado.
* **[!UICONTROL En curso]**: el flujo de trabajo se está ejecutando.
* **[!UICONTROL Finalizado]**: la ejecución del flujo de trabajo ha finalizado.
* **[!UICONTROL Pausado]**: el flujo de trabajo se ha pausado, ya sea de forma manual o automática después de encontrar un error. Si el flujo de trabajo se ha pausado debido a un error, ábralo y acceda a los registros y tareas para identificar el problema y resolverlo. [Obtenga información sobre cómo supervisar registros y tareas](start-monitor-workflows.md#logs-tasks)

Encontrará información detallada sobre cómo iniciar y supervisar la ejecución del flujo de trabajo en [esta página](start-monitor-workflows.md).

## Plantillas de flujo de trabajo {#templates}

La ficha **[!UICONTROL Plantillas]** enumera todas las plantillas de flujo de trabajo disponibles.

Las plantillas de flujo de trabajo contienen actividades preconfiguradas y configuraciones de propiedad generales que se pueden reutilizar para crear nuevos flujos de trabajo.

Cree plantillas de flujo de trabajo desde un flujo de trabajo existente o desde cero. [Aprenda a crear plantillas de flujo de trabajo](create-workflow.md#workflow-templates)