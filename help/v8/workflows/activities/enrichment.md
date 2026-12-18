---
audience: end-user
title: Uso de la actividad de flujo de trabajo Enriquecimiento
description: Aprenda a utilizar la actividad de flujo de trabajo Enriquecimiento
exl-id: 02f30090-231f-4880-8cf7-77d57751e824
TQID: 'https://experienceleague.adobe.com/yYV7iC9u6wWwpJMEUUlwGRAPsuDiZkPvLD-cmw4IPf4'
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
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '2770'
ht-degree: 28%
---
# Enriquecimiento {#enrichment}

>[!CONTEXTUALHELP]
>id="acw_homepage_welcome_rn3"
>title="Enriquecimiento con base de datos externa"
>abstract="Ahora es posible enriquecer datos de una base de datos externa en la actividad Enriquecimiento o Generar público."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/release-notes/release-notes.html?lang=es" text="Consulte las notas de la versión"

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment"
>title="Actividad de enriquecimiento"
>abstract="La actividad de **enriquecimiento** permite mejorar los datos de destino con información adicional de la base de datos. Normalmente se utiliza en un flujo de trabajo después de actividades de segmentación."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a agregar una actividad de enriquecimiento, crear vínculos entre tablas de trabajo y registros de base de datos e incorporar campos de base de datos externos para poder mejorar las poblaciones de destino con información adicional para la segmentación y personalización.

>[!ENDSHADEBOX]

La actividad **Enriquecimiento** es una actividad de **Segmentación**. Mejora los datos de destino con información adicional de la base de datos. Normalmente se utiliza en un flujo de trabajo después de actividades de segmentación.

