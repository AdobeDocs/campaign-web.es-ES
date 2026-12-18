---
audience: end-user
title: Informes de campaña para el canal de correo postal
description: Comprender los informes de campaña del canal de correo directo
exl-id: 7817d4c5-1f97-4b17-8a5f-f1a5b8701fe9
TQID: 'https://experienceleague.adobe.com/QKxR-bOuqjwx6Rmn0ncEESNE-A1-1yH2bDFPhzfDPXE'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '609'
ht-degree: 18%
---
# Informes de campaña para canales de envío externos {#campaign-reports-direct-mail}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a analizar el rendimiento de las campañas de correo postal a través de las métricas de información general de entrega, las estadísticas de audiencia inicial y los resultados de ejecución, y a reutilizar el mismo informe para el centro de llamadas y los canales externos personalizados.

>[!ENDSHADEBOX]

Cada informe de campaña se divide en diferentes widgets que detallan el éxito y los errores de la campaña. A continuación se describen los informes y las métricas de los canales de envío externos. Obtenga información sobre cómo acceder a sus informes de campaña en [esta página](campaign-reports.md).

El siguiente informe se describe en el contexto del correo postal. También está disponible para el centro de llamadas y para canales externos personalizados.

## Resumen de entregas {#delivery-summary-direct}

### Información general sobre el envío {#delivery-overview-direct}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_delivery_overview_direct_mail"
>title="Información general sobre el envío"
>abstract="La **Información general de entrega** presenta métricas clave de rendimiento (KPI) que ofrecen información exhaustiva sobre la interacción de los visitantes con cada envío de correo directo. Las métricas se describen a continuación."

La **[!UICONTROL descripción general de la entrega]** presenta métricas clave de rendimiento (KPI), que ofrecen una perspectiva detallada de la interacción de los visitantes con cada entrega de correo directo. Las métricas se describen a continuación.

![Información general sobre las métricas de envío de campañas de correo directo](assets/direct-mail-campaign-overview.png){zoomable="yes"}{align="center"}

+++Más información sobre las Métricas de información general de entrega.

* **[!UICONTROL Mensajes para entregar]**: Número total de mensajes procesados durante la preparación de la entrega.

* **[!UICONTROL Entregado]**: número de mensajes enviados correctamente en relación con el número total de mensajes enviados.

* **[!UICONTROL Errores]**: Errores totales acumulados durante el envío y el procesamiento automático de devoluciones en relación con el número total de mensajes enviados.

* **[!UICONTROL Clics totales]**: Número total de destinatarios diferentes que hicieron clic en una entrega al menos una vez.

+++

### Estadísticas de público destinatario inicial {#delivery-summary-direct-initial-target}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_target_audience_direct_mail"
>title="Estadísticas de público destinatario inicial"
>abstract="Los datos del destinatario y la información del mensaje se muestran en el gráfico **Estadísticas de público destinatario inicial**, que refleja el análisis de preparación de envíos."

La tabla **[!UICONTROL Estadísticas iniciales de audiencias de destino]** muestra datos relacionados con sus destinatarios. Las métricas se calculan durante la preparación de la entrega y muestran la audiencia inicial, el número de mensajes que se van a enviar y el número de destinatarios excluidos.

![Estadísticas de la audiencia de destinatario inicial para campañas de correo directo](assets/direct-mail-campaign-target-audience.png){zoomable="yes"}

+++Más información sobre las Métricas de estadísticas de audiencia de destinatario inicial.

* **[!UICONTROL Audiencia inicial]**: Número total de destinatarios objetivo.

* **[!UICONTROL Mensaje para entregar]**: Número total de mensajes que se enviarán después de la preparación del envío.

* **[!UICONTROL Rechazado por reglas]**: Número total de direcciones ignoradas durante el análisis al aplicar reglas, como direcciones que faltan, direcciones en cuarentena o direcciones en una lista de bloqueados de la.

+++

### Estadísticas de ejecución {#delivery-summary-direct-exec-stats}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_execution_statistics_direct_mail"
>title="Estadísticas de envío"
>abstract="La tabla **Estadísticas de ejecución** detalla el éxito de su envío de correo directo y los errores que se han producido."

![Estadísticas de ejecución para campañas de correo directo](assets/direct-mail-campaign-exec.png)

La tabla **[!UICONTROL Execution statistics]** proporciona un desglose del éxito de cada entrega de correo directo, con las métricas detalladas que se describen a continuación.

+++Más información sobre las Métricas de estadísticas de envío.

* **[!UICONTROL Mensaje para entregar]**: Número total de mensajes que se enviarán después de la preparación del envío.

* **[!UICONTROL Éxito]**: número de mensajes procesados correctamente, en relación con el número de mensajes que se van a enviar.

* **[!UICONTROL Errores]**: Errores totales acumulados durante las entregas y el procesamiento automático de los rechazos en relación con el número de mensajes que se van a enviar.

* **[!UICONTROL Nuevas cuarentenas]**: Número total de direcciones en cuarentena después de un envío fallido (por ejemplo, usuario desconocido, dominio no válido) en relación con el número de mensajes que se van a enviar.

+++

### Flujos de clics generados {#click-streams}

>[!CONTEXTUALHELP]
>id="acw_campaign_reporting_clicks_direct_mail"
>title="Flujos de clics generados"
>abstract="La tabla **Flujos de clics generados** muestra los datos disponibles en relación con la interacción de los destinatarios con el envío."

![Datos de flujo de clics para campañas de correo directo](assets/direct-mail-campaign-clicks.png){zoomable="yes"}{align="center"}

La tabla **Flujos de clics generados** ilustra las razones que impidieron que los perfiles de usuario, excluidos de los perfiles de destino, recibieran el mensaje.

+++Obtenga más información sobre las métricas de flujos de clics generados.

* **[!UICONTROL Clics únicos]**: Número total de destinatarios diferentes que hicieron clic en un envío al menos una vez.

* **[!UICONTROL Clics totales]**: Número total de clics en los vínculos de los envíos.

* **[!UICONTROL Reactividad]**: la proporción del número de destinatarios objetivo que hicieron clic en una entrega en relación con el número estimado de destinatarios objetivo que abrieron una entrega.

+++
