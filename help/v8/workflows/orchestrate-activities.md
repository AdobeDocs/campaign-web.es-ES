---
audience: end-user
title: Creación de flujos de trabajo con la web de Adobe Campaign
description: Aprenda a crear flujos de trabajo con la web de Adobe Campaign
exl-id: 0c8e2158-518c-4620-9971-00ed2eccdd4f
TQID: 'https://experienceleague.adobe.com/D9lkZe8AvBCas-wt-Fe6GLaAoBR-JJNfAHSrRrpkP-w'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1862'
ht-degree: 9%
---
# Organización de actividades {#orchestrate}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar y conectar actividades en el lienzo del flujo de trabajo visual, utilice la barra de herramientas para desplazarse por el diagrama y manipularlo, y guarde o descarte los cambios para mantener organizado el flujo de trabajo.

>[!ENDSHADEBOX]

Una vez que haya [creado un flujo de trabajo](create-workflow.md), ya sea desde el menú de flujo de trabajo o dentro de una campaña, puede empezar a organizar las diferentes tareas que realiza. Para ello, se proporciona un lienzo visual, que le permite construir un diagrama de flujo de trabajo. Dentro de este diagrama, puede añadir varias actividades y conectarlas en un orden secuencial. Las barras de desplazamiento horizontales y verticales se muestran alrededor del lienzo, lo que permite desplazarse por flujos de trabajo grandes arrastrando directamente al área que desea ver.

## Añadir actividades {#add}

En esta fase de la configuración, el diagrama se muestra con un icono de inicio que representa el principio del flujo de trabajo. Para agregar su primera actividad, haga clic en el botón **+** conectado al icono de inicio.

Aparecerá una lista de actividades que se pueden agregar al diagrama. Las actividades disponibles dependen de su posición en el diagrama de flujo de trabajo. Por ejemplo, al agregar la primera actividad, puede iniciar el flujo de trabajo segmentando una audiencia, dividiendo la ruta del flujo de trabajo o estableciendo una actividad **Wait** para retrasar la ejecución del flujo de trabajo. Después de una actividad **Generar audiencia**, puede refinar el segmento con actividades de segmentación, enviar una entrega a la audiencia con actividades de canal u organizar el proceso de flujo de trabajo con actividades de control de flujo.

![Icono de inicio de flujo de trabajo y opciones de actividad](assets/workflow-start.png){zoomable="yes"}

Una vez que se agrega una actividad al diagrama, aparece un panel derecho que le permite configurar la actividad recién agregada con ajustes específicos. Encontrará información detallada sobre cómo configurar cada actividad en [esta sección](activities/about-activities.md).

![Panel de configuración de actividades](assets/workflow-configure-activities.png){zoomable="yes"}

Repita este proceso para agregar tantas actividades como sea necesario, según las tareas que realice el flujo de trabajo. También puede insertar una nueva actividad entre dos actividades. Para ello, haga clic en el botón **+** en la transición entre las actividades, seleccione la actividad deseada y configúrela en el panel derecho.

