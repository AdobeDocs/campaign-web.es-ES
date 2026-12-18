---
audience: end-user
title: Informes globales del canal push
description: Comprensión de los informes globales del canal push
exl-id: 829a9b68-5c41-47dd-843c-412b6d255e8b
TQID: 'https://experienceleague.adobe.com/mN4wAht0Rsnz0qIpxfuvoT0TvQsbC6GC9vy7i24rZrk'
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
source-wordcount: '658'
ht-degree: 21%
---
# Informes globales del canal push {#campaign-reports-push}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a leer las métricas de resumen de envíos push en todo el canal, analizar los datos de audiencias objetivo e interpretar las estadísticas de envío para que pueda seguir las notificaciones, los errores y las cuarentenas correctos de la instancia.

>[!ENDSHADEBOX]

Los informes globales proporcionan a los usuarios una visión general completa de las métricas de tráfico y participación a nivel de canal.

Vaya al menú **[!UICONTROL Informes]** dentro de la sección **[!UICONTROL Informes]**. Puede filtrar los datos según la fecha, la carpeta o las reglas del informe. [Más información](global-reports.md)

## Resumen de entregas {#delivery-summary-push}

### Información general sobre el envío {#delivery-overview-push}

>[!CONTEXTUALHELP]
>id="acw_push_global_report_overview"
>title="Resumen de envío push"
>abstract="Los indicadores clave de rendimiento (KPI) de la **Información general sobre el envío** push proporcionan un examen exhaustivo de las entregas push, con información detallada y datos específicos. Proporciona detalles completos sobre el rendimiento, la eficacia y los resultados de los envíos."

El informe **[!UICONTROL Información general de entrega]** proporciona indicadores clave de rendimiento (KPI) que proporcionan información detallada sobre cómo los visitantes interactúan con cada envío de notificaciones push. Las métricas se detallan a continuación.

![Métricas de resumen de envíos que muestran KPI relacionados con el rendimiento de las notificaciones push.](assets/global_report_push_delivery_overview.png){zoomable="yes"}

+++Más información sobre las Métricas de información general de entrega.

* **[!UICONTROL Mensajes para entregar]**: Número total de mensajes procesados durante la preparación de la entrega.

* **[!UICONTROL Entregado]**: número de mensajes enviados correctamente en relación con el número total de mensajes enviados.

* **[!UICONTROL Clics totales]**: Número total de destinatarios diferentes que hicieron clic en una entrega al menos una vez.

* **[!UICONTROL Errores]**: Total de errores acumulados durante el envío y el procesamiento automático de devoluciones en relación con el número total de mensajes enviados.

+++

### Público objetivo {#delivery-summary-push-initial-target}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_push_targeted_audience"
>title="Población de destino de los mensajes push"
>abstract="El gráfico y la tabla **Población de destino** muestran los datos relativos a su público de mensajería push y presentan información acerca de los mensajes que se van a enviar y las exclusiones."

La tabla y el gráfico de **[!UICONTROL Audiencia objetivo]** presentan datos relacionados con sus destinatarios para cada envío de notificación push enviado. Las métricas se detallan a continuación.

![Métricas de audiencia segmentadas que muestran datos relacionados con los destinatarios y exclusiones para las notificaciones push.](assets/global_report_push_targeted_audience.png){zoomable="yes"}

+++Más información sobre las Métricas de audiencia segmentadas.

* **[!UICONTROL Audiencia objetivo]**: Número total de destinatarios objetivo.

* **[!UICONTROL Mensaje para entregar]**: Número total de mensajes que se enviarán después de la preparación del envío.

* **[!UICONTROL Exclusión]**: número total de direcciones omitidas durante el análisis al aplicar reglas: dirección que falta, en cuarentena, en lista de bloqueados de la y motivos similares.

+++

### Estadísticas de envío {#delivery-summary-push-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_push_delivery_stats"
>title="Estadísticas de mensajería push"
>abstract="El informe **Estadísticas generales** presenta datos para las notificaciones push enviadas, incuidos sobre éxito, errores y cuarentenas."

La tabla **[!UICONTROL Delivery statistics]** detalla el éxito de cada envío de notificación push. Las métricas se detallan a continuación.

![Métricas de estadísticas de envío que muestran tasas de éxito, errores y cuarentenas para notificaciones push.](assets/global_report_push_delivery_statistics.png){zoomable="yes"}

+++Más información sobre las Métricas de estadísticas de envío.

* **[!UICONTROL Mensajes totales]**: Número total de mensajes que se enviarán después de la preparación de la entrega.

* **[!UICONTROL Éxito]**: número de mensajes procesados correctamente en relación con el número de mensajes que se van a enviar.

* **[!UICONTROL Errores / Devoluciones]**: Número total de errores acumulados durante las entregas y el procesamiento automático de los rechazos en relación con el número de mensajes que se van a enviar.

* **[!UICONTROL Nuevas cuarentenas]**: Número total de direcciones en cuarentena después de un envío fallido (registro no válido, rechazo de mensaje, error de carga útil y motivos similares) en relación con el número de mensajes que se van a enviar.

  Los tipos de error de notificaciones push se enumeran en [Adobe Campaign v8 (consola de cliente)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=es#push-error-types){target="_blank"}.

+++

### Causas de exclusión {#causes-exclusion}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_push_exclusion"
>title="Causas de exclusión de notificaciones push"
>abstract="El gráfico y la tabla **Causas de exclusión** ilustran los diversos motivos que impidieron que los perfiles de usuario recibieran las notificaciones push."

El gráfico y la tabla **[!UICONTROL Causas de exclusión]** muestran los motivos que impidieron que los perfiles de usuario, que se excluyeron de los perfiles de destino, recibieran el mensaje.

Los tipos de error de notificaciones push se enumeran en [Adobe Campaign v8 (consola de cliente)](https://experienceleague.adobe.com/docs/campaign/campaign-v8/send/failures/delivery-failures.html?lang=es#push-error-types){target="_blank"}.

## Rendimiento del envío {#delivery-throughput-sms}

>[!CONTEXTUALHELP]
>id="acw_global_reporting_throughput_push"
>title="Informe de rendimiento del envío"
>abstract="El informe **Rendimiento del envío** presenta información detallada sobre el rendimiento del envío de notificaciones push de toda la plataforma dentro de un período de tiempo especificado."

![Métricas de rendimiento del envío que muestran tasas de éxito y error para las notificaciones push durante un período especificado.](assets/global_report_push_delivery_throughput.png){zoomable="yes"}

El informe **[!UICONTROL Rendimiento de entrega]** ofrece una visión completa de la eficacia del sistema de entrega de notificaciones push, con un resumen detallado de las tasas de éxito y error durante un periodo especificado.