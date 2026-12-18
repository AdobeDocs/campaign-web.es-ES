---
audience: end-user
title: Acerca de los flujos de trabajo solo de lectura
description: Descubra por qué los flujos de trabajo están en modo de solo lectura
exl-id: 5eaffe2c-7a9c-4508-8dd1-495cfcf99c59
TQID: 'https://experienceleague.adobe.com/7yCq55pTgMBqdDxeRXmvHeVQLeGCFUIaxCUcdJlmYik'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '335'
ht-degree: 13%
---
# Acerca de los flujos de trabajo solo de lectura {#readonly-workflows}

>[!CONTEXTUALHELP]
>id="acw_wf_read_only_canvas"
>title="Este flujo de trabajo es de solo lectura"
>abstract="No puede editar este flujo de trabajo debido a sus derechos o al tipo de flujo de trabajo."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a trabajar con flujos de trabajo de campañas de solo lectura y flujos de trabajo técnicos integrados, encuentre sus limitaciones de acceso e identifique qué acciones de pausa y detención siguen estando disponibles, para que sepa qué puede hacer con cada tipo.

>[!ENDSHADEBOX]

Algunos flujos de trabajo son de solo lectura. Los flujos de trabajo técnicos integrados siempre son de solo lectura, pero esta restricción también se puede aplicar a otros tipos de flujos de trabajo.

Es posible que los usuarios de Campaign tengan acceso restringido a los datos de Adobe Campaign. Un administrador de Campaign puede otorgarles el derecho de ver ciertas funciones, pero no de editarlas o modificarlas. Los permisos de usuario sobre los datos son esenciales para garantizar la seguridad de los datos y los procesos. Obtenga más información acerca de la administración de permisos en Campaign en [esta sección](../get-started/permissions.md).

Cuando un flujo de trabajo está en modo de solo lectura:

* La mención **[!UICONTROL Solo lectura]** aparece cerca del botón **[!UICONTROL Configuración]**.
* No se puede acceder a los botones de acción.

![Interfaz de flujo de trabajo de solo lectura que muestra el botón de configuración y los botones de acción deshabilitados.](assets/readonly-workflow.png){zoomable="yes"}

Los usuarios no pueden editar nada en un flujo de trabajo de solo lectura. No se les permite cambiar la configuración de las actividades.

![Interfaz de programador en modo de solo lectura, que muestra las opciones de configuración deshabilitadas.](assets/scheduler-readonly.png){zoomable="yes"}

Los usuarios no pueden eliminar el flujo de trabajo.

![Interfaz que muestra derechos restringidos para eliminar flujos de trabajo.](assets/readonly-rights.png){zoomable="yes"}

## Tipos de flujos de trabajo de solo lectura {#readonly-workflow-types}

Según el tipo de flujo de trabajo, el modo de solo lectura puede variar.

### Flujos de trabajo de la campaña {#readonly-campaign-wf}

En un flujo de trabajo de campaña de solo lectura, el usuario no puede acceder al botón de monitorización.

![Interfaz de flujo de trabajo de Campaign en modo de solo lectura, que muestra las opciones de supervisión deshabilitadas.](assets/readonly-campaign-workflow.png){zoomable="yes"}

### Flujos de trabajo técnicos {#readonly-tech-wf}

Los flujos de trabajo técnicos integrados son de solo lectura para todos los usuarios de Campaign, incluidos los administradores. Sin embargo, los usuarios pueden **pausar** o **detenerlos** si es necesario. Estas son las únicas acciones permitidas.

![Interfaz técnica de flujo de trabajo en modo de solo lectura, que muestra opciones para pausar o detener flujos de trabajo.](assets/readonly-technical-workflow.png){zoomable="yes"}

Obtenga más información acerca de los flujos de trabajo técnicos en [esta sección](https://experienceleague.adobe.com/es/docs/campaign/automation/workflows/introduction/wf-type/technical-workflows).