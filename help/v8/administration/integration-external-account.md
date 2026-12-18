---
title: Administrar cuenta externa
description: Obtenga información sobre cómo configurar cuentas externas
exl-id: 99648377-112b-428a-8faf-5268d730f19a
TQID: 'https://experienceleague.adobe.com/ZkfG6g4YYAkefJI1Pi7xsdulm1zS1BFJdXBTS37x2T8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '249'
ht-degree: 44%
---
# Cuentas externas de Adobe Solution Integration {#integration-external-account}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar la cuenta externa de Adobe Experience Cloud definiendo la configuración de conexión de IMS, las credenciales del cliente y los detalles de la organización para que pueda conectarse a la consola de Adobe Campaign mediante un Adobe ID.

>[!ENDSHADEBOX]

Según el tipo de cuenta externa de integración de soluciones de Adobe que haya seleccionado, siga los pasos a continuación para configurar la conexión y la configuración de la cuenta para una integración perfecta con los servicios de Adobe.

## Adobe Experience Cloud

Para conectarse a la consola de Adobe Campaign mediante un Adobe ID, debe configurar la cuenta externa de Adobe Experience Cloud (MAC).

![Captura de pantalla que muestra los campos de configuración de cuenta externa de Adobe Experience Cloud MAC.](assets/external-MAC.png)

Para configurar la cuenta externa **[!UICONTROL Adobe Experience Cloud]**, rellene los campos siguientes:

* **[!UICONTROL Servidor IMS]**

  URL del servidor IMS. Asegúrese de que las instancias de ensayo y de producción indiquen el mismo punto final de producción IMS.

* **[!UICONTROL Ámbito de IMS]**

  Los ámbitos definidos aquí deben ser un subconjunto de los que proporciona IMS.

* **[!UICONTROL Identificador de cliente IMS]**

  ID de su cliente IMS.

* **[!UICONTROL Secreto de cliente IMS]**

  Credencial del secreto de su cliente IMS.

* **[!UICONTROL Callback server]**

  Acceso URL de su instancia de Adobe Campaign.

* **[!UICONTROL IMS organization ID]**

  ID de su organización. Para encontrar su ID de organización, consulte [esta página](https://experienceleague.adobe.com/docs/core-services/interface/administration/organizations.html?lang=es){target=_blank}.

* **[!UICONTROL Máscara de asociación]**

  Sintaxis que permitirá nombres de configuración en Enterprise Dashboard para sincronizar con los grupos en Adobe Campaign.

* **[!UICONTROL Servidor]**

  URL de su instancia de Adobe Experience Cloud.

* **[!UICONTROL Tenant]**

  Nombre su inquilino de Adobe Experience Cloud.
