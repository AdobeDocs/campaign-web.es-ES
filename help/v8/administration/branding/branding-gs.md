---
title: Promoción de la marca
description: Descubra todas las herramientas disponibles para administrar las identidades de marca
audience: administration
context-tags: branding,overview;branding,main
role: Admin
level: Experienced
exl-id: f6438303-5ae8-47c6-8c34-8e586f4b6fe7
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '482'
ht-degree: 22%
---
# Introducción a la marca {#branding-gs}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a administrar las identidades de marca de forma centralizada en Adobe Campaign, configurar subdominios y plantillas de entrega, y revisar notas de compatibilidad para que pueda presentar una imagen de marca coherente en todos los mensajes.

>[!ENDSHADEBOX]

>[!AVAILABILITY]
>
>Esta funcionalidad solo está disponible bajo demanda para nuevas implementaciones. Para obtener acceso, póngase en contacto con su representante de Adobe.

Cada empresa tiene directrices de marca que definen tanto elementos visuales como detalles técnicos. Adobe Campaign le ayuda a administrar estas directrices de forma centralizada, para que pueda presentar una imagen de marca coherente a sus clientes en todo lo que haga, desde logotipos en correos electrónicos hasta URL y dominios utilizados en sus campañas.

Los administradores técnicos pueden crear y administrar varias marcas directamente desde la interfaz de usuario web. Esto le permite definir todos los elementos que componen su identidad de marca, incluidos los logotipos e incluso la configuración del seguimiento de correo electrónico. Una vez creadas, estas marcas se pueden vincular fácilmente a las entregas. [Aprenda a crear y configurar una marca](branding-configure.md).

Puede añadir nuevas entidades de su organización en Campaign o crear un nuevo tipo de correo electrónico que debe enviar en un subdominio diferente. Para realizar esto, siga los pasos a continuación:

1. **Configurar un nuevo subdominio**: para que Adobe utilice cualquier nuevo subdominio, el primer paso será configurarlo. Puede hacerlo a través de [Panel de control de Campaign de Campaign](https://experienceleague.adobe.com/docs/control-panel/using/subdomains-and-certificates/subdomains-branding.html?lang=es) o ponerse en contacto con su contacto técnico de Adobe. Obtenga más información acerca de la configuración de subdominios [en esta página](https://experienceleague.adobe.com/es/docs/deliverability-learn/deliverability-best-practice-guide/additional-resources/campaign/ac-domain-name-setup).

   >[!NOTE]
   >
   >Todos los usuarios administradores pueden acceder al Panel de control. Los pasos para otorgar acceso de administrador a un usuario se detallan en [esta página](https://experienceleague.adobe.com/docs/control-panel/using/discover-control-panel/managing-permissions.html?lang=es#discover-control-panel).

1. **Crear una plantilla de envíos**: una vez que la nueva marca esté disponible, la práctica recomendada es crear al menos una nueva plantilla de envíos en blanco que haga referencia a esta nueva marca. [Más información](branding-assign.md).

1. **Compruebe las directrices de entrega**. Antes de empezar a usar el nuevo dominio, la estrategia debe discutirse con el equipo de entrega de Adobe. Ayudan a definir las prácticas recomendadas si, por ejemplo, se debe crear una nueva afinidad para dividir las IP entre dominios o si se debe definir un plan de ampliación.

## Nota sobre la compatibilidad {#compatibility-note}

El nuevo modelo de promoción de marca centralizada no es compatible con la configuración de [promoción de marca heredada](https://experienceleague.adobe.com/docs/campaign-classic/using/transactional-messaging/configure-transactional-messaging/additional-configurations.html?lang=es#configuring-multibranding){target="_blank"} que se usaba anteriormente en la consola del cliente.

En el método heredado, los clientes implementaron la promoción de la marca mediante la ampliación del formulario extAccount y el uso de la pestaña **Promoción de marca**.

![Captura de pantalla que muestra la creación de la marca.](assets/branding-legacy.png)

Si el entorno existente utiliza esta configuración heredada, no se podrá migrar directamente al nuevo modelo de promoción de la marca centralizado. Se requiere una reimplementación completa de la configuración de la personalización de la marca para adoptar el nuevo sistema.