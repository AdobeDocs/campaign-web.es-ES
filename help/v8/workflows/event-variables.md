---
audience: end-user
title: Variables de eventos de flujo de trabajo
description: Descubra cómo aprovechar las variables de eventos en los flujos de trabajo.
exl-id: 526dc98f-391d-4f3f-a687-c980bf60b93b
TQID: 'https://experienceleague.adobe.com/jAIMH7uI-9k8Fij7eGITONONHDaVMReEOpyZU9X6we0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '403'
ht-degree: 10%
---
# Variables de eventos de flujo de trabajo {#event-variables}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a trabajar con objetos de scripts de flujo de trabajo y variables de eventos y, a continuación, utilícelos en el editor de expresiones para recuperar datos de actividades anteriores, generar condiciones o calcular nombres de archivo.

>[!ENDSHADEBOX]

Algunas actividades de flujo de trabajo permiten editar scripts en el editor de expresiones para realizar acciones específicas, como recuperar datos de actividades anteriores, crear condiciones o calcular nombres de archivo basados en variables de evento.

## ¿Qué son las variables de evento? {#scripting}

Los scripts ejecutados en el contexto de un flujo de trabajo tienen acceso a una serie de **objetos** globales adicionales, como el propio flujo de trabajo que se está ejecutando (`instance`), sus diversas tareas (`task`) o los eventos que activaron una tarea determinada (`event`).

Cada tipo de **objeto** está asociado con una categoría de **variables** que se pueden usar en el editor de expresiones al editar scripts en actividades como **[!UICONTROL JavaScript code]** o **[!UICONTROL Test]**.

* **Las variables de instancia** (`instance.vars.xxx`) son comparables a las variables globales. Las comparten todas las actividades.
* **Las variables de tarea** (`task.vars.xxx`) son comparables a las variables locales. Solo se utilizan en la tarea actual. Las actividades persistentes utilizan estas variables para conservar datos y, a veces, se utilizan para intercambiar datos entre las diferentes secuencias de comandos de la misma actividad.
* **Las variables de eventos** (`vars.xxx`) permiten el intercambio de datos entre las tareas básicas de un proceso de flujo de trabajo. La tarea que activó la tarea en curso transfiere estas variables. Después, se transfieren a las siguientes actividades. **Las variables de eventos** son las variables más utilizadas y deben utilizarse con preferencia sobre las variables de instancia.

>[!NOTE]
>
>Encontrará información adicional sobre scripts y los objetos y variables expuestos en Adobe Campaign en la documentación de Campaign v8 (consola de cliente) en [esta sección](https://experienceleague.adobe.com/es/docs/campaign/automation/workflows/advanced-management/javascript-scripts-and-templates).
>
>Tenga en cuenta que, aunque este recurso ofrece perspectivas valiosas, pueden existir discrepancias ya que se aplica específicamente a la consola del cliente en lugar de a la interfaz de usuario web de Campaign.

## Aproveche las variables de evento en el editor de expresiones {#expression-editor}

Las variables de evento predefinidas están disponibles para su uso en el panel lateral izquierdo del editor de expresiones. También puede crear otras nuevas inicializando una nueva variable en el código.

![Captura de pantalla que muestra variables de evento predefinidas en el panel lateral izquierdo del editor de expresiones](assets/event-variables.png)

Además de estas variables de evento, también puede usar el menú **[!UICONTROL Condiciones]** del panel izquierdo para generar condiciones y el menú **[!UICONTROL Agregar fecha actual]** para aplicar funciones relacionadas con el formato de fecha.