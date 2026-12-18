---
title: Creación y publicación de esquemas
description: Obtenga información sobre cómo crear, ampliar y publicar esquemas.
exl-id: 1da53fe0-1d64-4907-ba06-206f69e83d7c
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '573'
ht-degree: 1%
---
# Creación y publicación de esquemas {#create-publish}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear o ampliar esquemas, definir la edición de pantalla y publicar cambios de esquema con una entrada de navegación, de modo que los datos personalizados se sincronicen con la base de datos y sean accesibles en Adobe Campaign.

>[!ENDSHADEBOX]

## Creación y administración de esquemas {#create-schemas}

Puede crear nuevos esquemas, ampliar los esquemas existentes y acceder a bases de datos externas.

### Creación o ampliación de un esquema {#create-new}

Para crear o ampliar un esquema:

1. Vaya a **[!UICONTROL Administración]** > **[!UICONTROL Esquemas]**.
1. Haga clic en **[!UICONTROL Crear esquema]**.

   ![Cuadro de diálogo de creación de esquemas](assets/schemas-create1.png)

1. Escriba un área de nombres para el esquema (por ejemplo, `cus` para esquemas personalizados).
1. Introduzca un nombre y una etiqueta únicos y elija si desea crear un nuevo esquema o ampliar uno existente.

1. Haga clic en **[!UICONTROL Crear]**.
   ![Cuadro de diálogo de creación de esquemas](assets/schemas-create2.png)

El esquema se crea y se muestra la estructura de esquema generada.

De forma predeterminada, el esquema está vacío. Ahora debe agregar los campos que desea incluir en el esquema mediante el editor de esquemas:

1. Haga clic en el icono de lápiz en la sección **[!UICONTROL Contenido]** de la pantalla de detalles del esquema.
1. Añada los elementos necesarios. Este es un ejemplo de estructura de esquema personalizada:

   ![Cuadro de diálogo de creación de esquemas](assets/schemas-create3.png)

1. Haga clic en el botón **[!UICONTROL Comprobar]** para comprobar la estructura XML del esquema antes de guardar. Los errores identificados se muestran en la parte inferior de la pantalla, por ejemplo, &quot;Formato XML no válido&quot;.

   ![Errores del cuadro de diálogo de creación de esquemas](assets/schemas-create3bis.png)

1. Corrija los errores y, a continuación, guarde los cambios para generar el esquema.

### Definición de la edición de pantalla {#define-attributes}

Después de crear el esquema, debe definir la edición de pantalla.

Para obtener más información sobre la pantalla de definición de pantalla y cómo acceder a ella, consulte la sección [Acceder a la definición de pantalla](schemas-browse-access.md#screen-def).

En nuestro ejemplo, simplemente agregamos dos campos personalizados:

1. Haga clic en el botón **[!UICONTROL Edición de pantalla]** de la vista de detalles del esquema para acceder a la definición de pantalla.

1. Haga clic en el icono de puntos suspensivos sobre la tabla **[!UICONTROL Lista de campos personalizados]** y elija **[!UICONTROL atributos de Select]**.
1. Select muestra los campos personalizados que desea añadir y confirmar.

   ![Cuadro de diálogo de creación de esquemas](assets/schemas-create4.png)

## Publicación y sincronización de esquemas {#publish}

Después de crear o modificar un esquema, debe publicarlo para sincronizar el esquema lógico con la estructura física de la base de datos.

### Publicar cambios de esquema {#publish-changes}

>[!CAUTION]
>
>La publicación de cambios de esquema modifica la estructura de la base de datos. Asegúrese de comprender el impacto de estos cambios antes de confirmar la publicación.

Para publicar los cambios de esquema:

1. Vaya a **[!UICONTROL Administración]** > **[!UICONTROL Esquemas]** para acceder a la lista de esquemas.
1. Haga clic en **[!UICONTROL Publicación]** y confirme.

   ![Cuadro de diálogo de publicación de esquema que muestra los cambios que se aplicarán](assets/schemas-publish1.png)

1. Select, en la lista, el esquema que desea sincronizar.

   ![Cuadro de diálogo de publicación de esquema que muestra los cambios que se aplicarán](assets/schemas-publish2.png)

1. Revise el script SQL que se ejecutará para actualizar la estructura de la base de datos.
1. Haga clic en **[!UICONTROL Publicar]** y confirme que desea continuar con la publicación.

>[!NOTE]
>
>El proceso puede tardar algún tiempo en función del tamaño de la base de datos y de la complejidad de los cambios.

### Crear una entrada de navegación {#navigation}

Después de publicar un esquema personalizado, puede crear una entrada de navegación en el Explorador para acceder a los datos personalizados:

1. Vaya al menú **[!UICONTROL Explorador]** y seleccione una carpeta en la que desee colocar el esquema personalizado.
1. Haga clic en el icono de puntos suspensivos y luego en **[!UICONTROL Crear nueva carpeta]**.
   ![Creación de la entrada de navegación para el esquema personalizado](assets/schemas-publish3.png)
1. Agregue una etiqueta y elija su esquema en el campo **[!UICONTROL Tipo de carpeta]**.
   ![Creación de la entrada de navegación para el esquema personalizado](assets/schemas-publish5.png)
1. Ahora se podrá obtener acceso al esquema personalizado desde la vista **[!UICONTROL Explorer]**.

Desde la nueva carpeta, puede:

* Vea la lista de registros en su esquema personalizado.
* Crear registros nuevos.
* Editar y eliminar registros existentes.
* Personalice qué columnas se muestran de forma predeterminada en la vista de lista.
