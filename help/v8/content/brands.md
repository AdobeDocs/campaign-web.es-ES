---
audience: end-user
title: Administrar marca
description: Aprenda a crear y administrar las directrices de marca
exl-id: d4d2c6bb-7fd0-49a0-9d73-356f4a24f021
TQID: 'https://experienceleague.adobe.com/MAYS264-CrLxRFoLLh8Ph0mujglOSxki7tX5iD2a8rM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a4671286-a59f-47e3-b97b-90627a1977d5
    internal-label: Communication channels
topic_v2:
  - id: e6ff21d3-dec6-4298-8590-7c749fffaf78
    internal-label: Content and assets
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '577'
ht-degree: 2%
---
# Creación y administración de sus marcas {#brands}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar los perfiles de producto necesarios para acceder a las marcas en [!DNL Adobe Campaign Web], crear directrices manualmente o a partir de un documento y designar una marca predeterminada con la que se evaluará automáticamente el contenido.

>[!ENDSHADEBOX]

Las directrices de marca son un conjunto completo de reglas y estándares que definen la identidad visual y verbal de una marca. Sirven como referencia para garantizar una representación de marca coherente en todos los canales de marketing y comunicación.

En [!DNL Adobe Campaign Web], los usuarios pueden escribir y organizar manualmente la información de marca o cargar documentos de directrices de marca para la extracción automática de datos.

## Acceso a marcas {#generative-access}

Para acceder al menú **[!UICONTROL Marcas]** en [!DNL Adobe Campaign Web], los usuarios deben tener asignados los perfiles de producto **[!UICONTROL Administrador (administrador)]** y **[!UICONTROL Kit de marca]** para crear y administrar marcas. Para obtener acceso de solo lectura, los usuarios necesitan el perfil de producto [!UICONTROL Asistente de IA]. [Más información](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/admin/permissions/manage-permissions)

+++ Aprenda a asignar permisos relacionados con la marca

1. En la página de inicio de [Admin Console](https://adminconsole.adobe.com/enterprise), acceda a su producto de Campaign.

   ![Página de inicio de Admin Console con acceso al producto de Campaign](assets/brands_admin_1.png)

1. Select el **[!DNL Product profile]** en función del nivel de permisos que desee conceder al usuario.

   ![Selección de perfil de producto en Admin Console](assets/brands_admin_2.png)

1. Haga clic en **[!DNL Add users]** para asignar el perfil de producto seleccionado.

   ![Agregar opción de usuarios en Admin Console](assets/brands_admin_3.png)

1. Escriba el nombre, el grupo de usuarios o la dirección de correo electrónico del usuario.

1. Haga clic en **Guardar** para aplicar los cambios.

Los permisos de los usuarios que ya están asignados a esta función se actualizan automáticamente.

+++

## Cree su marca {#create-brand-kit}

Para crear y administrar las directrices de marca, siga los pasos a continuación.

Los usuarios pueden introducir los detalles manualmente o cargar un documento de directrices de marca para extraer la información automáticamente:

1. En el menú **[!UICONTROL Marcas]**, haga clic en **[!UICONTROL Crear marca]**.

   ![Menú de marcas con la opción Crear marca](assets/brands-1.png)

1. Escriba un **[!UICONTROL Nombre]** para su marca.

1. Arrastre y suelte o seleccione el archivo para cargar las directrices de marca y extraer automáticamente la información de marca relevante. Haga clic en **[!UICONTROL Crear marca]**.

   Ahora comienza el proceso de extracción de información. Tenga en cuenta que puede tardar varios minutos en completarse.

   ![Carga de archivos para la extracción de directrices de marca](assets/brands-2.png)

1. Los estándares de creación visual y de contenido ahora se rellenan automáticamente. Examine las diferentes pestañas para adaptar la información según sea necesario. [Más información](#personalize)

1. Desde el menú avanzado de cada sección o categoría, puede añadir referencias para extraer automáticamente información de marca relevante.

   Para quitar el contenido existente, usa las opciones **[!UICONTROL Borrar sección]** o **[!UICONTROL Borrar categoría]**.

   ![](assets/brands-15.png)

1. Una vez configurada, haz clic en **[!UICONTROL Guardar]** y luego en **[!UICONTROL Publicar]** para que las directrices de marca estén disponibles en Generar contenido.

1. Para hacer modificaciones a tu marca publicada, haz clic en **[!UICONTROL Editar marca]**.

   >[!NOTE]
   >
   >Esto crea una copia temporal en el modo de edición y reemplaza la versión activa una vez publicada.

   ![Editar opción de marca en el menú Marcas](assets/brands-8.png)

1. En el panel **[!UICONTROL Marcas]**, abra el menú avanzado haciendo clic en el icono ![](assets/do-not-localize/Smock_More_18_N.svg) para:

   * Ver marca
   * Editar
   * Marcar como marca predeterminada
   * Duplicar
   * Publicación
   * Cancelar publicación
   * Eliminar

   ![Opciones de menú avanzadas en el panel Marcas](assets/brands-6.png)

Ahora se puede acceder a las directrices de marca desde la lista desplegable **[!UICONTROL Marca]** del menú Generar contenido. Esto permite a la IA generar contenido y recursos alineados con las especificaciones. [Más información acerca de Generar contenido](../content/generative-gs.md)

También puede utilizar las directrices de marca para evaluar la calidad del contenido y la alineación de la marca. [Más información acerca de la validación de calidad del contenido](brands-score.md#validate-quality)

![Menú del asistente de IA con la lista desplegable de Marca](assets/brands_6.png)

### Establecer una marca predeterminada {#default-brand}

Puede designar una marca predeterminada para que se aplique automáticamente al generar contenido y calcular las puntuaciones de alineación durante la creación de la campaña.

Para establecer una marca predeterminada, ve a tu panel **[!UICONTROL Marcas]**. Abra el menú avanzado haciendo clic en el icono ![](assets/do-not-localize/Smock_More_18_N.svg) y seleccione **[!UICONTROL Marcar como marca predeterminada]**.

![Opciones de menú avanzadas en el panel Marcas](assets/brands-6.png)

