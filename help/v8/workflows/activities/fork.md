---
audience: end-user
title: Uso de la actividad de flujo de trabajo Tenedor
description: Aprenda a utilizar la actividad de flujo de trabajo Tenedor
exl-id: 5c7ff58b-5504-4b8e-879f-44754b7dcf8a
TQID: 'https://experienceleague.adobe.com/a6KZ9gWNyGRY2D5vYKVJ-MP6WB4H-weR5RZTMbD71vA'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 39%
---
# Bifurcación (Fork) {#fork}

>[!CONTEXTUALHELP]
>id="acw_orchestration_fork"
>title="Actividad de bifurcación"
>abstract="La actividad **Tenedor** permite crear transiciones salientes para iniciar varias actividades al mismo tiempo."

>[!CONTEXTUALHELP]
>id="acw_orchestration_fork_transitions"
>title="Transiciones de la actividad de bifurcación"
>abstract="De forma predeterminada, se crean dos transiciones con una actividad de **bifurcación**. Haga clic en el botón **Añadir transición** para definir una transición de salida adicional e introducir su etiqueta."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a crear ramas de flujo de trabajo simultáneas con una actividad de bifurcación, agregar y etiquetar transiciones salientes y siga ejemplos ejecutando consultas o enviando correos electrónicos y SMS simultáneamente para ejecutar tareas en paralelo.

>[!ENDSHADEBOX]

La actividad **Fork** es una actividad de **control de flujo**. Permite crear transiciones de salida para el inicio de varias actividades simultáneamente.

También puede crear una rama independiente con el botón de barra de herramientas **Agregar rama** (**+**). Consulte [Organizar actividades](../orchestrate-activities.md#toolbar).

## Configuración de la actividad Fork {#fork-configuration}

Siga estos pasos para configurar la actividad **Tenedor**:

![Captura de pantalla de configuración de actividad de ramificación de flujo de trabajo](../assets/workflow-fork.png)

1. Añada una actividad **Tenedor** al flujo de trabajo.
1. Haga clic en **Agregar transición** para añadir una nueva transición saliente. De forma predeterminada, se definen dos transiciones.
1. Añada una etiqueta a cada transición.

## Ejemplo {#fork-example}

En el ejemplo siguiente, se usan dos actividades **Fork**:

* Uno antes de las dos consultas, para ejecutarlas simultáneamente.
* Uno después de la intersección, para enviar un correo electrónico y un SMS al mismo tiempo a la población de destino.

![Captura de pantalla de ejemplo de ramificación de flujo de trabajo](../assets/workflow-fork-example.png)
