---
title: Trabajo con códigos JavaScript
description: Aprenda a trabajar con códigos JavaScript.
exl-id: 4f3b7fce-0373-4db1-8239-64b1bda0f14c
TQID: 'https://experienceleague.adobe.com/MEB6-W3pMbt97vozcG7sKjyFLHzLqTs3D0B9JjU44hw'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '570'
ht-degree: 12%
---
# Trabajo con códigos JavaScript {#javascript-codes}

>[!CONTEXTUALHELP]
>id="acw_javascript_codes_list"
>title="Códigos JavaScript"
>abstract="Los códigos JavaScript son funciones reutilizables que se pueden utilizar en todos los flujos de trabajo, de forma similar a una biblioteca. Desde esta lista, puede crear, modificar, duplicar o eliminar un código JavaScript."

>[!CONTEXTUALHELP]
>id="acw_javascript_codes_create"
>title="Crear código JavaScript"
>abstract="Defina un espacio de nombres, un nombre y una etiqueta para su código JavaScript y, a continuación, escriba su contenido utilizando las funciones predefinidas disponibles para las condiciones y el formato de fecha. Una vez creados, el espacio de nombres y el nombre no se pueden modificar."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar códigos JavaScript como funciones reutilizables, a crear un código con su área de nombres y contenido, y a cargar bibliotecas y funciones de referencia en flujos de trabajo para que pueda reutilizar la lógica en todos los flujos de trabajo.

>[!ENDSHADEBOX]

## Acerca de los códigos JavaScript {#about}

Los códigos JavaScript permiten crear funciones reutilizables que se pueden utilizar en distintos flujos de trabajo, de forma similar a una biblioteca. Estas funciones se almacenan en el menú **[!UICONTROL Administración]** > **[!UICONTROL Códigos JavaScript]** del panel de navegación izquierdo.

![Interfaz de lista de códigos JavaScript que muestra las opciones disponibles](assets/javascript-list.png)

Desde la lista JavaScript codes, puede:

* **Duplicar o eliminar un código**: haga clic en el botón de puntos suspensivos y seleccione la acción que desee.
* **Modificar un código**: haga clic en el nombre de un código para abrir sus propiedades, realizar los cambios y guardar.
* **Crear un nuevo código JavaScript**: Haz clic en el botón **[!UICONTROL Crear código JavaScript]**.

>[!NOTE]
>
>Aunque la ubicación del menú de códigos JavaScript difiere entre la consola de Adobe Campaign y la interfaz de usuario web, la lista es idéntica y funciona como un reflejo.

## Creación de un código JavaScript {#create}

Para crear un código JavaScript, siga estos pasos:

1. Vaya al menú **[!UICONTROL JavaScript codes]** y haga clic en el botón **[!UICONTROL Crear código JavaScript]**.

1. Defina las propiedades del código:

   * **[!UICONTROL Espacio de nombres]**: especifique el espacio de nombres relevante para los recursos personalizados. De forma predeterminada, el área de nombres es &quot;cus&quot;, pero puede variar según la implementación.
   * **[!UICONTROL Nombre]**: El identificador único usado para hacer referencia al código.
   * **[!UICONTROL Etiqueta]**: La etiqueta descriptiva que se muestra en la lista de códigos JavaScript.

   ![Interfaz de creación de código JavaScript que muestra los campos de área de nombres, nombre y etiqueta](assets/javascript-create.png)

   >[!NOTE]
   >
   >Una vez creados, los campos **[!UICONTROL Namespace]** y **[!UICONTROL Name]** no se pueden modificar. Para realizar cambios, duplique el código y actualícelo según sea necesario.
   >
   >En la consola de Campaign, el nombre del código JavaScript aparece como una concatenación de estos dos campos.

1. Haga clic en el botón **[!UICONTROL Crear código]** para definir el código JavaScript. El panel izquierdo incluye dos menús que permiten utilizar funciones predefinidas relacionadas con las condiciones y el formato de fecha.

   ![Interfaz del editor de código de JavaScript que muestra funciones predefinidas](assets/javascript-code.png)

1. Haga clic en **[!UICONTROL Confirmar]** para guardar el código.

1. Cuando el código de JavaScript esté listo, haz clic en **[!UICONTROL Crear]**. El código JavaScript ya está disponible para su uso en todos los flujos de trabajo.

## Uso de un código JavaScript de un flujo de trabajo {#workflow}

### Carga de bibliotecas de código JavaScript {#library}

Puede hacer referencia a códigos JavaScript en los flujos de trabajo para evitar que se vuelva a escribir el código para tareas repetitivas. Para utilizar estos códigos, cargue la biblioteca correspondiente en el script de inicialización del flujo de trabajo. Esto le permite cargar una vez todas las bibliotecas que contienen las funciones que desea utilizar en el flujo de trabajo.

Para cargar una biblioteca, siga estos pasos:

1. Abra un flujo de trabajo y haga clic en el botón **[!UICONTROL Configuración]**.
1. Vaya a la sección **[!UICONTROL Script de inicialización]** y haga clic en **[!UICONTROL Crear código]**.

   ![Interfaz de script de inicialización de flujo de trabajo que muestra la opción de creación de código](assets/javascript-initialization.png)

1. Utilice la sintaxis siguiente en el código para cargar una biblioteca:

   ```
   loadLibrary("/<namespace>/<name>")
   ```

   * Reemplace `<namespace>` por el área de nombres especificado durante la creación del código de JavaScript.
   * Reemplace `<name>` con el nombre del código JavaScript.

1. Haga clic en **[!UICONTROL Confirmar]** y guarde la configuración.

### Funciones de referencia en flujos de trabajo {#reference}

Una vez cargada la biblioteca JavaScript, puede hacer referencia a las funciones definidas en el código JavaScript directamente dentro del flujo de trabajo, por lo general mediante una actividad **[!UICONTROL JavaScript code]**.

![Interfaz de flujo de trabajo que muestra el uso de funciones JavaScript](assets/javascript-function.png)