---
audience: end-user
title: Mensajería transaccional
description: Acerca de la mensajería transaccional con Adobe Campaign Web
exl-id: 90830dca-acff-4aa3-a88b-1005e349cf52
TQID: 'https://experienceleague.adobe.com/7PS3KXngsimgWdtbGMNbW6SR2XGB-hYYjkletiJR0nM'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '294'
ht-degree: 11%
---
# Acerca de la mensajería transaccional {#transactional-messaging}

>[!CONTEXTUALHELP]
>id="acw_transacmessages"
>title="Mensajería transaccional"
>abstract="La mensajería transaccional es un módulo especializado de Adobe Campaign diseñado para gestionar los mensajes activados."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a utilizar eventos de sus sistemas de información para almacenar en déclencheur mensajes personalizados y dónde encontrar listas de mensajes transaccionales, plantillas e historial de ejecución, para que pueda enviar notificaciones como confirmaciones de pedidos.

>[!ENDSHADEBOX]

<!--
>[!CONTEXTUALHELP]
>id="acw_transacmessages_exclusionlogs"
>title="Transactional messaging exclusion logs"
>abstract="Transactional messaging exclusion logs" 
-->

La mensajería transaccional es un módulo especializado de Adobe Campaign diseñado para gestionar los mensajes activados. Estos mensajes se generan automáticamente en respuesta a eventos procedentes de sistemas de información. Algunos ejemplos comunes de estos eventos son hacer clic en botones o vínculos, abandonar el carro de compras, solicitar alertas de disponibilidad de productos, crear cuentas o modificar.

Los mensajes transaccionales se utilizan para enviar:

* Notificaciones importantes, como confirmaciones de pedidos o restablecimientos de contraseña,
* Respuestas en tiempo real a acciones del cliente, como la creación de cuentas o la finalización de compras,
* Contenido no promocional que es crítico para las interacciones de los clientes.

El módulo Mensajería transaccional se integra perfectamente con sus sistemas de información. Los eventos, como las acciones de los clientes, se insertan en Adobe Campaign, que envía el mensaje personalizado correspondiente. Estos mensajes se pueden enviar por separado o en lotes a través de varios canales, como correo electrónico, SMS o notificaciones push.

Puede encontrar el módulo **[!UICONTROL Mensaje transaccional]** en la sección **[!UICONTROL Mensajes activados]**.

![Interfaz de mensajería transaccional que muestra los mensajes activados y sus estados](assets/transactional.png){zoomable="yes"}

Tiene tres fichas en la página **[!UICONTROL Mensaje transaccional]**:

* **[!UICONTROL Examinar]**, donde tiene la lista de mensajes transaccionales con su estado,
* **[!UICONTROL Plantillas]**, donde encuentra y crea las plantillas de mensajes transaccionales,
* **[!UICONTROL Historial]**, donde se encuentran los detalles de todos los mensajes transaccionales que se han ejecutado.

Obtenga información en esta documentación sobre cómo:

* [Cree mensajes transaccionales](create-transactional.md) con la ayuda de una plantilla y aprenda la configuración necesaria,
* [Valide el contenido de sus mensajes transaccionales](validate-transactional.md) y simule la personalización,
* [Supervisar los mensajes transaccionales](monitor-transactional.md).