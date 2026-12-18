---
audience: end-user
title: Uso de la actividad de flujo de trabajo Combinar
description: Aprenda a utilizar la actividad de flujo de trabajo Combinar
exl-id: 7e821678-e6a2-4613-b05e-6ccbe4df41c3
TQID: 'https://experienceleague.adobe.com/LukQ8xEhGq19UKsoh0iYBkNUJUOKZM6cx0c8zXpmBn0'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '984'
ht-degree: 66%
---
# Combinar {#combine}

>[!CONTEXTUALHELP]
>id="acw_orchestration_combine"
>title="Actividad de combinación"
>abstract="La actividad **Combinar** permite realizar la segmentación de la población entrante. Por lo tanto, puede combinar varias poblaciones, excluir parte de ellas o solo mantener datos comunes para varios destinatarios."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar la actividad Combinar para poblaciones entrantes, elija operaciones de Unión, Intersección o Exclusión y aplique ejemplos de combinación de grupos de destino para que pueda refinar a quién llega el flujo de trabajo.

>[!ENDSHADEBOX]

La actividad **Combinar** es una actividad **Segmentación**. Esta actividad le permite realizar la segmentación de la población entrante. Por lo tanto, puede combinar varias poblaciones, excluir parte de ellas o solo mantener datos comunes para varios destinatarios. Estos son los tipos de segmentación disponibles:

<!--
The **Combine** activity can be placed after any other activity, but not at the beginning of the workflow. Any activity can be placed after the **Combine**.
-->

* La **Unión** reagrupa el resultado de varias actividades en un solo destinatario.
* La **Intersección** solo mantiene los elementos comunes a las diferentes poblaciones entrantes de la actividad.
* La **Exclusión** excluye los elementos de una población según determinados criterios.

## Configuración de la actividad de combinación {#combine-configuration}

>[!CONTEXTUALHELP]
>id="acw_orchestration_intersection_merging_options"
>title="Opciones de combinación de intersección"
>abstract="La intersección solo mantiene los elementos comunes a las diferentes poblaciones de entrada en la actividad. En la sección Conjuntos que unir, compruebe todas las actividades anteriores que desee unir."

>[!CONTEXTUALHELP]
>id="acw_orchestration_exclusion_merging_options"
>title="Opciones de combinación de exclusión"
>abstract="La exclusión excluye los elementos de una población según determinados criterios. En la sección Conjuntos que unir, compruebe todas las actividades anteriores que desee unir."

>[!CONTEXTUALHELP]
>id="acw_orchestration_combine_options"
>title="Selección del tipo de segmentación"
>abstract="Seleccione cómo combinar públicos. La **Unión** reagrupa el resultado de varias actividades en un solo destinatario. La **Intersección** solo mantiene los elementos comunes a las diferentes poblaciones entrantes de la actividad. La **Exclusión** excluye los elementos de una población según determinados criterios."

Siga estos pasos comunes para configurar la actividad **Combine**:

![](../assets/workflow-combine.png)

