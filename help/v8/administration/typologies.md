---
audience: end-user
title: Trabajo con reglas empresariales (tipologías)
description: Aprenda a trabajar con tipologías y reglas de tipología para controlar, filtrar y monitorizar la entrega de envíos.
exl-id: 54fdd03a-e49d-4f22-b6d4-6055c8922e58
TQID: 'https://experienceleague.adobe.com/LUgINZylWuInxi4LabDWk5-xp6wAv01gsNYT8dnNdx8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1533'
ht-degree: 28%
---
# Trabajo con reglas empresariales (tipologías) {#typologies}

>[!CONTEXTUALHELP]
>id="acw_business_rules"
>title="Tipologías y reglas de tipología"
>abstract="Las tipologías le permiten estandarizar las prácticas comerciales en todos los envíos. Una tipología es una colección de reglas de tipología que le permite controlar, filtrar y priorizar el envío de entregas. Los perfiles que coinciden con los criterios dentro de una regla de tipología quedan excluidos de los públicos de envío en la fase de preparación."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_type"
>title="Filtrado"
>abstract=" Hay dos tipos de reglas de tipología disponibles: las reglas de <br/><br/>**Control**, que garantizan la calidad y validez del mensaje antes del envío, como la visualización de caracteres, la longitud del SMS, el formato de la dirección o el acortamiento de la dirección URL. Las reglas de <br/><br/>**Filtrado**, que excluyen segmentos del público destinatario de acuerdo con criterios específicos, como la edad, la ubicación, el país o los números de teléfono."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar tipologías para agrupar reglas de negocio, crear tipologías y reglas de tipología y aplicarlas a mensajes, de modo que pueda controlar, filtrar y supervisar la entrega de envíos.

>[!ENDSHADEBOX]

## Acerca de las tipologías

Las tipologías le permiten estandarizar las prácticas comerciales en todos los envíos. Una **tipología** es una colección de **reglas de tipología** que le permiten controlar, filtrar y priorizar la entrega de envíos. Los perfiles que coinciden con los criterios dentro de una regla de tipología quedan excluidos de los públicos de envío en la fase de preparación.

Las tipologías garantizan que las entregas siempre contengan determinados elementos, como un vínculo de baja o una línea de asunto, o reglas de filtrado para excluir grupos de los destinatarios deseados, como suscriptores que se han dado de baja, competidores o clientes que no sean fieles.

Se puede acceder a las tipologías a través del menú **[!UICONTROL Administración]** > **[!UICONTROL Reglas de negocio]**. Desde esta pantalla, acceda a todas las tipologías y reglas de tipología existentes o cree otras nuevas basadas en sus necesidades.

![Lista de reglas de negocio en la interfaz](assets/business-rules-list.png)