>[!NOTE]
>
>La actividad **Generar audiencia** (tipo de consulta) también admite **datos de enriquecimiento**. Ver [Más información](build-audience.md#build-audience-configuration).

Los datos de enriquecimiento pueden provenir de:

* **La misma tabla de trabajo** que la que se segmentó en el flujo de trabajo:
  * Dirija la actividad a un grupo de clientes y agregue el campo &quot;Fecha de nacimiento&quot; a la tabla de trabajo actual.

* **Otra tabla de trabajo**:
  * Dirija la actividad a un grupo de clientes y añada los campos &quot;Cantidad&quot; y &quot;Tipo de producto&quot; desde la tabla &quot;Compra&quot;.

* **Una base de datos externa**: agregue campos de una tabla almacenada en una base de datos externa. [Más información](#external-data).

Una vez añadidos los datos de enriquecimiento al flujo de trabajo, se pueden utilizar en actividades posteriores para segmentar a los clientes en grupos distintos según sus comportamientos, preferencias y necesidades. También se puede utilizar para crear mensajes de marketing personalizados y campañas que interesen a la audiencia objetivo.

Por ejemplo, puede añadir información relacionada con las compras de los clientes a la tabla de flujo de trabajo y utilizar estos datos para personalizar correos electrónicos con su última compra o con la cantidad gastada en estas compras.

## Añadir una actividad Enriquecimiento {#enrichment-configuration}

Siga estos pasos para configurar la actividad **Enriquecimiento**:

1. Añada actividades como **Generar público destinatario** y **Combinar**.
1. Añada una actividad **Enriquecimiento**
1. Si hay varias transiciones configuradas en el flujo de trabajo, utilice el campo **[!UICONTROL Conjunto principal]** para definir qué transición se debe utilizar como conjunto principal para el enriquecimiento.

## Adición de datos de enriquecimiento {#enrichment-add}

>[!CONTEXTUALHELP]
>id="acw_targetdata_personalization_enrichmentdata"
>title="Datos de enriquecimiento"
>abstract="Seleccione los datos que desee utilizar para enriquecer el flujo de trabajo. Puede seleccionar dos tipos de datos de enriquecimiento: un único atributo de enriquecimiento de la dimensión de destino o un vínculo de recopilación, que es un vínculo con una cardinalidad 1-N entre las tablas."

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_data"
>title="Actividad de enriquecimiento"
>abstract="Una vez añadidos los datos de enriquecimiento al flujo de trabajo, estos se pueden utilizar en las actividades añadidas para segmentar a los clientes en grupos distintos según sus comportamientos, preferencias y necesidades o para crear mensajes y campañas de marketing personalizados que resuenen con el público destinatario."

La sección **Datos de enriquecimiento** está disponible en las actividades **Enriquecimiento** y **Generar audiencia** (tipo de consulta). Permite mejorar los datos de destino con información adicional de la base de datos, como referencias de contratos o suscripciones a boletines informativos. Esos datos se almacenan con la audiencia en el flujo de trabajo **tabla de trabajo** y están disponibles para las actividades siguientes. Puede añadir atributos de enriquecimiento únicos, vínculos de colección o expresiones y acceder a las opciones avanzadas.

Haga clic en **Agregar datos de enriquecimiento** y seleccione el atributo que desee usar para el enriquecimiento. [Aprenda a seleccionar atributos y agregarlos a favoritos](../../get-started/attributes.md).

Puede seleccionar dos tipos de datos de enriquecimiento: un único atributo de enriquecimiento de la dimensión de destino o un vínculo de recopilación. Cada tipo se detalla en los ejemplos siguientes:

* [Atributo de enriquecimiento único](#single-attribute)
* [Vínculo de colección](#collection-link)

>[!NOTE]
>
>El **botón Editar expresión** de la pantalla de selección de atributos le permite generar expresiones avanzadas para seleccionar el atributo. [Aprenda a trabajar con el editor de expresiones](../../query/expression-editor.md).

![Captura de pantalla que muestra la pantalla de selección de datos enriquecidos](../assets/workflow-enrichment1.png)

Después de agregar al menos un atributo de enriquecimiento, haga clic en **[!UICONTROL Parámetros avanzados]** para configurar cómo se generan los datos de enriquecimiento, incluidos la agrupación, la deduplicación, la administración de claves principales y los datos de eventos entrantes. Estas opciones reflejan la consola del cliente y están pensadas para escenarios de flujo de trabajo avanzados.

![Captura de pantalla que muestra los parámetros avanzados de enriquecimiento](../assets/workflow-query-advanced-parameters.png)

>[!NOTE]
>
>Las opciones disponibles difieren entre las actividades **Generar audiencia** y **Enriquecimiento**.

Las siguientes opciones están disponibles para cada actividad:

+++ Actividad de creación de audiencia (tipo de consulta)

* **[!UICONTROL Conservar todos los datos adicionales del conjunto principal]**: conserva las columnas adicionales del conjunto de entrada principal en la transición de salida.
* **[!UICONTROL Agrupar datos por elemento de dimensión de destino]**: agrupa el resultado para que cada registro de destino aparezca solo una vez.
* **[!UICONTROL Quitar filas duplicadas (DISTINCT)]**: quita las filas duplicadas del conjunto de resultados.
* **[!UICONTROL Deshabilitar la adición automática de las claves principales de la dimensión de segmentación]**: Impide que la actividad agregue automáticamente las claves principales de la dimensión de segmentación al resultado.
* **[!UICONTROL Deshabilitar el filtrado automático de 0 registros de ID]**: Mantiene los registros cuyo valor de identificador es 0 en lugar de filtrarlos automáticamente.
* **[!UICONTROL Usar datos de evento de entrada]**: utiliza datos de la transición de entrada como entrada de trabajo de la actividad.

+++

+++ Actividad de enriquecimiento

* **[!UICONTROL Agrupar datos por elemento de dimensión de destino]**: agrupa el resultado para que cada registro de destino aparezca solo una vez.
* **[!UICONTROL Quitar filas duplicadas (DISTINCT)]**: quita las filas duplicadas del conjunto de resultados.
* **[!UICONTROL Deshabilitar el filtrado automático de 0 registros de ID]**: Mantiene los registros cuyo valor de identificador es 0 en lugar de filtrarlos automáticamente.
* **[!UICONTROL Agregar un identificador para cada línea del resultado]**: Agrega un identificador único a cada fila de salida.

+++

## Creación de vínculos entre tablas {#create-links}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_simplejoin"
>title="Definición de vínculo"
>abstract="Cree un vínculo entre los datos de la tabla de trabajo y la base de datos de Adobe Campaign. Por ejemplo, si carga datos desde un archivo que contiene el número de cuenta, el país y el correo electrónico de los destinatarios, debe crear un vínculo con la tabla del país para poder actualizar esta información en sus perfiles."

La sección **[!UICONTROL Link definition]** le permite crear un vínculo entre los datos de la tabla de trabajo y la base de datos de Adobe Campaign. Por ejemplo, si carga datos desde un archivo que contiene el número de cuenta, el país y el correo electrónico de los destinatarios, debe crear un vínculo con la tabla del país para poder actualizar esta información en sus perfiles.

Hay varios tipos de vínculos disponibles:

* **[!UICONTROL 1 vínculo simple de cardinalidad]**: Cada registro del conjunto principal está asociado con un registro de los datos vinculados y solo con uno.
* **[!UICONTROL 0 o 1 vínculo simple de cardinalidad]**: Cada registro del conjunto principal está asociado con 0 o 1 registro de los datos vinculados, pero no más de uno.
* **[!UICONTROL Vínculo de recopilación de cardinalidad N]**: Cada registro del conjunto principal está asociado con 0, 1 o más registros (N) de los datos vinculados.

Para crear un vínculo, siga estos pasos:

1. En la sección **[!UICONTROL Definición de vínculo]**, haga clic en el botón **[!UICONTROL Agregar vínculo]**.

   ![Captura de pantalla que muestra la sección de definición de vínculo](../assets/workflow-enrichment-link.png)

1. En la lista desplegable **Tipo de relación**, elija el tipo de vínculo que desea crear.

1. Identifique el objetivo al que desea vincular el conjunto principal:

   * Para vincular una tabla existente en la base de datos, elija **[!UICONTROL Esquema de base de datos]** y seleccione la tabla deseada del campo **[!UICONTROL Esquema de destino]**.
   * Para vincularse con datos de la transición de entrada, elija **Esquema temporal** y seleccione la transición cuyos datos desee utilizar.

1. Defina los criterios de reconciliación para hacer coincidir los datos del conjunto principal con el esquema vinculado. Hay dos tipos de uniones disponibles:

   * **Combinación simple**: Select usa un atributo específico para hacer coincidir los datos de los dos esquemas. Haga clic en **Agregar unión** y seleccione los atributos **Source** y **Destination** que se utilizarán como criterios de reconciliación.
   * **Unión avanzada**: cree una unión con condiciones avanzadas. Haga clic en **Agregar unión** y haga clic en el botón **Crear condición** para abrir el modelador de consultas.

Hay disponible un ejemplo de flujo de trabajo con vínculos en la sección [Ejemplos](#link-example).

## Enriquecimiento con datos de bases de datos externas {#external-data}

Las actividades **Enrichment** y **Build audience** (query type) permiten agregar campos de una tabla almacenada en una base de datos externa, mediante una cuenta externa de **[!UICONTROL Acceso de datos federado (FDA)]**. [Aprenda a configurar una cuenta externa](../../administration/create-external-account.md).

>[!NOTE]
>
>Solo hay disponible una unión simple para reconciliar campos de base de datos externos. Las condiciones de unión avanzadas no son compatibles con este tipo de enriquecimiento.

Para añadir campos de base de datos externos, siga estos pasos:

1. En la sección **[!UICONTROL Datos de enriquecimiento]** del panel de actividad, haga clic en **[!UICONTROL Agregar campo de base de datos externo]**.
1. Select utiliza la cuenta externa de FDA y, a continuación, busque o escriba el nombre de la tabla que desee utilizar.
1. Select las columnas que necesita y haga clic en **Agregar**.

   ![Captura de pantalla que muestra el botón de base de datos externa](../assets/workflow-enrichment8.png)

1. En la sección **[!UICONTROL Criterios de reconciliación]**, defina el atributo **[!UICONTROL Source]** y la columna externa **[!UICONTROL Destination]** para reconciliar los datos. Puede agregar varias uniones haciendo clic en **[!UICONTROL Agregar unión]**.

1. En el menú desplegable **[!UICONTROL Datos recopilados]**, elija cómo se recopilan las filas coincidentes:

   * **[!UICONTROL Recopilar todas las filas]**: recupera todas las filas coincidentes.
   * **[!UICONTROL Limitar el número de filas]**: recupera hasta un número de filas que usted defina. Activar **[!UICONTROL Habilitar ordenación]** para definir el orden usado para decidir qué filas se conservan.
   * **[!UICONTROL Una fila (experto)]**: optimiza la consulta suponiendo que una sola fila coincide. Si esta suposición no es correcta, el resultado puede ser erróneo (falta de datos o duplicados).
   * **[!UICONTROL Filas agregadas]**: utilice esta opción cuando las columnas recopiladas ya contengan valores agregados, como un recuento o un promedio.
   * **[!UICONTROL Combinar]**: combina las filas coincidentes en un solo resultado.

   >[!NOTE]
   >
   >Para las opciones **[!UICONTROL Limit the number of rows]** and **[!UICONTROL Merge]**, puede activar **[!UICONTROL Habilitar la ordenación]** para definir el orden utilizado para decidir qué filas se conservan o definir el orden de combinación.

1. Si lo desea, haga clic en **[!UICONTROL Crear filtro]** para filtrar los datos externos mediante el modelador de consultas. [Aprenda a trabajar con el modelador de consultas](../../query/query-modeler-overview.md).

   ![Captura de pantalla que muestra la configuración de base de datos externa](../assets/workflow-enrichment8.png)

Los campos añadidos se etiquetan con el nombre de la actividad y el nombre de la tabla.

## Reconciliación de datos {#reconciliation}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_reconciliation"
>title="Reconciliación"
>abstract="La actividad **Enriquecimiento** ahora se puede utilizar para reconciliar los datos del esquema de la base de datos de Campaign con los datos de otro esquema o con los datos procedentes de un esquema temporal como, por ejemplo, los datos cargados mediante una actividad Carga de archivo. Este tipo de vínculo define una reconciliación hacia un registro único. Adobe Campaign crea un vínculo a una tabla de destino añadiendo una clave externa en la tabla objetivo para almacenar una referencia al registro único."

La actividad **Enriquecimiento** ahora se puede utilizar para reconciliar los datos del esquema de la base de datos de Campaign con los datos de otro esquema o con los datos procedentes de un esquema temporal como, por ejemplo, los datos cargados mediante una actividad Carga de archivo. Este tipo de vínculo define una reconciliación hacia un registro único. Adobe Campaign crea un vínculo a una tabla de destino añadiendo una clave externa en la tabla objetivo para almacenar una referencia al registro único.

Por ejemplo, puede utilizar esta opción para reconciliar el país de un perfil, especificado en un archivo cargado, con uno de los países disponibles en la tabla dedicada de la base de datos de Campaign.

Siga los pasos para configurar una actividad **Enrichment** con un vínculo de reconciliación:

1. Haga clic en el botón **Agregar vínculo** en la sección **Reconciliación**.
1. Identifique los datos con los que desea crear un vínculo de reconciliación.

   * Para crear un vínculo de reconciliación con los datos de la base de datos de Campaign, seleccione **Database schema** y elija el esquema donde se almacena el destino.
   * Para crear un vínculo de reconciliación con datos procedentes de la transición de entrada, seleccione **Temporary schema** y elija la transición de flujo de trabajo en la que se almacenan los datos de destino.

1. Los campos **Etiqueta** y **Nombre** se rellenan automáticamente en función del esquema de destino seleccionado. Si es necesario, puede cambiar sus valores.

1. En la sección **Criterios de reconciliación**, especifique cómo desea reconciliar los datos de las tablas de origen y destino:

   * **Combinación simple**: concilie un campo específico de la tabla de origen con otro campo de la tabla de destino. Para ello, haga clic en el botón **Agregar unión** y especifique los campos **Source** y **Destino** que se utilizarán para la reconciliación.

     >[!NOTE]
     >
     >Puede usar uno o más criterios **Simple join**, en cuyo caso todos deben verificarse para que los datos puedan vincularse.

   * **Unión avanzada**: use el modelador de consultas para configurar los criterios de reconciliación. Para ello, haga clic en el botón **Crear condición** y defina los criterios de reconciliación creando su propia regla con las operaciones AND y OR.

El ejemplo siguiente muestra un flujo de trabajo configurado para crear un vínculo entre la tabla de destinatarios de la base de datos de Adobe Campaign y una tabla temporal que ha generado una actividad **Cargar archivo**. En este ejemplo, la actividad Enrichment concilia ambas tablas utilizando la dirección de correo electrónico como criterios de reconciliación.

![](../assets/enrichment-reconciliation.png)

## Añadir ofertas {#add-offers}

>[!CONTEXTUALHELP]
>id="acw_orchestration_enrichment_offer_proposition"
>title="Propuesta de oferta"
>abstract="La actividad Enriquecimiento le permite añadir ofertas para cada perfil."

La actividad **[!UICONTROL Enrichment]** le permite agregar ofertas para cada perfil.

Para ello, siga los pasos para configurar una actividad **[!UICONTROL Enrichment]** con una oferta:

1. En la actividad **[!UICONTROL Enrichment]**, en la sección **[!UICONTROL Propuesta de oferta]**, haga clic en el botón **[!UICONTROL Agregar oferta]**

   ![](../assets/enrichment-addoffer.png)

1. Tiene dos opciones para la selección de ofertas:

   * **[!UICONTROL Buscar la mejor oferta en la categoría]** : marque esta opción y especifique los parámetros de recurso del motor de oferta (espacio de ofertas, categoría o tema(s), fecha de contacto, número de ofertas que desea mantener). El motor calculará las mejores ofertas para agregar según estos parámetros. Se recomienda completar el campo Category o el campo Theme en vez de ambos al mismo tiempo.

     ![](../assets/enrichment-bestoffer.png)

   * **[!UICONTROL A predefined offer]**: marque esta opción y especifique un espacio de oferta, una oferta específica y una fecha de contacto para configurar directamente la oferta que desee añadir, sin recurrir al motor de oferta.

     ![](../assets/enrichment-predefinedoffer.png)

1. Después de seleccionar tu oferta, haz clic en el botón **[!UICONTROL Confirmar]**.

Ahora puede utilizar la oferta en la actividad envío.

### Uso de las ofertas de la actividad Enrichment

Dentro de un flujo de trabajo, si desea utilizar las ofertas que obtiene de una actividad de enriquecimiento en su envío, siga los pasos a continuación:

1. Abra la actividad envío y vaya en la edición de contenido. Haga clic en el botón **[!UICONTROL Configuración de ofertas]** y seleccione en la lista desplegable el **[!UICONTROL Espacio de ofertas]** correspondiente a su oferta.
Si desea ver solamente ofertas de la actividad de enriquecimiento, establezca el número de **[!UICONTROL Proposiciones]** en 0 y guarde las modificaciones.

   ![](../assets/offers-settings.png)

1. En el diseñador de correo electrónico, al agregar una personalización con ofertas, haga clic en el icono **[!UICONTROL Proposiciones]**, se mostrarán las ofertas que obtenga de la actividad **[!UICONTROL Enriquecimiento]**. Abra la oferta que desee elegir haciendo clic en ella.

   ![](../assets/offers-propositions.png)

   Vaya a **[!UICONTROL Funciones de procesamiento]** y elija **[!UICONTROL Procesamiento de HTML]** o **[!UICONTROL Procesamiento de texto]** según sus necesidades.

   ![](../assets/offers-rendering.png)

>[!NOTE]
>
>Si elige tener más de una oferta en la actividad **[!UICONTROL Enrichment]** en la opción **[!UICONTROL Number of offers to keep]**, todas las ofertas se mostrarán al hacer clic en el icono **[!UICONTROL Propositions]**.

## Ejemplos {#example}

### Atributo de enriquecimiento único {#single-attribute}

A continuación, simplemente añadimos un único atributo de enriquecimiento, por ejemplo, la fecha de nacimiento. Siga estos pasos:

1. Haga clic dentro del campo **Atributo**.
1. Seleccione un campo simple de la dimensión de segmentación, en nuestro ejemplo, la fecha de nacimiento.
1. Haga clic en **Confirmar**.

![](../assets/workflow-enrichment2.png)

### Vínculo de colección {#collection-link}

En este caso de uso más complejo, seleccionaremos un vínculo de colección, que es un vínculo con una cardinalidad 1-N entre tablas. Vamos a recuperar las tres últimas compras con un importe menor a 100 €. Para ello, debe definir lo siguiente:

* un atributo de enriquecimiento: el campo **Price**
* número de líneas que se van a recuperar: 3
* un filtro: filtre los artículos que superen los 100 €
* un orden: orden descendente en el campo **Fecha de orden**.

#### Añadir el atributo {#add-attribute}

Aquí es donde se selecciona el vínculo de colección que se utilizará como datos de enriquecimiento.

1. Haga clic dentro del campo **Atributo**.
1. Haga clic en **Mostrar atributos avanzados**.
1. Select eliminó el campo **Precio** de la tabla **Compras**.

<!-- ![](../assets/workflow-enrichment3.png) -->

#### Definir la configuración de la colección{#collection-settings}

A continuación, defina cómo se recopilan los datos y el número de registros que desea recuperar.

1. Seleccionar **Recopilar datos** en el menú desplegable **Seleccione cómo se recopilan los datos**.
1. Escriba &quot;3&quot; en el campo **Líneas a recuperar (Columnas a crear)**.

![](../assets/workflow-enrichment4bis.png)

Si desea, por ejemplo, obtener la cantidad promedio de compras para un cliente, seleccione **Datos acumulados** en su lugar y seleccione **Promedio** en el menú desplegable **Función de acumulado**.

Utilice los campos **Etiqueta** y **Alias** de su atributo para que sea más comprensible, como se muestra a continuación.

![](../assets/workflow-enrichment5bis.png)

#### Definición de los filtros{#collection-filters}

Aquí, definimos el valor máximo del atributo de enriquecimiento. Filtramos los elementos superiores a 100 $. [Aprenda a trabajar con el modelador de consultas](../../query/query-modeler-overview.md)

1. Haga clic en **Crear filtros**.
1. Agregue los dos filtros siguientes: **Price** existe Y **Price** es menor que 100. El primero filtra los valores NULOS, ya que aparecerían como el valor más alto.
1. Haga clic en **Confirmar**.

![](../assets/workflow-enrichment6bis.png)

#### Definición de la ordenación{#collection-sorting}

Ahora necesitamos aplicar la ordenación para recuperar las tres **últimas** compras.

1. Active la opción **Habilitar ordenación**.
1. Haga clic dentro del campo **Atributo**.
1. Seleccione el campo **Fecha del pedido**.
1. Haga clic en **Confirmar**.
1. Seleccione **Descendente** desde el menú desplegable **Ordenar**.

![](../assets/workflow-enrichment7bis.png)

### Enriquecimiento con datos vinculados {#link-example}

El ejemplo siguiente muestra un flujo de trabajo configurado para crear un vínculo entre dos transiciones. La primera transición identifica los datos de perfil mediante una actividad **Query**, mientras que la segunda transición incluye datos de compra almacenados en un archivo cargado mediante una actividad de archivo Load.

![](../assets/enrichment-uc-link.png)

* La primera actividad **Enrichment** vincula el conjunto principal (datos de la actividad **Query**) con el esquema de la actividad **Cargar archivo**. Esto nos permite hacer coincidir cada perfil objetivo por la consulta con los datos de compra correspondientes.

  ![](../assets/enrichment-uc-link-purchases.png)

* Se agrega una segunda actividad **Enrichment** para enriquecer los datos de la tabla de flujo de trabajo con los datos de compra procedentes de la actividad **Cargar archivo**. Esto nos permite utilizar esos datos en actividades adicionales, por ejemplo, para personalizar mensajes enviados a los clientes con información sobre su compra.

  ![](../assets/enrichment-uc-link-data.png)