1. Agregue varias actividades, como **Generar audiencia**, para formar al menos dos ramas de ejecución diferentes.
1. Añada una actividad **Combinar** a cualquiera de las ramas anteriores.
1. Select usa el tipo de segmentación: [union](#union), [intersection](#intersection) o [exclusion](#exclusion).
1. Haga clic en **Continuar**.
1. En la sección **Conjuntos para unirse**, compruebe todas las actividades anteriores a las que desee unirse.

## Unión {#combine-union}

>[!CONTEXTUALHELP]
>id="acw_orchestration_combine_reconciliation"
>title="Opciones de reconciliación"
>abstract="Seleccione el **Tipo de reconciliación** para definir cómo gestionar duplicados. De manera predeterminada, la opción **Claves** está activada, lo que significa que la actividad solo mantiene un elemento cuando los elementos de las diferentes transiciones de entrada tienen la misma clave. Utilice la opción **Una selección de columnas** para definir la lista de columnas a las que desea aplicar la reconciliación de datos."

En la actividad **Combinar**, configure una **Unión** seleccionando el **tipo de reconciliación** para definir cómo se gestionan los duplicados:

* **Solo claves**: Este es el modo predeterminado. La actividad mantiene solo un elemento cuando los elementos de las diferentes transiciones de entrada tienen la misma clave. Puede usar esta opción solo si las poblaciones entrantes son homogéneas.
* **Una selección de columnas**: Select utiliza esta opción para definir la lista de columnas a las que se aplica la reconciliación de datos. En primer lugar, seleccione el conjunto principal (los datos de origen) y, a continuación, las columnas que se utilizarán para la unión.

## Intersección {#combine-intersection}

>[!CONTEXTUALHELP]
>id="acw_orchestration_intersection_reconciliation_options"
>title="Opciones de reconciliación de intersección"
>abstract="Seleccione el **Tipo de reconciliación** para definir cómo gestionar duplicados. De manera predeterminada, la opción **Claves** está activada, lo que significa que la actividad solo mantiene un elemento cuando los elementos de las diferentes transiciones de entrada tienen la misma clave. Utilice la opción **Una selección de columnas** para definir la lista de columnas a las que desea aplicar la reconciliación de datos."

En la actividad **Combinar**, configure una **intersección** siguiendo estos pasos adicionales:

1. Seleccione el **Tipo de reconciliación** para definir cómo se gestionan los duplicados. Consulte la sección [Unión](#union).
1. Seleccione la opción **Generate complement** si desea procesar la población restante. El complemento contiene la unión de los resultados de todas las actividades entrantes menos la intersección. A continuación, se añade una transición saliente adicional a la actividad.

## Exclusión {#combine-exclusion}

>[!CONTEXTUALHELP]
>id="acw_orchestration_exclusion_options"
>title="Reglas de inclusión"
>abstract="Cuando sea necesario, manipule las tablas de entrada. Para excluir un público destinatario de otra dimensión, se debe devolver este público destinatario a la misma dimensión de segmentación que el público destinatario principal. Para ello, haga clic en Añadir una regla en la sección Reglas de exclusión y especifique las condiciones del cambio de dimensión. La reconciliación de datos se lleva a cabo mediante un atributo o una unión."

>[!CONTEXTUALHELP]
>id="acw_orchestration_combine_sets"
>title="Selección de conjuntos para combinar"
>abstract="En la sección **Conjuntos que unir**, seleccione el **Conjunto principal** de las transiciones entrantes. Es el conjunto desde el que se excluyen los elementos. Los demás conjuntos coinciden con elementos antes de excluirse del conjunto principal."

>[!CONTEXTUALHELP]
>id="acw_orchestration_combine_exclusion"
>title="Reglas de inclusión"
>abstract="Cuando sea necesario, manipule las tablas de entrada. Para excluir un público destinatario de otra dimensión, se debe devolver este público destinatario a la misma dimensión de segmentación que el público destinatario principal. Para ello, haga clic en Añadir una regla en la sección Reglas de exclusión y especifique las condiciones del cambio de dimensión. La reconciliación de datos se lleva a cabo mediante un atributo o una unión."

>[!CONTEXTUALHELP]
>id="acw_orchestration_combine_complement"
>title="Combinar generar complemento"
>abstract="Active la opción Generar complemento para procesar la población restante en una transición adicional."

En la actividad **Combinar**, configure una **Exclusión** siguiendo estos pasos adicionales:

1. En la sección **Conjuntos que unir**, seleccione el **Conjunto principal** de las transiciones entrantes. Es el conjunto desde el que se excluyen los elementos. Los demás conjuntos coinciden con elementos antes de excluirse del conjunto principal.
1. Cuando sea necesario, manipule las tablas de entrada. Para excluir un público destinatario de otra dimensión, se debe devolver este público destinatario a la misma dimensión de segmentación que el público destinatario principal. Haga clic en **Agregar una regla** en la sección **Reglas de exclusión** y especifique las condiciones del cambio de dimensión. La reconciliación de datos se lleva a cabo mediante un atributo o una unión.
1. Seleccione la opción **Generate complement** si desea procesar la población restante. Consulte la sección [Intersección](#intersection).

## Ejemplos {#combine-examples}

En el ejemplo siguiente, una actividad **Combine** usa una **Unión** para recuperar todos los perfiles de las dos consultas: personas de entre 18 y 27 años y personas de entre 34 y 40 años.

![](../assets/workflow-union-example.png)

El ejemplo siguiente muestra la **intersección** entre dos actividades de consulta. Recupera perfiles que tienen entre 18 y 27 años y cuya dirección de correo electrónico se ha proporcionado.

![](../assets/workflow-intersection-example.png)

El siguiente ejemplo de **Exclusion** muestra dos consultas configuradas para filtrar perfiles de entre 18 y 27 años que tengan un dominio de correo electrónico de Adobe. Los perfiles con un dominio de correo electrónico de Adobe se excluyen del primer conjunto.

![](../assets/workflow-exclusion-example.png)