>[!NOTE]
>
>La lista **[!UICONTROL Reglas de tipología]** muestra todas las reglas existentes creadas hasta el momento en la interfaz de usuario web o la consola de cliente. Sin embargo, solo se pueden crear las reglas **Control** y **Filtrado** en la interfaz de usuario web. Para crear otros tipos de reglas de tipología, como Reglas de presión o de capacidad, utilice la consola del cliente de Campaign v8. [Aprenda a crear reglas de tipología en la consola del cliente](https://experienceleague.adobe.com/es/docs/campaign/automation/campaign-optimization/campaign-typologies){target="_blank"}

Los pasos principales para aplicar tipologías a los mensajes son los siguientes:

1. [Crear una tipología](#typology).
1. [Crear reglas de tipología](#typology-rule).
1. [Reglas de tipología de referencia en la tipología](#add-rules).
1. [Aplicar la tipología a un mensaje](#message).

## Creación de una topología {#typology}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_properties"
>title="Propiedades de la tipología"
>abstract="Defina las propiedades de la tipología y expanda la sección **[!UICONTROL Opciones adicionales]** para acceder a la configuración avanzada. Utilice el campo **[!UICONTROL afinidad de IP]** para asociar afinidades de IP con tipologías. Esto le permite controlar mejor el tráfico SMTP de salida, definiendo qué direcciones IP específicas se pueden utilizar para cada afinidad."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_ip_affinity"
>title="Afinidad de IP"
>abstract="La administración de afinidades con direcciones IP permite un mejor control del tráfico SMTP de salida mediante la asociación de distintas direcciones IP con cada tipo de tráfico en función de la tipología de su acción de envío."

Para crear una tipología, siga estos pasos:

1. Vaya al menú **[!UICONTROL Reglas de negocio]** y, a continuación, seleccione la pestaña **[!UICONTROL Tipología]**.

1. Haga clic en el botón **[!UICONTROL Crear tipología]** e introduzca una **[!UICONTROL Etiqueta]** para la tipología.

1. Expanda la sección **[!UICONTROL Opciones adicionales]** para definir la configuración avanzada, como el nombre interno de la tipología, la carpeta de almacenamiento y la descripción.

   ![Interfaz de creación de tipologías](assets/business-rules-typology.png)

   >[!NOTE]
   >
   >El campo **[!UICONTROL afinidad de IP]** le permite asociar afinidades de IP con tipologías. Esto permite un mejor control del tráfico SMTP saliente mediante la definición de qué direcciones IP específicas se pueden utilizar para cada afinidad. Por ejemplo, puede utilizar una afinidad por país o subdominio. A continuación, puede crear una tipología por país y vincular cada afinidad a la tipología correspondiente.

1. Haga clic en **[!UICONTROL Crear]** para confirmar la creación de la tipología.

Se abren los detalles de tipología. Desde esta pantalla, haga referencia directamente a las reglas de tipología existentes o cree nuevas reglas de tipología para hacer referencia a más adelante:
* [Aprenda a crear una regla de tipología](#add-rules)
* [Obtenga información sobre cómo hacer referencia a reglas en una tipología](#add-rules)

## Creación de una regla de tipología {#typology-rule}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_properties"
>title="Propiedades de la regla de tipología"
>abstract="Defina las propiedades de la regla de tipología. Las reglas de **Control** verifican la calidad y validez del mensaje previo al envío, mientras que las reglas de **Filtrado** excluyen segmentos del público destinatario de acuerdo con criterios específicos.<br/><br/>También puede cambiar el orden de ejecución de la regla para administrar la secuencia en la que se ejecutarán las reglas de tipología cuando se ejecuten varias reglas del mismo tipo durante la misma fase de procesamiento de mensajes."

Hay dos tipos de reglas de tipología disponibles:

* **Control**: garantiza la calidad del mensaje y la validez antes del envío, como la visualización de caracteres, la longitud del SMS, el formato de la dirección o el acortamiento de la dirección URL. Estas reglas se crean mediante una interfaz de script para definir una lógica compleja para las comprobaciones y modificaciones de contenido.

* **Filtrado**: excluye segmentos de la audiencia de destino según criterios específicos, como edad, ubicación, país o números de teléfono. Estas reglas están vinculadas a una dimensión de segmentación.

>[!NOTE]
>
>Actualmente, solo se pueden crear reglas de tipología de **Control** y **Filtrado** desde la interfaz de usuario web. Para crear otros tipos de reglas, utilice la consola de cliente. [Aprenda a crear reglas de tipología en la consola del cliente](https://experienceleague.adobe.com/es/docs/campaign/automation/campaign-optimization/campaign-typologies){target="_blank"}

Para crear una regla de tipología, siga estos pasos:

1. Vaya al menú **[!UICONTROL Reglas de negocio]** y, a continuación, seleccione la pestaña **[!UICONTROL Reglas de tipología]**.

1. Haga clic en el botón **[!UICONTROL Crear regla de tipología]** y luego siga los pasos detallados a continuación.

   ![Crear regla de tipología](assets/business-rules-create-typo.png)

### Defina las principales propiedades de la regla {#properties}

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_filtering"
>title="Filtrado"
>abstract="Las reglas de **Filtrado** excluyen segmentos del público destinatario de acuerdo con criterios específicos: por ejemplo: edad, ubicación, país o números de teléfono. Seleccione la dimensión de segmentación de la regla de tipología y haga clic en el botón **[!UICONTROL Añadir reglas]** para acceder al modelador de consultas y generar la regla."

>[!CONTEXTUALHELP]
>id="acw_business_rules_typology_rules_code"
>title="Código"
>abstract="Las reglas de **Control** verifican la calidad y validez del mensaje previo al envío: por ejemplo: visualización de caracteres, longitud de SMS, formato de dirección o acortamiento de URL. Estas reglas se crean mediante el código de JavaScript."

Estas son las propiedades principales que se deben definir al crear una nueva regla de tipología:

>[!BEGINTABS]

>[!TAB Reglas de control]

1. Escriba una **[!UICONTROL Etiqueta]** para la regla.

   ![Crear regla de control](assets/business-rules-create-typo1.png)

1. La sección **[!UICONTROL Opciones adicionales]** le permite acceder a la configuración avanzada, como el nombre interno de la regla, el almacenamiento de carpetas y la descripción. También puede especificar cuándo se debe aplicar la regla y su nivel de alerta. Expanda las secciones siguientes para obtener más información.

   +++Fases

   Especifique en qué punto del ciclo de vida de la entrega se aplica la regla. Select el valor de la lista desplegable **[!UICONTROL Fase]**:

   * **[!UICONTROL Al principio del destino]**: Impida que el paso de personalización se ejecute en caso de errores.

   * **[!UICONTROL Después del direccionamiento]**: Select esta fase si necesita conocer el volumen del destino para aplicar la regla de control. Por ejemplo, la regla de control **[!UICONTROL Comprobar tamaño de prueba]** se aplica después de cada fase de segmentación. Esta regla evita la personalización de los mensajes si hay demasiados destinatarios de prueba.

   * **[!UICONTROL Al comienzo de la personalización]**: Select esta fase si el control afecta a la aprobación de la personalización de mensajes. La personalización del mensaje se lleva a cabo durante la fase de análisis.

   * **[!UICONTROL Al final del análisis]**: aplique comprobaciones que requieran una personalización completa del mensaje.

   +++

   +++Nivel

   Especifique el nivel de alerta para la regla:

   * **[!UICONTROL Error]**: Detenga la preparación del mensaje

   * **[!UICONTROL Advertencia]**: mostrar una advertencia en los registros de preparación

   * **[!UICONTROL Información]**: muestra información en los registros de preparación

   * **[!UICONTROL Detallado]**: muestra información en los registros del servidor

   +++

1. Para generar el contenido de la regla, haga clic en el botón **Editar código** e introduzca la lógica de la regla con JavaScript. En el ejemplo siguiente, se crea una regla para mostrar una advertencia en los registros si el destino está vacío.

   ![Editor de código de reglas de control](assets/business-rules-code.png)

1. Haga clic en **Crear**.


>[!TAB Reglas de filtrado]

1. Escriba una **[!UICONTROL Etiqueta]** para la regla.

   ![Crear regla de filtrado](assets/business-rules-create-typo2.png)

1. Expanda la sección **[!UICONTROL Opciones adicionales]** para obtener acceso a la configuración avanzada, como el nombre interno de la regla, el almacenamiento de carpetas y la descripción.

1. Para generar el contenido de la regla, seleccione la dimensión de segmentación y haga clic en el botón **[!UICONTROL Agregar reglas]** para definir los criterios de filtrado mediante el [generador de reglas](../query/query-modeler-overview.md).

   ![Modelador de consultas de reglas de filtrado](assets/business-rules-query.png)

1. Haga clic en **Crear**

>[!ENDTABS]

### Defina las propiedades adicionales de la regla {#add-properties}

Ahora, vamos a definir los parámetros adicionales. En esta pantalla, aún puede cambiar las propiedades principales definidas anteriormente.

![Crear regla de filtrado adicional](assets/business-rules-create-typo3.png)

1. Desactive la opción **[!UICONTROL Active]** si no desea que la regla esté activa inmediatamente después de su creación.

1. Defina el **[!UICONTROL orden de ejecución]** de la regla.

   De forma predeterminada, el orden de las reglas de tipología se establece en 50. Adapte este valor para administrar la secuencia en la que se ejecutarán las reglas de tipología cuando se ejecuten varias reglas del mismo tipo durante la misma fase de procesamiento de mensajes. Por ejemplo, una regla de filtrado con un orden de ejecución de 20 se ejecuta antes que una regla de filtrado con un orden de ejecución de 30.

1. Select creó un **[!UICONTROL canal]** para asociarlo a la regla.

La regla está lista para ser referenciada en una tipología para aplicarla a los mensajes.

## Reglas de tipología de referencia en una tipología {#add-rules}

Para hacer referencia a una o varias reglas en una tipología, siga estos pasos:

1. Vaya a la pestaña **[!UICONTROL Tipología]** y abra la tipología en la que desee hacer referencia a las reglas.

1. Select usa la pestaña **[!UICONTROL Reglas de tipología]** y haz clic en el botón **[!UICONTROL Agregar reglas)]**.

   ![Agregar interfaz de reglas de tipología](assets/business-rules-reference.png)

1. Select una o varias reglas de tipología para asociarlas a la tipología y confirmarlas.

   ![Guardar interfaz de reglas de tipología](assets/business-rules-typology-save.png)

1. Haga clic en **[!UICONTROL Save]**.

Ahora puede aplicar la tipología a los mensajes. Una vez finalizado, todas las reglas de tipología seleccionadas se ejecutarán para realizar las comprobaciones definidas.

## Aplicación de tipologías a mensajes {#message}

Para aplicar una tipología a un mensaje o a una plantilla de mensaje, seleccione la tipología en la configuración del mensaje. [Aprenda a configurar las opciones de envío](../advanced-settings/delivery-settings.md#typology)

![Aplicar tipología a la interfaz de mensajes](assets/business-rules-apply.png)

Una vez aplicadas, las reglas de tipología incluidas en ella se ejecutan para comprobar la validez de la entrega durante la preparación del mensaje. Los perfiles que coinciden con los criterios dentro de una regla de tipología se excluyen de las audiencias de envío.