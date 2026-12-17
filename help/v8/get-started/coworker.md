---
title: Compañero en la web de Campaign
description: Descubra qué es Adobe Coworker, cómo funciona con Adobe Campaign Web y cómo empezar
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: e2a28ef3-b673-40db-b554-386f112d2d01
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
source-wordcount: '444'
ht-degree: 1%
---
# Compañero en la web de Campaign {#ai-features}

>[!BEGINSHADEBOX]

**En esta página:** Descubra qué es Adobe Coworker, cómo funciona con Adobe Campaign y cómo empezar. A continuación, busque dónde abrir Compañero de trabajo, qué puede pedirle que haga, qué indicaciones para empezar y qué protecciones le mantienen en control.

>[!ENDSHADEBOX]

Adobe Coworker es la experiencia de conversación de Adobe para el trabajo de experiencia del cliente. En Campaign Web, se describe lo que se necesita en el lenguaje cotidiano y el colaborador busca, crea, comprueba e informa sobre objetos de Campaign reales, como flujos de trabajo, envíos, informes y el modelo de datos. Solicita su aprobación antes de que cambie algo.

El compañero se conecta a la instancia de Campaign a través del servidor MCP de Campaign y siempre trabaja con su propio inicio de sesión de Adobe y permisos de Campaign.

## Navegación rápida {#quick-navigation}

Utilice estos vínculos agrupados para ir al tema que necesita:

* **Inteligencia artificial aplicada a la conversación y Compañero de trabajo:** [Acerca de Compañero de trabajo](#about-cx-coworker), [Cómo funciona](#how-it-works), [Introducción](#get-started), [Acceder a Compañero de trabajo](coworker-access.md)
* **Habilidades:** [Lo que puedes hacer](coworker-what-you-can-do.md), [Mensajes sugeridos](coworker-what-you-can-do.md#suggested-prompts), [Ejemplo: de idea a correo electrónico de oferta](coworker-what-you-can-do.md#example)
* **Control y seguridad:** [Protecciones integradas](coworker-guardrails.md#guardrails), [Ámbito actual](coworker-guardrails.md#scope)
* **Ayuda:** [Preguntas frecuentes](coworker-guardrails.md#faq)

## Acerca de Coworker {#about-cx-coworker}

Coworker es la experiencia de conversación de Adobe que se integra con sus aplicaciones empresariales para ayudarle a trabajar de forma más eficiente, automatizando la experiencia del cliente y los flujos de trabajo de marketing en sus aplicaciones de Adobe. En lugar de ejecutar los pasos de configuración manuales de uno en uno, se describe un objetivo empresarial en lenguaje natural y el colaborador planifica, ejecuta y valida el trabajo.

Obtenga más información en la documentación de Coworker:

* [Empiece a usar el chat de compañeros](https://experienceleague.adobe.com/en/docs/coworker/content/chat/ui-guide){target="_blank"}; aprenda a acceder al chat de compañeros y navegar por él, y averigüe dónde está disponible cada experiencia.
* [Casos de uso de chat con compañeros](https://experienceleague.adobe.com/en/docs/coworker/content/chat/use-cases/workflows#campaign-v8){target="_blank"}: todas las habilidades de Campaign, las herramientas subyacentes y los mensajes de ejemplo.

## Funcionamiento {#how-it-works}

El servidor MCP de Campaign conecta los asistentes de IA, como el Compañero de trabajo, directamente con la instancia de Adobe Campaign.

1. Hace una pregunta o describe una tarea en el lenguaje cotidiano.
1. El compañero envía la solicitud al servidor MCP de Campaign, que la convierte en acciones de Campaign seguras.
1. El servidor MCP de Campaign ejecuta estas acciones en la instancia de Campaign (flujos de trabajo, envíos, informes, modelo de datos) y devuelve el resultado a Coworker.

Todo se ejecuta en su propia instancia. Cada acción se realiza con el inicio de sesión de Adobe y sus propios permisos de Campaign, por lo que solo puede ver y hacer lo que ya puede ver y hacer en Campaign.

## Introducción {#get-started}

1. **Conectar:** El compañero muestra las instancias de Campaign a las que puede acceder.
1. **Explorar:** Comience con preguntas: ¿qué se está ejecutando, qué ha fallado, cómo funcionó?
1. **Generar:** flujos de trabajo de borrador y envíos, y aprobar cada cambio.
