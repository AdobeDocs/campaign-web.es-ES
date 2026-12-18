---
audience: end-user
title: Introducción a las campañas
description: Obtenga información sobre cómo empezar con campañas en canales múltiples
exl-id: 690229e7-73e1-4cc1-b69a-f3e5d8de58af
TQID: 'https://experienceleague.adobe.com/NdMs2Mumy0egiadRyHl-WPswHGxcWhhnPH7glT6xstM'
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
source-wordcount: '1039'
ht-degree: 22%
---
# Acceso y administración de campañas {#manage-campaigns}

>[!CONTEXTUALHELP]
>id="acw_campaign_schedule"
>title="Programación de campañas"
>abstract="Establezca o modifique la programación de campañas."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a examinar y filtrar el inventario de campañas, a usar el panel de campañas y a eliminar, duplicar o reutilizar campañas a través de plantillas, de modo que pueda mantener sus campañas organizadas y configurar otras nuevas más rápido.

>[!ENDSHADEBOX]

Para acceder y administrar sus campañas, haga clic en el menú **[!UICONTROL Campañas]** en el panel de navegación izquierdo. Hay dos pestañas disponibles:

* La pestaña **Examinar** enumera todas las campañas existentes. Puede hacer clic en una campaña para abrir su panel de control o crear una nueva campaña haciendo clic en el botón **Crear campaña**. Consulte esta [sección](create-campaigns.md#create-campaigns).

* La pestaña **Plantillas** contiene todas las plantillas de campaña disponibles. Puede ver una plantilla existente o crear una nueva. [Más información](#manage-campaign-templates).

![Descripción: la pantalla de la lista de campañas que muestra las fichas Examinar y Plantillas, junto con las opciones para crear o ver campañas](assets/campaign-list.png)

## Inventario de campañas {#inventory}

La pestaña **[!UICONTROL Examinar]** proporciona información sobre el estado actual de las campañas, las fechas de inicio y finalización, la fecha de creación, la última vez que se modificaron, etc. Puede personalizar las columnas mostradas haciendo clic en el icono **Configurar columna para un diseño personalizado** ubicado en la esquina superior derecha de la lista. Esto le permite agregar o quitar columnas y reordenar la información en la lista de campañas.

### Buscar y filtrar el inventario {#search-and-filter}

Hay disponible una barra de búsqueda y filtros para facilitar la búsqueda dentro de la lista. [Más información](../get-started/user-interface.md#list-screens). Por ejemplo, puede filtrar la programación de su campaña. Abra el panel de filtro y utilice la sección **Fecha de inicio y de finalización**:

![Descripción: el panel de filtro muestra las opciones para filtrar campañas por fechas de inicio y finalización](assets/campaign-filter-on-dates.png)

### Vista de cronología {#timeline}

De manera predeterminada, la pantalla de la campaña muestra **Vista de lista** (inventario). Puede cambiar a la **vista Cronología** en cualquier momento mediante el conmutador de vista. Ambas vistas muestran las mismas campañas y comparten los mismos filtros y búsquedas: al cambiar filtros o buscar en una vista, la otra vista refleja la misma selección.

La vista Cronología le ayuda a visualizar y administrar sus campañas a lo largo del tiempo. Puede ver todas las campañas en un formato basado en el tiempo, lo que facilita la planificación, programación y coordinación de las actividades de marketing.

![](assets/timeline-view.png)

**Funcionamiento de la escala de tiempo:**

* La cronología muestra las campañas según sus fechas de inicio y finalización. Las campañas que abarcan varios días aparecen en las fechas relevantes.
* Puede navegar por semana, mes o día. Utilice el selector de fecha o los botones de flecha para moverse entre periodos. Use el botón **Hoy** para regresar rápidamente a la fecha actual.
* Al seleccionar una campaña, se abre un panel derecho con detalles de la campaña: estado, fechas de inicio y finalización, lista de flujos de trabajo y lista de envíos. Puede navegar a esos flujos de trabajo y envíos desde el panel.
* Las campañas en curso se priorizan en la pantalla cuando muchas campañas caen en la misma fecha.
* Cuando muchas campañas caen en un solo día (por ejemplo, en la vista de mes), un control **More** le permite expandir para ver el conjunto completo de ese día, o cambiar a la vista de semana o de día para obtener más detalles.

## Panel de control de campañas {#campaign-dashboard}

>[!CONTEXTUALHELP]
>id="acw_campaign_delivery_list"
>title="Lista de envíos en la campaña"
>abstract="La pestaña **Envíos** lista todos los envíos vinculados a la campaña actual. Haga clic en el nombre de un envío para editarlo. Utilice el botón Create envío para añadir uno nuevo para esta campaña."

>[!CONTEXTUALHELP]
>id="acw_campaign_workflow_list"
>title="Lista de flujos de trabajo de una campaña"
>abstract="La pestaña **Flujo de trabajo** enumera todos los flujos de trabajo vinculados a la campaña actual."

En la ficha **Examinar** de la lista de campañas, haga clic en el nombre de una campaña para mostrar sus detalles.

![Descripción: pantalla del panel de campañas que muestra el estado, la programación y las fichas de los flujos de trabajo y las entregas](assets/campaign-dashboard.png)

El estado y la programación de la campaña se muestran en la parte superior de la pantalla. Utilice el botón **Configuración** para actualizar las propiedades de la campaña, como la etiqueta, la carpeta y la descripción. También puede cambiar la programación de la campaña desde la pantalla de configuración. Obtenga más información acerca de la programación de campañas en [esta sección](create-campaigns.md#campaign-schedule).

Desde el panel de campañas, usa los botones **Registros** e **Informes** para monitorear tu campaña. Obtenga más información en esta [sección](create-campaigns.md#create-campaigns).

Para cada campaña, el panel muestra dos pestañas principales: Flujos de trabajo y Envíos.

* La pestaña **Flujos de trabajo** enumera todos los flujos de trabajo asociados con la campaña. Esta pestaña también le permite crear un nuevo flujo de trabajo dentro de la campaña. Consulte esta [sección](create-campaigns.md#create-campaigns).

* La ficha **Envíos** enumera todos los envíos creados en la campaña actual. También puede crear un nuevo envío dentro de la campaña. Consulte esta [sección](create-campaigns.md#create-campaigns).

>[!NOTE]
>
>La pestaña **Envíos** muestra todas las envíos vinculadas a la campaña. Sin embargo, los envíos creados en un flujo de trabajo no se pueden eliminar de allí. Para eliminar una entrega creada en el contexto de un flujo de trabajo, elimine la actividad de entrega del flujo de trabajo. [Más información](../msg/gs-messages.md#delivery-delete).

## Eliminación de una campaña {#campaign-delete}

Tiene dos formas de eliminar una campaña:

* En la lista de campañas, haga clic en el botón de puntos suspensivos y luego seleccione **Eliminar**.

  ![Descripción: la pantalla de la lista de campañas que muestra el botón de puntos suspensivos y la opción Eliminar](assets/delete-a-campaign-from-list.png)

* En la propia campaña, haga clic en el botón **Más** y luego seleccione **Eliminar**.

  ![Descripción: la pantalla del panel de campañas que muestra el botón Más y la opción Eliminar](assets/delete-a-campaign-from-dashboard.png)

## Duplicación de una campaña {#campaign-duplicate}

Tiene dos formas de duplicar una campaña:

* En la lista de campañas, haga clic en el botón de puntos suspensivos y luego seleccione **Duplicar**.

* En la propia campaña, haga clic en el botón **Más** y luego seleccione **Duplicar**.

En ambos casos, confirme la duplicación para crear la nueva campaña. La etiqueta de la campaña es **Copia de`<label of the initial campaign>`**. Vaya a la configuración de la campaña para actualizar esta etiqueta.

## Trabajo con plantillas de campaña {#manage-campaign-templates}

Las plantillas de campaña contienen ajustes preconfigurados que se pueden reutilizar para crear nuevas campañas. Hay disponible un conjunto de plantillas integradas para ayudarle a empezar. Puede crear y configurar las plantillas de campañas y luego crear campañas a partir de estas plantillas.

Una plantilla de campaña puede almacenar la siguiente información:

* La campaña **Configuración**
* La campaña **Programar**
* Plantillas de flujo de trabajo
* Plantillas de envíos

Para crear una plantilla de campaña, siga estos pasos:

1. Haga clic en el menú **[!UICONTROL Campañas]**, vaya a la pestaña **Plantillas** y, a continuación, haga clic en el botón **[!UICONTROL Crear plantilla]**.
1. Select la **plantilla** que se va a usar. Esto le permite basar la nueva plantilla en una plantilla creada anteriormente.
1. Proporcione una etiqueta para la plantilla.
1. Si es necesario, cambie las siguientes **opciones adicionales**: nombre interno, carpeta, usuario asignado, descripción y naturaleza.
1. Defina el **Horario** de su campaña. Aprenda a establecer la programación de su campaña en [esta sección](create-campaigns.md#campaign-schedule).
1. Haga clic en **Crear**.
1. Añada flujos de trabajo y plantillas de envío a la campaña.
