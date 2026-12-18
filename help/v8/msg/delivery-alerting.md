---
audience: end-user
title: Alertas de envío
description: Aprenda a trabajar con las alertas de entrega.
exl-id: 120afaa0-7017-4644-b6db-229b4a5c8a91
TQID: 'https://experienceleague.adobe.com/EGP8dJLZGnGqQDiDfeal6wv5UL0ygtw9Y6F9SKLGrC8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: c5474392-5419-4296-9e41-f6f4ce4f6e9b
    internal-label: Administration
subfeature_v2:
  - id: e3988c18-3cfa-4f16-b812-ac2d2b1056fa
    internal-label: Permissions
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '358'
ht-degree: 1%
---
# Introducción a las alertas de envío {#gs-delivery-alerting}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a leer el contenido de las notificaciones por correo electrónico de las alertas de envío y a configurar alertas de envío para que grupos de usuarios puedan supervisar las ejecuciones de envío y reaccionar rápidamente a los problemas.

>[!ENDSHADEBOX]

Las alertas de envío son un sistema de administración de alertas que permite a grupos de usuarios recibir automáticamente notificaciones por correo electrónico con información sobre sus ejecuciones de envío. Los destinatarios monitorizan los envíos en curso procesados por Adobe Campaign y toman las medidas adecuadas si surgen problemas.

Las notificaciones se personalizan según criterios de alerta específicos definidos a través de la interfaz de usuario web de Adobe Campaign.

Para obtener más información sobre la administración de errores de entrega, consulte la [documentación de Adobe Campaign v8 (consola)](https://experienceleague.adobe.com/en/docs/campaign/campaign-v8/send/failures/delivery-failures#send){target="_blank"}.

## Contenido de notificación por correo electrónico {#content}

Las notificaciones por correo electrónico incluyen las siguientes secciones:

* **Resumen**: muestra el número de envíos que cumplen los criterios definidos, con etiquetas y colores para cada criterio.
* **Detalles**: enumera todos los criterios de entrega definidos para el panel y los envíos correspondientes para cada criterio.

![Descripción: esta captura de pantalla muestra el diseño de la notificación por correo electrónico, incluidas las secciones de resumen y detalles.](assets/alerting-email.png)

## Configuración de alertas de envío {#set-up}

Para configurar estas alertas, la interfaz de usuario web de Campaign permite crear y administrar:

* **Paneles de alertas de entrega**: especifique destinatarios, establezca criterios de alerta para incluirlos en el panel y acceda a un historial de alertas enviadas. [Aprenda a trabajar con paneles](../msg/delivery-alerting-dashboards.md).
* **Criterios de alerta de envío**: La interfaz de usuario web de Campaign proporciona criterios de alerta predefinidos, como envíos con bajo rendimiento o envíos cuya preparación ha fallado. Puede agregar estos criterios a su tablero o crear los suyos propios que mejor se adapten a sus necesidades. [Aprenda a trabajar con criterios](../msg/delivery-alerting-criteria.md).

Por ejemplo, notifique a los usuarios con derechos de administración solo sobre los envíos fallidos y notifique a los usuarios de marketing sobre los envíos con una proporción de errores de rebote suave alta. Para conseguirlo, cree dos paneles independientes con los criterios adecuados para cada grupo de destinatarios.

>[!NOTE]
>
>Para acceder y configurar paneles y criterios de alerta, debe tener **derechos de administración** o formar parte del grupo de seguridad **Supervisores de entrega**. Los usuarios estándar no pueden acceder a los paneles de la interfaz de Adobe Campaign, pero pueden recibir notificaciones de alerta. [Más información sobre acceso y permisos](../get-started/permissions.md).