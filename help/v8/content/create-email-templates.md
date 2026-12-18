---
audience: end-user
product: campaign
title: Trabajo con plantillas de contenido
description: Aprenda a crear plantillas para reutilizar contenido en correos electrónicos de Adobe Campaign
feature: Templates
topic: Content Management
role: User
level: Beginner
exl-id: 23818080-d7c6-4829-8117-d6b359bd76dd
TQID: 'https://experienceleague.adobe.com/8zjQ-TTwlVzbVq-GJb7ffoYKzC88j1xkJCowan9l5QA'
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
  - id: baf8e746-117b-5e73-b179-0a83edc0295f
    internal-label: Templates
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1133'
ht-degree: 14%
---
# Trabajo con plantillas de contenido {#content-templates}

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_menu"
>title="Plantillas de contenido"
>abstract="Para lograr un proceso de diseño acelerado y mejorado, puede crear plantillas de envío independientes con el fin de reutilizar fácilmente el contenido personalizado en Adobe Campaign. Estas plantillas de contenido se pueden diseñar desde cero, en función de las plantillas integradas o personalizadas, crear a partir de un contenido existente o importar al editor de plantillas de contenido."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a acceder a las plantillas de contenido, crearlas desde cero o a partir del contenido de correo electrónico existente y modificarlas, eliminarlas o duplicarlas para que los usuarios de marketing puedan reutilizar y adaptar sus diseños dentro de sus propios correos electrónicos.

>[!ENDSHADEBOX]

Para un proceso de diseño acelerado y mejorado, puede crear plantillas independientes para reutilizar fácilmente el contenido personalizado en [!DNL Adobe Campaign]. Estas plantillas de contenido se pueden diseñar desde cero, en función de plantillas integradas o personalizadas, a partir de contenido existente o importadas en el editor de plantillas de contenido.

Esta funcionalidad permite a los usuarios orientados a contenido trabajar en plantillas independientes, de modo que los usuarios de marketing pueden reutilizarlas y adaptarlas dentro de sus propias campañas de correo electrónico.

>[!NOTE]
>
>Actualmente, solo se admiten las plantillas de contenido **email**.

## Plantillas de contenido de acceso {#access-templates}

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_edition"
>title="Edite el contenido de la plantilla"
>abstract="Haga clic en el botón **Editar contenido** para actualizar el contenido con el Diseñador de correo electrónico."

Para acceder a la lista de plantillas de contenido, vaya al menú **[!UICONTROL Administración de contenido]** > **[!UICONTROL Plantillas de contenido]** desde el carril izquierdo.

![Panel de lista de plantillas de contenido que muestra las plantillas disponibles](assets/content-template-list.png){zoomable="yes"}

