---
audience: end-user
title: Uso de la actividad de flujo de trabajo Esperar
description: Aprenda a utilizar la actividad de flujo de trabajo Esperar
exl-id: 970953a1-0091-477c-9f52-596af3a8857d
TQID: 'https://experienceleague.adobe.com/pe-T3-3w5HaS0pNOZITNC1YS5hiJpj3H3P1eM0GmXb8'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '224'
ht-degree: 38%
---
# Espera {#wait}

>[!CONTEXTUALHELP]
>id="acw_orchestration_wait"
>title="Actividad Esperar"
>abstract="La actividad **Esperar** se utiliza para retrasar la transición de una actividad a otra."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a insertar un retraso entre las actividades de flujo de trabajo con Esperar, establezca su duración y unidad de tiempo y siga un ejemplo enviando un SMS después de una invitación por correo electrónico para que los mensajes lleguen a los destinatarios en el momento adecuado.

>[!ENDSHADEBOX]

La actividad **Esperar** es una actividad de **Control de flujo**. Permite que transcurra un cierto tiempo entre la ejecución de dos actividades. Por ejemplo, se puede utilizar para esperar varios días después de una actividad de entrega de correo electrónico y, a continuación, analizar las aperturas y los clics generados durante este periodo antes de realizar operaciones de seguimiento, como enviar un correo electrónico de recordatorio o crear una audiencia.

## Configuración {#wait-configuration}

Siga estos pasos para configurar la actividad **Esperar**:

1. Añadir una actividad **Esperar** en el flujo de trabajo.

1. Especifique la **Duración** de la espera entre las transiciones entrantes y salientes.

1. Select la unidad de tiempo en el campo **Periodos**: segundos, minutos, horas o días.

## Ejemplo {#wait-example}

El siguiente ejemplo ilustra la actividad **Esperar** en un caso de uso típico. Se envía una invitación por correo electrónico a un evento. Después de 24 horas, se envía un SMS a la misma población.

![Ejemplo de un flujo de trabajo que utiliza la actividad Espera para enviar un SMS 24 horas después de una invitación por correo electrónico.](../assets/workflow-wait-example.png)