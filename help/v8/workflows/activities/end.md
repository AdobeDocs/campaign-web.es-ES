---
audience: end-user
title: Uso de la actividad End workflow
description: Descubra más información sobre cómo utilizar la actividad End workflow
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 45%
---
# Finalizar {#end}

>[!CONTEXTUALHELP]
>id="acw_orchestration_end"
>title="Actividad final"
>abstract="La actividad **Finalizar** le permite marcar de forma gráfica el final de un flujo de trabajo. Cuando haya más de una transición entrante disponible, utilice la sección **Conjuntos que unir** para seleccionar qué transiciones conectar a la actividad."

>[!CONTEXTUALHELP]
>id="acw_orchestration_end_sets"
>title="Conjuntos que unir"
>abstract="Compruebe las actividades anteriores que desea conectar como transiciones entrantes de la actividad de **Finalización**. Las actividades seleccionadas se conectan entonces a **Finalización**. Esta sección solo se muestra cuando hay más de una transición entrante disponible para conectar a la actividad."

>[!CONTEXTUALHELP]
>id="acw_orchestration_signal"
>title="Señal externa"
>abstract="marcador para la sección de señal externa en los parámetros de la actividad de finalización. Disponible solo para campañas orquestadas. NO ELIMINAR"

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a marcar el final de un flujo de trabajo con la actividad opcional Finalizar y utilice Conjuntos para unirse y conectar las actividades anteriores seleccionadas como transiciones entrantes, de modo que el lienzo muestre claramente dónde termina el proceso.

>[!ENDSHADEBOX]

La actividad **End** es una actividad **Flow control**. Permite marcar de forma gráfica el final de un flujo de trabajo. Esta actividad es opcional.

La actividad admite varias transiciones de entrada cuando hay más de una transición de entrada disponible.

En la sección **Conjuntos para unirse**, compruebe las actividades anteriores que desea conectar como transiciones entrantes de la actividad **End**. Las actividades seleccionadas se enlazan a continuación con **End** en el lienzo del flujo de trabajo.

![Proceso de configuración de anulación de duplicación del flujo de trabajo](../assets/workflow-end.png)