Este panel muestra todas las plantillas de contenido disponibles en forma de lista. Puede filtrar una [carpeta](../get-started/permissions.md#folders) específica mediante la lista desplegable o agregar reglas mediante [modelador de consultas](../query/query-modeler-overview.md).

![Filtros de lista de plantillas de contenido para carpetas y reglas](assets/content-template-list-filters.png){zoomable="yes"}

Desde la lista, puede editar, duplicar o eliminar plantillas de contenido existentes. Utilice el botón de la sección superior para crear una plantilla de contenido.

### Plantilla de contenido en modo de solo lectura {#template-readonly}

Los derechos de acceso se pueden aplicar a las plantillas de contenido.

Si no tiene permisos de edición para una plantilla de contenido determinada, esta se mostrará en **modo de solo lectura**. En este caso, el botón **[!UICONTROL Editar contenido]** se reemplaza con el botón **[!UICONTROL Ver contenido]**, lo que le permite ver la plantilla sin realizar ningún cambio.

![Modo de solo lectura para plantillas de contenido](assets/template-readonly.png){zoomable="yes"}

Como se muestra a continuación, todos los iconos de funciones están desactivados, lo que limita la interacción únicamente a la visualización.

![Vista de solo lectura de las plantillas de contenido](assets/template-readonly-view.png){zoomable="yes"}

## Crear plantillas de contenido {#create-content-templates}

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_design"
>title="Diseño de plantilla de contenido"
>abstract="Diseñe la plantilla de contenido del correo electrónico."

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_selection"
>title="Selección de plantilla de contenido"
>abstract="Seleccione la plantilla de contenido de correo electrónico."

Las plantillas de contenido se pueden crear [guardando un correo electrónico existente como plantilla](#save-as-template) o desde la lista de plantillas de correo electrónico, a través del botón **Crear plantilla de contenido**, [como se detalla a continuación](#create-template-from-scratch).

Una vez guardado, puede usar esta plantilla al generar cualquier [correo electrónico](../email/create-email.md) dentro de [!DNL Adobe Campaign]. [Descubra cómo](use-email-templates.md)

>[!NOTE]
>
>* Los cambios realizados en las plantillas de contenido no se propagan a los correos electrónicos.
>
>* Del mismo modo, cuando las plantillas se utilizan en un mensaje de correo electrónico, las ediciones que realice en el contenido del correo electrónico no afectarán a la plantilla de contenido utilizada anteriormente.

### Creación de una nueva plantilla de contenido {#create-template-from-scratch}

>[!CONTEXTUALHELP]
>id="acw_contenttemplate_properties"
>title="Defina las propiedades de la plantilla"
>abstract="Defina las propiedades de la plantilla de contenido de correo electrónico para poder recuperarla fácilmente cuando sea necesario."

Para crear una nueva plantilla de contenido desde el panel de plantillas de contenido, siga estos pasos:

1. Vaya a la lista de plantillas de contenido desde el carril izquierdo de **[!UICONTROL Administración de contenido]** > **[!UICONTROL Plantillas de contenido]**.

1. Select **[!UICONTROL Crear plantilla]**.

   ![Botón Crear plantilla de contenido en el panel](assets/content-template-create.png){zoomable="yes"}

1. Introduzca la etiqueta de plantilla y las propiedades. Puede seleccionar la carpeta en la que desea almacenar la plantilla. De manera predeterminada, las plantillas de contenido se almacenan en una carpeta específica de la jerarquía de Adobe Campaign: **[!UICONTROL Explorer]** > **[!UICONTROL Resources]** > **[!UICONTROL Templates]** > **[!UICONTROL Content templates]**. Más información sobre las carpetas de [esta página](../get-started/permissions.md#folders)

   ![Pantalla de detalles de plantilla para etiquetas y propiedades](assets/content-template-details.png){zoomable="yes"}

1. Haga clic en **[!UICONTROL Crear]** y elija cómo desea diseñar la plantilla a partir de las distintas opciones:

   * [Diseñe su contenido desde cero](../email/create-email-content.md) a través de la interfaz de Designer de correo electrónico.
   * [Codifique o copie y pegue HTML sin procesar](../email/code-content.md) directamente en el Designer de correo electrónico.
   * [Importación de contenido de HTML existente](../email/existing-content.md) desde un archivo o una carpeta .zip.
   * Utilice contenido existente de una lista de plantillas integradas o personalizadas. Los pasos para usar una plantilla de contenido en un correo electrónico se describen en [esta sección](use-email-templates.md).

   ![Opciones de Designer de correo electrónico para crear plantillas](assets/email_designer-templates.png){zoomable="yes"}

1. Se muestra el Designer de correo electrónico. Edite el contenido según sea necesario, del mismo modo que lo haría para cualquier correo electrónico, según la opción seleccionada. Aprenda a usar el Designer de correo electrónico en [esta sección](../email/get-started-email-designer.md).

   <!--You can test your content if needed. [Learn how](#test-template)-->

1. Una vez que la plantilla esté lista, haz clic en **[!UICONTROL Guardar]**.

   Si es necesario, haga clic en la flecha situada junto al nombre de la plantilla para volver a la pantalla **[!UICONTROL Detalles]** y editar la plantilla.

   ![Guardar y volver a la pantalla de detalles](assets/content-template-save-back.png){zoomable="yes"}

La plantilla está disponible en la lista **[!UICONTROL Plantillas de contenido]**. [Más información](#access-templates)

Ahora puede utilizar esta plantilla para crear contenido nuevo. Está disponible en la pestaña **[!UICONTROL Plantillas guardadas]** del Designer de correo electrónico. [Descubra cómo](use-email-templates.md)

### Guardar contenido de correo electrónico como plantilla {#save-as-template}

Una vez que [diseñe un correo electrónico](../email/create-email-content.md), puede guardar este contenido como una plantilla para reutilizarla en el futuro. Las plantillas guardadas están disponibles para todos los usuarios de su entorno de Adobe Campaign.

Para guardar un contenido de correo electrónico como plantilla, siga los pasos a continuación:

1. En el diseñador de correo electrónico, haga clic en el botón **[!UICONTROL Más]** en la parte superior derecha de la pantalla.

1. Select **[!UICONTROL Guardar como plantilla de contenido]** del menú desplegable.

   ![Guardar como opción de plantilla de contenido en el diseñador de correo electrónico](assets/email_designer-save-template.png){zoomable="yes"}

1. Introduzca un nombre para esta plantilla y guárdela.

   ![Escriba el nombre de la plantilla guardada](assets/email_designer-template-name.png){zoomable="yes"}

La plantilla se guardará y se mostrará en la lista **[!UICONTROL Plantillas de contenido]**. Se convierte en una plantilla de contenido independiente a la que se puede acceder, editar y eliminar como cualquier otro elemento de la lista. [Más información](#access-manage-templates)

Ahora puede utilizar esta plantilla para crear contenido nuevo. Está disponible en la pestaña **[!UICONTROL Plantillas guardadas]** del Designer de correo electrónico. [Descubra cómo](use-email-templates.md)

![Plantilla guardada en el correo electrónico Designer](assets/email_designer-saved-template.png){zoomable="yes"}

>[!NOTE]
>
>Los cambios realizados en esa nueva plantilla no se propagan al correo electrónico del que procede. Del mismo modo, cuando el contenido original se edita dentro de ese correo electrónico, la nueva plantilla no se modifica.

<!--

Test your content template {#test-template}

You can test the rendering of any email content template, whether created from scratch or from an email. To do so, follow the steps below.

1. Access the content template list.

1. Click **[!UICONTROL Edit content]** from the **[!UICONTROL Template properties]**.

1. Click **[!UICONTROL Simulate Content]** and select a test profile to check your email rendering. You can choose the desktop or mobile view.

1. You can send a proof to test your content and have it approved by some internal users before using it. To do so, click the **[!UICONTROL Send proof]** button and follow the steps described in .

-->

## Modificación de una plantilla de contenido {#modify-delete}

Para actualizar una plantilla de contenido existente, siga estos pasos:

1. En la lista de plantillas de contenido, haga clic en la etiqueta de la plantilla para modificarla.

1. Haz clic en el botón **[!UICONTROL Editar contenido]** para actualizar el contenido con el [Designer de correo electrónico](../email/get-started-email-designer.md).

![Editar opción de plantilla de contenido](assets/content-template-edition.png){zoomable="yes"}

>[!NOTE]
>
>Los cambios realizados en las plantillas de contenido no se propagan a los correos electrónicos que utilizan esta plantilla de contenido.

## Eliminación de una plantilla de contenido {#content-delete}

Existen dos formas de eliminar una plantilla de contenido:

* En la lista de plantillas de contenido, haga clic en el botón de puntos suspensivos y, a continuación, seleccione **Eliminar**.

  ![Eliminar una plantilla de contenido del tablero](assets/content-template-list-delete.png){zoomable="yes"}

* En la propia plantilla de contenido, haga clic en el botón **Más** y, a continuación, seleccione **Eliminar**.

>[!NOTE]
>
>La eliminación de una plantilla de contenido no afecta a los envíos creados con esta plantilla.

## Duplicación de una plantilla de contenido {#content-duplicate}

Existen dos formas de duplicar una plantilla de contenido:

* En la lista de plantillas de contenido, haga clic en el botón de puntos suspensivos y, a continuación, seleccione **Duplicar**.

* En la propia plantilla de contenido, haga clic en el botón **Más** y, a continuación, seleccione **Duplicar**.

En ambos casos, confirme la duplicación para crear la nueva plantilla de contenido. La etiqueta de la nueva plantilla de contenido es **Copia de`<label of the initial campaign>`**. Vaya a la configuración de la plantilla para actualizar esta etiqueta.