Para quitar una actividad, selecciónela en el lienzo y haga clic en el icono **Eliminar** en las propiedades de la actividad. Consulte [Eliminar y desconectar actividades](#delete) para ver las opciones disponibles.

>[!TIP]
>
>Puede personalizar el nombre de las transiciones entre cada actividad. Para ello, seleccione la transición y cambie su etiqueta en el panel derecho.

## La barra de herramientas {#toolbar}

La barra de herramientas, situada en la esquina superior derecha del lienzo, proporciona opciones para manipular fácilmente las actividades y navegar en el lienzo.

* **Modo de selección múltiple**: utilice Select con varias actividades para eliminarlas todas a la vez o cópielas y péguelas. Consulte [esta sección](#copy).
* **Agregar rama**: haga clic en el botón **+** de la barra de herramientas para crear una rama de ejecución independiente en el lienzo. El resultado equivale a usar [Fork](activities/fork.md) para rutas paralelas, pero el diagrama es gráficamente más claro.
* **Rotar**: cambie el lienzo verticalmente.
* **Ajustar a pantalla**: adapta el nivel de zoom del lienzo a la pantalla.
* **Alejar** / **Acercar**: Aleja o en el lienzo.
* **Mostrar mapa**: abre una instantánea del lienzo que muestra tu ubicación.

![Opciones de la barra de herramientas para lienzo de flujo de trabajo](assets/workflow-toolbar.png){zoomable="yes"}{width="50%"}

## Guarde o descarte los cambios {#save-cancel}

Utilice el botón **[!UICONTROL Guardar]** de la parte superior de la pantalla para guardar los cambios realizados en el flujo de trabajo.

Tan pronto como realice un cambio, también estará disponible un botón **[!UICONTROL Cancelar]** junto a **[!UICONTROL Guardar]**. Haga clic en él para descartar todos los cambios no guardados y restaurar el flujo de trabajo a la última versión guardada. Dado que esta acción no se puede deshacer, se muestra un mensaje de confirmación antes de que se descarten los cambios.

## Administrar actividades {#manage}

Al agregar actividades, los botones de acción están disponibles en el panel de propiedades, lo que le permite realizar varias operaciones.

![Botones de acción de actividad](assets/activity-action.png){zoomable="yes"}

Se puede:

* **Eliminar** la actividad del lienzo. Consulte [esta sección](#delete-activity).
* **Deshabilitar/Habilitar** la actividad. Cuando se ejecuta el flujo de trabajo, las actividades desactivadas y las siguientes actividades en la misma ruta no se ejecutan y el flujo de trabajo se detiene.
* **Pausar/reanudar** la actividad. Cuando se ejecuta el flujo de trabajo, se detiene en la actividad pausada. La tarea correspondiente, así como todas las que la siguen en la misma ruta, no se ejecutan.
* **Copie** la actividad. Consulte [esta sección](#copy).
* **Mover** una actividad y todos sus nodos secundarios a otra transición. Consulte [esta sección](#move).
* Acceda a las **opciones de ejecución** de la actividad.
* Acceda a los **registros y tareas** de la actividad.

>[!NOTE]
>
>Una actividad deshabilitada no produce datos, por lo que no puede iniciar el flujo de trabajo si una actividad habilitada necesita estos datos, incluso con otras actividades intermedias. Para detener el flujo de trabajo en una actividad, pause la actividad en su lugar.

Varias actividades **Targeting**, como **Combine** o **Deduplication**, le permiten procesar la población restante e incluirla en una transición saliente adicional. Por ejemplo, si está usando una actividad **Split**, el complemento consiste en la población que no coincide con ninguno de los subconjuntos definidos anteriormente. Para usar esta capacidad, active la opción **Generar complemento**.

![Dividir actividad con opción de complemento](assets/workflow-split-complement.png)

## Mover o copiar actividades {#move-copy}

### Copiar y pegar actividades {#copy}

Puede copiar actividades de flujo de trabajo y pegarlas en cualquier flujo de trabajo. El flujo de trabajo de destino puede estar en una pestaña diferente del explorador.

Para copiar actividades, tiene dos opciones:

* Copie una actividad con el botón de acción.

  ![Copiar botón de una sola actividad](assets/workflow-copy.png){zoomable="yes"}{width="70%"}

* Copie varias actividades con el botón de la barra de herramientas.

  ![Botón Copiar varias actividades](assets/workflow-copy-2.png){zoomable="yes"}{width="70%"}

Para pegar las actividades copiadas, haga clic en el botón **+** de una transición y seleccione &quot;Pegar actividad X&quot;.

![Opción Pegar actividades copiadas](assets/workflow-copy-3.png){zoomable="yes"}{width="50%"}

### Mover actividades y sus nodos secundarios {#move}

Journey Optimizer le permite mover una actividad, junto con todo el contenido de sus nodos secundarios (incluidas todas las transiciones y actividades dentro de ella), al final de otra transición dentro del mismo flujo de trabajo.

Este proceso desconecta la actividad y todo lo que se encuentra en su transición saliente de la ubicación inicial, lo que la mueve a la nueva transición objetivo.

Para mover una actividad:

1. Select la actividad que desea mover.
1. En el panel de propiedades de la actividad, haga clic en el botón **Mover**.
1. Select selecciona la transición en la que desea colocar la actividad y su transición saliente y, a continuación, confirma.

![Mover actividad y nodos secundarios](assets/activity-move.png)

## Eliminar y desconectar actividades {#delete}

### Eliminar una actividad {#delete-activity}

Para eliminar una actividad, selecciónela en el lienzo y haga clic en el icono **Eliminar** en las propiedades de la actividad. Aparecerá un cuadro de diálogo de confirmación.

* Si la actividad no está conectada a ninguna otra, confirme que desea eliminarla.

  ![Eliminar actividad simple](assets/workflow-delete.png)

* Si la actividad está conectada a una o más actividades subsiguientes, elija cómo administrarlas:

  ![Eliminar actividad múltiple](assets/workflow-delete2.png)

  * **Eliminar todas las actividades subsiguientes**: quita la actividad y todas las actividades que la siguen en la misma ruta.
  * **Eliminar solo esta actividad**: quita solo la actividad seleccionada y vuelve a conectar la ruta de acceso restante. Esta opción solo está disponible cuando la actividad tiene una única sucesora.
  * **Eliminar y crear una nueva rama**: quita la actividad seleccionada pero mantiene sus actividades subsiguientes, moviéndolas a una rama nueva e independiente.

Haga clic en **Eliminar** para confirmar su elección o en **Cancelar** para cerrar el cuadro de diálogo sin eliminar nada.

### Desconexión de una transición {#disconnect-transition}

Puede desconectar dos actividades sin eliminar ninguna de ellas. Las actividades colocadas después de la transición desconectada no se eliminan: se mueven a una rama nueva e independiente del flujo de trabajo.

Esto le permite reorganizar un diagrama de flujo de trabajo, por ejemplo, para dejar temporalmente a un lado un grupo de actividades que desee conservar, sin tener que eliminarlas y volver a crearlas.

Puede hacerlo en una sola transición:

1. Select la transición que desea desconectar.

1. Haga clic en el icono **Desconectar** en las propiedades de transición.

   ![Desconectar icono en el panel de propiedades de transición](assets/workflow-transition.png)

   Este icono solo está disponible cuando la transición conduce a una actividad de flujo descendente. Aparecerá un cuadro de diálogo de confirmación.

1. Haga clic en **Desconectar** para confirmar o en **Cancelar** para cerrar el cuadro de diálogo sin desconectar nada.

   ![Desconectar el cuadro de diálogo de confirmación de transición](assets/workflow-transition2.png)

Si la actividad de origen tiene varias transiciones salientes (por ejemplo, una actividad **Split** con varias ramas de resultados o una actividad **Fork**), puede quitar cualquiera de ellas de forma individual del panel de propiedades de la actividad:

1. Select la actividad y luego busque la transición que desee eliminar en la sección **Segmento**.

1. Haga clic en el icono de papelera junto a esa transición. Aparecerá un cuadro de diálogo de confirmación.

   ![Icono de papelera junto a un resultado de segmento](assets/workflow-transition3.png)

1. Haga clic en **Quitar** para confirmar o en **Cancelar** para cerrar el cuadro de diálogo sin quitar nada.

   ![Quitar cuadro de diálogo de confirmación de transición](assets/workflow-transition4.png)

## Opciones de ejecución {#execution}

Todas las actividades permiten administrar sus opciones de ejecución. Select una actividad y haz clic en el botón **Opciones de ejecución**. Esto permite definir el modo de ejecución y el comportamiento de la actividad en caso de errores.

![Panel de opciones de ejecución](assets/workflow-execution-options.png){zoomable="yes"}{width="70%"}

### Propiedades {#properties}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_properties"
>title="Propiedades de actividad"
>abstract="Esta sección permite configurar los ajustes de ejecución de una actividad, incluida la acción que se va a realizar, la duración máxima, la zona horaria, la afinidad del equipo y el comportamiento asincrónico."

El campo **Execution** le permite definir la acción que debe realizarse cuando se inicia la tarea.

El campo **Duración máxima de la ejecución** le permite especificar una duración como &quot;30 segundos&quot; o &quot;1 hora&quot;. Si la actividad no termina después de la duración especificada, se activa una alerta. Esto no afecta al funcionamiento del flujo de trabajo.

El campo **Zona horaria** le permite seleccionar la zona horaria de la actividad. Adobe Campaign administra las diferencias horarias entre varios países en la misma instancia. La configuración aplicada se configura cuando se crea la instancia.

El campo **Afinidad** le permite forzar la ejecución de un flujo de trabajo o una actividad de flujo de trabajo en un equipo concreto. Para ello, especifique una o varias afinidades para el flujo de trabajo o actividad en cuestión.

El campo **Comportamiento** le permite definir el procedimiento a seguir si se utilizan tareas asincrónicas.

### Administración de errores {#execution-options}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_error"
>title="Secuencia de comandos de inicialización"
>abstract="Esta sección permite definir qué sucede si falla una actividad. Puede elegir acciones como detener el flujo de trabajo, pasar a la siguiente actividad o activar un proceso de gestión de errores personalizado."

El campo **En caso de error** le permite especificar la acción que debe realizarse si la actividad encuentra un error. Consulte esta [sección](workflow-settings.md#error-settings).

### Secuencia de comandos de inicialización {#initialization-options}

>[!CONTEXTUALHELP]
>id="acw_workflow_activity_execution_options_initialization"
>title="Secuencia de comandos de inicialización"
>abstract="Esta sección permite añadir JavaScript que se ejecuta cuando se inicia la actividad. Utilícela para inicializar variables, establecer parámetros o preparar datos específicos para la ejecución de esa actividad."

El **script de inicialización** le permite inicializar variables o modificar propiedades de actividad. Haga clic en el botón **Editar código** y escriba el fragmento de código que desea ejecutar. Se llama al script cuando se ejecuta la actividad. Consulte la sección relacionada con [variables de eventos](../workflows/event-variables.md).

## Ejemplo {#example}

Este es un ejemplo de flujo de trabajo diseñado para enviar un correo electrónico a todos los clientes (que no sean clientes de VIP) con un correo electrónico que estén interesados en las máquinas de café.

![Diagrama de ejemplo del flujo de trabajo](assets/workflow-example.png){zoomable="yes"}

Para lograrlo, se han agregado las siguientes actividades:

* Una actividad **[!UICONTROL Fork]** que divide el flujo de trabajo en tres rutas (una para cada conjunto de clientes),
* **[!UICONTROL Cree audiencias]** para segmentar los tres grupos de clientes:
  * Clientes con un correo electrónico,
  * Clientes que pertenecen a la audiencia preexistente &quot;Interesados en las máquinas de café&quot;,
  * Clientes que pertenecen a la audiencia preexistente &quot;VIP para recompensar&quot;.
* Una actividad **[!UICONTROL Combine]** que agrupa a clientes con un mensaje de correo electrónico y a aquellos interesados en las máquinas de café,
* Una actividad **[!UICONTROL Combine]** que excluye clientes de VIP,
* Una actividad **[!UICONTROL Email delivery]** que envía un mensaje de correo electrónico a los clientes resultantes.

Una vez completado el flujo de trabajo, agregue una actividad **[!UICONTROL End]** al final del diagrama. Esta actividad marca visualmente el final de un flujo de trabajo y no tiene ningún impacto funcional.

Después de diseñar correctamente el diagrama de flujo de trabajo, ejecute el flujo de trabajo y realice un seguimiento del progreso de sus distintas tareas. [Obtenga información sobre cómo iniciar un flujo de trabajo y supervisar su ejecución](start-monitor-workflows.md).