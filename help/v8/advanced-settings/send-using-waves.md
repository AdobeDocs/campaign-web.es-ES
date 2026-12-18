---
audience: end-user
title: Envío mediante olas
description: Obtenga más información sobre la configuración de envíos en Campaign Web
feature: Email
exl-id: d4cd5fe5-f9ac-44ac-a961-ae45131aeb3e
TQID: 'https://experienceleague.adobe.com/Pfhv5YT7hzeM-rEPpa0Brj0ir4PfB2IarnIsHhhPgcU'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 50d1fd2e-0fc9-5627-bbc9-02dbc9d15e08
    internal-label: Email
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '882'
ht-degree: 35%
---
# Envío mediante olas {#send-using-waves}

>[!CONTEXTUALHELP]
>id="acw_deliveries_waves_definition"
>title="División de los envíos en varios lotes"
>abstract="En lugar de enviar grandes volúmenes de mensajes al mismo tiempo, defina olas para dividir los envíos en varios lotes. Se pueden configurar varias olas del mismo tamaño o definir un calendario para que se envíen las distintas olas."

>[!CONTEXTUALHELP]
>id="acw_deliveries_waves_size"
>title="Definición del tamaño de cada ola"
>abstract="Debe introducir un tamaño para todas las olas que vaya a añadir. Introduzca un valor numérico (número de mensajes para cada ola) o un porcentaje (0-100 %)."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a dividir un envío de correo electrónico en lotes programando olas del mismo tamaño o siguiendo un calendario, para que pueda equilibrar la carga en lugar de enviar volúmenes altos a la vez.

>[!ENDSHADEBOX]

Para equilibrar la carga, puede dividir los envíos de correo electrónico en varios lotes. Configure el número de lotes y su proporción con respecto a todo el envío, así como el intervalo entre dos olas.

>[!NOTE]
>
>Solo se puede definir el tamaño y el retraso entre dos olas consecutivas. No se pueden ajustar los criterios de selección de destinatarios para cada ola.

Para realizar envíos mediante olas, siga los pasos a continuación.

1. Abra [configuración de envío](delivery-settings.md#retries).

1. Vaya a la sección **[!UICONTROL Envío]**.

1. Select la opción **[!UICONTROL Enviar usando múltiples ondas]**.

1. Para configurar las olas, se puede:

   * [Programar varias olas del mismo tamaño](#waves-same-size)
   * [Programar las olas de acuerdo con un calendario](#waves-calendar)

1. Prepare y realice la entrega de la forma habitual. [Más información](../msg/gs-deliveries.md)

   >[!CAUTION]
   >
   >Asegúrese de que las últimas olas no superen la fecha límite de entrega definida en la pestaña [Validez](delivery-settings.md#validity); de lo contrario, es posible que algunos mensajes no se envíen. Una regla de control de tipología específica, **[!UICONTROL Verificación de programación de ondas]**, garantiza que la última ola se programe antes del límite de validez de la entrega. Obtenga más información acerca de las reglas de control en la [documentación de Campaign v8 (consola de cliente)](https://experienceleague.adobe.com/docs/campaign/automation/campaign-optimization/control-rules.html?lang=es).
   >
   >Al configurar las últimas olas, se debe dejar un margen suficiente para realizar reintentos. [Más información](delivery-settings.md#retries)
   >
   >Las olas se programan desde la fecha de contacto de la entrega. Si la entrega se inicia después del tiempo planificado de algunas olas, esas olas se envían juntas en lugar de espaciarse.

1. Para supervisar tus envíos, ve a [registros de envío](../monitor/delivery-logs.md). Se pueden ver los envíos que ya se han realizado en las olas procesadas (**[!UICONTROL Enviar]** estado) y las que se envían en las olas restantes (estado **[!UICONTROL Pendiente]**).

## Programar varias olas del mismo tamaño {#waves-same-size}

Si selecciona esta opción, todas las olas tienen el mismo tamaño (excepto la última) y el retardo entre cada ola es siempre el mismo.

![Ejemplo de olas con el mismo tamaño](assets/waves-same-size.png){zoomable="yes"}

* Especifique el tamaño de todas las olas en las que divide la entrega. Puede introducir un porcentaje o un valor numérico. Solo la última ola puede variar en tamaño, ya que debe incluir el número restante de mensajes.

  Por ejemplo, si escribe **[!UICONTROL 30%]** en el campo **[!UICONTROL Tamaño de las olas]**, las tres primeras olas representan el 30% de todos los mensajes incluidos en la entrega y la cuarta representa el 10% restante.

* En la sección **[!UICONTROL Intervalo]**, especifique el retardo entre el inicio de dos olas consecutivas. Por ejemplo, si escribe **[!UICONTROL 2 días]**, la primera ola comienza inmediatamente, la segunda ola comenzará en dos días, la tercera ola en cuatro días, etc.

Un caso de uso común para utilizar varias olas del mismo tamaño es con un centro de llamadas involucrado. Al administrar una campaña de lealtad por teléfono, su organización tiene una capacidad limitada para procesar la cantidad de llamadas a los suscriptores.

Al usar olas, restringimos el número de mensajes a 20 por día, es decir, la capacidad de procesamiento diaria de un centro de llamadas.

Para ello, seleccione la opción **[!UICONTROL Programar múltiples ondas del mismo tamaño]**. Escriba **[!UICONTROL 20]** como tamaño de olas y **[!UICONTROL 1 día]** en el campo **[!UICONTROL Intervalo]**.

![Ejemplo de olas para el procesamiento del centro de llamadas](assets/waves-call-center.png){zoomable="yes"}

## Programar las olas de acuerdo con un calendario {#waves-calendar}

Si selecciona esta opción, defina el día/hora de inicio de cada ola que esté enviando, así como el tamaño de cada ola.

* En los campos **[!UICONTROL Iniciar]**, especifique el retardo entre el inicio de dos olas consecutivas.

* En la columna **[!UICONTROL Tamaño]**, introduzca un número fijo o un porcentaje.

Añada tantas olas como sea necesario. Reordene según sus necesidades.

>[!NOTE]
>
>Si utiliza porcentajes, el total de todas las olas no debe superar el 100%.

En el ejemplo siguiente, la primera ola representa el 25 % del número total de mensajes incluidos en la entrega y se inicia inmediatamente. Las dos olas siguientes completan la entrega y se establecen para comenzar a intervalos de seis horas.

![Ejemplo de olas programadas por el calendario](assets/waves-calendar.png){zoomable="yes"}

Un caso de uso común para utilizar varias olas según un calendario es durante el proceso de aceleración.

Cuando se envían correos electrónicos utilizando una plataforma nueva, los proveedores de servicios de Internet (ISP) sospechan de las direcciones IP desconocidas. Si se envían, de repente, grandes volúmenes de correos electrónicos, los ISP suelen marcarlos como correo no deseado.

Para evitar que se lo considere correo no deseado, aumente progresivamente el volumen enviado mediante el uso de olas. Esto garantiza un desarrollo fluido de la fase de inicio y reduce la tasa general de direcciones no válidas.

Para hacer esto, seleccione la opción **[!UICONTROL Programar ondas según un calendario]**. Por ejemplo, defina la primera ola en 10 %, la segunda en 15 %, la tercera en 20 %, etc.

![Ejemplo de olas para el proceso de aceleración](assets/waves-ramp-up.png){zoomable="yes"}