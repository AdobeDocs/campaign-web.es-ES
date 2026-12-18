---
audience: end-user
title: Creación de correos electrónicos multilingües con Adobe Experience Manager
description: Obtenga información sobre cómo crear envíos de correo electrónico multilingües con copias de idioma de Adobe Experience Manager en Campaign Web.
feature: Email
topic: Content Management
role: User
level: Intermediate
exl-id: 6fc6ff43-ac7f-46c7-aa1a-9489ffc45423
TQID: 'https://experienceleague.adobe.com/t7jTgugTG9NOGwqQ9OMcRCrLcr83sTI5cu-O-iYQsRk'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: d5ef99fa-df0c-4153-bf94-105ad0724167
    internal-label: Integrations
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '564'
ht-degree: 3%
---
# Creación de correos electrónicos multilingües con Adobe Experience Manager {#aem-multilingual}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a cumplir los requisitos previos para las copias de idioma de Adobe Experience Manager, habilitar la entrega multilingüe, crear variantes de contenido en Campaign Web y administrar los idiomas predeterminados para poder enviar correos electrónicos con contenido en distintos idiomas.

>[!ENDSHADEBOX]

La integración de Adobe Experience Manager le permite crear envíos de correo electrónico multilingües utilizando copias de idioma de Adobe Experience Manager. Esto le permite administrar variantes de contenido en diferentes idiomas y enviar correos electrónicos personalizados en función de las preferencias de idioma del destinatario.

## Requisitos previos {#prerequisites}

Antes de crear un envío multilingüe de correo electrónico, asegúrese de lo siguiente:

* Acceso a una instancia de Adobe Experience Manager configurada para la integración de la interfaz web de Adobe Campaign.
* Contenido de Adobe Experience Manager con copias de idioma ya creadas y aprobadas. Obtenga más información acerca del Asistente para copia de idioma en [Documentación de Adobe Experience Manager](https://experienceleague.adobe.com/en/docs/experience-manager-cloud-service/content/sites/administering/reusing-content/translation/wizard)
* Plantilla de envíos de correo electrónico configurada para recibir contenido de Adobe Experience Manager. Consulte los pasos detallados en la sección [Habilitar el modo multilingüe](#enable-multilingual).

## Creación de una entrega multilingüe

Para crear un envío multilingüe de correo electrónico, primero debe habilitar la opción multilingüe en la configuración de envío. El sistema detecta automáticamente las copias de idioma disponibles y le permite elegir cuáles añadir.

### Habilitar modo multilingüe {#enable-multilingual}

Cree una nueva entrega y active la opción multilingüe en la configuración avanzada.

1. En el menú **[!UICONTROL Envíos]**, haga clic en **[!UICONTROL Crear envío]**.

   ![](assets/lg-copy-1.png)

1. Select cambió la plantilla **[!UICONTROL Envío de correo electrónico con contenido de AEM]** y hace clic en **[!UICONTROL Crear envío]**.

   ![](assets/lg-copy-2.png)

1. Introduzca una etiqueta para la entrega y configure la audiencia. [Más información](../email/create-email.md)

1. Acceda a su envío **[!UICONTROL Configuración]** y luego vaya a la sección **[!UICONTROL Avanzadas]**.

1. Habilite la opción **[!UICONTROL Habilitar AEM multilingüe]**.

   ![](assets/lg-copy-3.png)

1. Asegúrese de que:

   * **[!UICONTROL El modo de edición de contenido]** está establecido en **[!UICONTROL AEM]**.
   * Se seleccionó la cuenta externa **[!UICONTROL External account]** de Adobe Experience Manager correcta.

1. Haga clic en **[!UICONTROL Guardar y cerrar]**.

### Crear variantes de contenido {#create-variants}

Select el contenido de Adobe Experience Manager y elija las variantes de idioma que se incluirán en el envío.

1. Haga clic en **[!UICONTROL Editar contenido]**.

1. Select **[!UICONTROL Crear variante de contenido]**.

   ![](assets/lg-copy-4.png)

1. Select elimina el contenido de Adobe Experience Manager de la lista.

   ![](assets/lg-copy-5.png)

1. El sistema detecta todas las copias de idioma asociadas con el contenido seleccionado (relación principal-secundario). Por ejemplo, si el contenido de Adobe Experience Manager tiene variantes en francés, alemán e italiano, todas las variantes están disponibles para su selección.

   Select especifica las variantes de idioma que desea incluir en el envío.

   ![](assets/lg-copy-6.png)

1. Haga clic en **[!UICONTROL Save]**.

1. Revise las variantes de idioma en el editor de contenido. Ahora puede [administrar cada variante de forma individual](#manage-variants) o continuar con [el envío](../monitor/prepare-send.md).

   ![](assets/lg-copy-7.png)

## Administrar variantes de idioma {#manage-variants}

Después de crear variantes de contenido, puede administrarlas directamente en la entrega:

1. Para establecer un idioma predeterminado, acceda al menú avanzado de la variante que haya elegido y seleccione **[!UICONTROL Establecer como predeterminado]**. El idioma predeterminado se utiliza cuando la preferencia de idioma de un perfil no está establecida o no coincide con ninguna variante disponible.

   Haga clic en **[!UICONTROL Eliminar]** para eliminar cualquier variante de su envío.

   ![](assets/lg-copy-8.png)

1. En el menú avanzado Variantes de contenido, haga clic en **[!UICONTROL Administrar configuraciones regionales]** para agregar otras configuraciones regionales a su envío.

   ![](assets/lg-copy-9.png)

1. Copias de idioma adicionales de Select para incluir más variantes y haz clic en **[!UICONTROL Guardar]**.

   ![](assets/lg-copy-11.png)

1. Si el contenido se actualiza en Adobe Experience Manager, haga clic en **[!UICONTROL Actualizar contenido de AEM]** para sincronizar todas las variantes con la última versión.

   ![](assets/lg-copy-10.png)

1. Haga clic en **[!UICONTROL Desvincular contenido de AEM]** si desea editar contenido directamente en Campaign o romper el vínculo con Adobe Experience Manager.

   >[!CAUTION]
   >
   >Después de desvincularlo, no puede actualizar el contenido de Adobe Experience Manager ni crear nuevas variantes. El contenido se vuelve independiente de Adobe Experience Manager.
