---
title: Protecciones y preguntas frecuentes
description: Comprenda las protecciones que le mantienen en control al utilizar Adobe Coworker en Adobe Campaign, el ámbito actual y las preguntas frecuentes
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e0f68a8c-2c03-4305-bb89-19cd262f38c3
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '364'
ht-degree: 0%
---
# Protecciones y preguntas frecuentes {#coworker-guardrails}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda cómo Coworker le mantiene en control, qué se admite hoy y obtenga respuestas a preguntas frecuentes.

>[!ENDSHADEBOX]

## Protecciones integradas {#guardrails}

El compañero es poderoso, y tú mantienes el control.

* **Usted aprueba cada cambio:** Cualquier cosa que escriba en Campaign le pedirá primero su aprobación.
* **Vista previa primero:** Los borradores, las simulaciones y las vistas previas de la base de datos se muestran antes de que todo sea real.
* **Se aplican sus permisos:** Su inicio de sesión en Adobe y sus derechos de Campaign deciden qué se permite.
* **Objetos protegidos:** No se pueden editar las plantillas y flujos de trabajo integrados ni los flujos de trabajo en ejecución. Solo se pueden editar los borradores de entregas y los flujos de trabajo detenidos.
* **No hay envíos accidentales:** El compañero puede preparar un envío, pero no puede enviarlo ni programarlo. El envío permanece en Campaign.
* **Ediciones seguras:** Las copias de seguridad se conservan cuando se sobrescribe un objeto y las ediciones se rechazan si alguien más ha cambiado el objeto mientras tanto.
* **Validación antes de escribir:** Los vínculos, las referencias, los canales y las definiciones de esquema se comprueban antes de guardarse.
* **Minimización de datos:** Las muestras de registro están desactivadas de forma predeterminada, porque el texto de registro puede citar datos de clientes.

## Ámbito actual {#scope}

**Compatible hoy**

* Envíos push de correo electrónico, SMS, iOS y Android.
* Envíos y plantillas de marketing.
* Cualquier instancia de Campaign a la que pueda acceder.

**Aún no se admite o por diseño**

* El envío y la programación permanecen en Campaign.
* El correo postal y los canales sociales aún no son compatibles.
* Los mensajes transaccionales (centro de mensajes) llegarán pronto.
* Revise los borradores generados por IA: es posible que los filtros complejos necesiten un ajuste final en Campaign.

## Preguntas frecuentes {#faq}

* **¿Qué versiones de Campaign admite Coworker?**

  Las habilidades de compañero funcionan con Adobe Campaign v8. Campaign Classic v7 y Campaign Standard no son compatibles.

* **¿Pueden los compañeros enviar una entrega?**

  No. Los compañeros pueden crear y preparar una entrega, que comprueba la segmentación y la personalización, pero el envío y la programación permanecen en Campaign.

* **¿Puedo cambiar mis datos sin mi aprobación?**

  No. Cualquier cosa que escriba en Campaign le pedirá primero su aprobación, y los permisos de Campaign se aplicarán a cada acción.

* **¿Dónde puedo encontrar la lista completa de habilidades y herramientas de Campaign?**

  Ver [Casos de uso de chat con compañeros: Campaign](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}.
