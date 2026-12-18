---
title: Configurar columnas de lista predeterminadas
description: Obtenga información sobre cómo configurar qué columnas se muestran de forma predeterminada en las vistas de lista.
exl-id: 55513ecd-fc3f-4371-93b0-f2c9d01d4db4
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '283'
ht-degree: 22%
---
# Configurar columnas de lista {#list-columns}

>[!CONTEXTUALHELP]
>id="acw_schema_inventory_list_configuration"
>title="Configuración de lista de inventario"
>abstract="Configure qué columnas se muestran de forma predeterminada en las vistas de lista. Cada columna muestra su etiqueta y el atributo correspondiente. Añada filtros personalizados para mostrar los campos de filtro de acceso rápido en el panel de filtros de la vista de lista."
>additional-url="https://experienceleague.adobe.com/docs/campaign-web/v8/conf/schemas/schemas-custom-filters.html?lang=es" text="Añadir filtros personalizados"

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo abrir una definición de pantalla de esquema editable, seleccionar los atributos mostrados como columnas de lista predeterminadas y comprobar el resultado en la lista de perfiles para que los usuarios vean los datos más importantes.

>[!ENDSHADEBOX]

La sección **[!UICONTROL Configuración de lista de inventario]** le permite configurar qué columnas se muestran de forma predeterminada en las vistas de lista. Cada columna muestra su etiqueta y el atributo correspondiente.

Para obtener más información sobre la pantalla de definición de pantalla y cómo acceder a ella, consulte la sección [Acceder a la definición de pantalla](schemas-browse-access.md#screen-def).

Para agregar nuevas columnas a la lista predeterminada:

1. Vaya al menú **[!UICONTROL Esquemas]** y busque esquemas editables mediante los filtros.

1. Select el nombre del esquema en la lista para abrirlo y haga clic en el botón **[!UICONTROL Edición de pantalla]** de la vista de detalles del esquema para acceder a la definición de pantalla.

1. Haga clic en el icono de tres puntos.
1. Elija **[!UICONTROL columnas de Select]**.
   ![Configuración de columnas de lista](assets/schemas-list-columns2.png)

1. Select muestra los atributos que desea mostrar en las vistas de lista y los confirma.

   ![Configuración de columnas de lista](assets/schemas-list-columns.png)

1. Vaya al menú **Perfiles** para acceder a la vista de la lista de perfiles. Verá que se muestran las pestañas nuevas. Puede agregar más columnas si es necesario.

   ![Configuración de columnas de lista](assets/schemas-list-columns3.png)

>[!NOTE]
>
>También puede agregar campos de filtro de acceso rápido en el panel Filtros de la vista de lista. Para obtener más información, consulte [Agregar filtros personalizados](schemas-custom-filters.md).
