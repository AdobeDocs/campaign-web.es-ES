---
audience: end-user
title: Informes de envío push
description: Obtenga información sobre cómo acceder y utilizar los informes de envío push
exl-id: 4187b553-8de7-40f4-8f30-f62e43323862
TQID: 'https://experienceleague.adobe.com/guXWmt9-cw6X5O897TQ9iZR4e7QccWG9iI-OK6XEIDQ'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '611'
ht-degree: 37%
---
# Informes de envío push {#push-report}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_sending_push"
>title="Envío de creación de informes"
>abstract="La pestaña **Envío** dentro del informe proporciona una perspectiva detallada de las interacciones de los visitantes con los envíos y cualquier posible error que hayan encontrado."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a leer las métricas de información general de las entregas push, analizar la población objetivo e interpretar las estadísticas generales para que pueda seguir las notificaciones, los errores y las cuarentenas correctos de una entrega individual.

>[!ENDSHADEBOX]

El **informe de envío push** proporciona información general detallada sobre el canal push y proporciona datos específicos e información exhaustiva. Proporciona información completa sobre el rendimiento, la eficacia y los resultados de cada envío.

## Resumen de push {#push-summary}

### Información general sobre el envío {#push-delivery-overview}

>[!CONTEXTUALHELP]
>id="acw_push_report_overview"
>title="Resumen de envío push"
>abstract="La **Información general del envío push** ofrece una amplia descripción general del envío push, que proporciona perspectivas amplias y datos específicos. Proporciona información completa sobre el rendimiento, la eficacia y los resultados de su envío."

El informe **[!UICONTROL Resumen de entrega]** proporciona indicadores clave de rendimiento (KPI) que proporcionan información detallada sobre cómo los visitantes interactúan con los mensajes push.

![Esta captura de pantalla muestra el informe Resumen de entrega, que proporciona KPI sobre la participación de los visitantes con los mensajes push.](assets/reporting_push_3.png){zoomable="yes"}

+++Obtenga más información sobre las métricas de informes de envío push.

* **[!UICONTROL Total de mensajes enviados]**: Número total de mensajes procesados durante la preparación de la entrega.
* **[!UICONTROL Entregado]**: número de mensajes enviados correctamente en relación con el número total de mensajes enviados.
* **[!UICONTROL Clics]**: Número total de destinatarios que interactuaron con el mensaje push.
* **[!UICONTROL Errores]**: Número total de errores que se produjeron durante una entrega para evitar que se enviara a los perfiles.

+++

### Población de destino {#push-delivery-targeted-population}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_targeted_population"
>title="Población de destino de los mensajes push"
>abstract="El gráfico y la tabla **Población de destino** muestran los datos relativos a su público de mensajería push: mensajes a enviar y las exclusiones."

El gráfico y la tabla **Población de destino** muestran datos relativos a su audiencia: mensajes para enviar y exclusiones. Las métricas se detallan a continuación.

![Esta captura de pantalla muestra el gráfico y la tabla de población objetivo, que muestran datos sobre los mensajes que se van a enviar y las exclusiones.](assets/reporting_push_4.png){zoomable="yes"}

+++Obtenga más información sobre las métricas de informes de envío push.

* **[!UICONTROL Para entregar]**: Número total de mensajes procesados durante la preparación de la entrega.
* **[!UICONTROL Exclusiones]**: número de perfiles que se han excluido del análisis.

+++

### Estadísticas generales {#push-delivery-overall}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_overall_stats"
>title="Estadísticas generales de mensajería push"
>abstract="El informe **Estadísticas generales** presenta datos para las notificaciones push enviadas: éxito, errores y cuarentenas."

El informe **Estadísticas generales** presenta datos para las notificaciones push enviadas: éxito, errores y cuarentenas. Las métricas se detallan a continuación.

![Esta captura de pantalla muestra el informe Estadísticas generales, que presenta datos sobre el éxito, los errores y las cuarentenas de las notificaciones push enviadas.](assets/reporting_push_5.png){zoomable="yes"}

+++Obtenga más información sobre las métricas de informes de envío push.

* **[!UICONTROL Éxito]**: número de mensajes procesados correctamente.
* **[!UICONTROL Errores]**: Número total de errores que se produjeron durante la entrega para evitar que los mensajes se enviaran a determinados perfiles.
* **[!UICONTROL Nueva cuarentena]**: número de perfiles que se han excluido y agregado a la cuarentena.

+++

### Exclusiones {#push-delivery-exclusions}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_push_exclusions"
>title="Exclusiones push"
>abstract="El gráfico y la tabla **Exclusiones** muestran los distintos motivos que impedían que los perfiles de usuario, que se excluyeron de los perfiles de destino, recibieran el mensaje."

El gráfico y la tabla **[!UICONTROL Exclusiones]** muestran los distintos motivos que impedían que los perfiles de usuario, que se excluyeron de los perfiles de destino, recibieran el mensaje. Las reglas de exclusión se detallan en la [documentación de Campaign v8 (consola)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=es#push-error-types){_blank}.

![Esta captura de pantalla muestra el gráfico y la tabla Exclusiones, que muestran motivos que impiden que los perfiles de usuario excluidos reciban mensajes.](assets/reporting_push_6.png){zoomable="yes"}

## Rendimiento del envío {#delivery-throughput}

>[!CONTEXTUALHELP]
>id="acw_delivery_reporting_throughput_push"
>title="Informe de rendimiento del envío"
>abstract="El informe Rendimiento del envío presenta información detallada sobre el rendimiento del envío de toda la plataforma dentro de un período de tiempo especificado."

El informe **Rendimiento del envío** presenta información detallada sobre el rendimiento del envío de toda la plataforma en un período de tiempo especificado. La métrica principal utilizada para medir la velocidad de envío de mensajes es el número de mensajes enviados por hora.

![Esta captura de pantalla muestra el informe Rendimiento de entrega, que proporciona detalles sobre la velocidad de entrega de mensajes de la plataforma dentro de un intervalo de tiempo especificado.](assets/reporting_push_2.png){zoomable="yes"}