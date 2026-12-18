---
audience: end-user
title: Trabajar con actividades de flujos de trabajo
description: Aprenda a trabajar con las actividades de flujo de trabajo
exl-id: 6ba3bcfd-84eb-476c-837d-5aa473b820cd
TQID: 'https://experienceleague.adobe.com/Yt-mvqKULJIMshitpuuU03U7Dl2m0DnhWoP8kdBoaUI'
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
  - id: a658c786-869b-4194-a780-2594d663adda
    internal-label: Data management
subfeature_v2:
  - id: d1110311-2ca4-442b-be37-088a6db845ee
    internal-label: Data Management activities
  - id: fcb46c0f-76e1-48bc-9dd0-fcf9d97526cf
    internal-label: Workflows
topic_v2:
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '655'
ht-degree: 17%
---
# Acerca de las actividades de flujo de trabajo {#workflow-activities}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a elegir entre actividades de segmentación para operaciones de audiencia, actividades de administración de datos para manipular datos de población y actividades de control de flujo y canal para mensajería, de modo que pueda elegir el bloque de creación correcto para cada flujo de trabajo.

>[!ENDSHADEBOX]

Las actividades de flujo de trabajo se agrupan en tres categorías. Dependiendo del contexto, las actividades disponibles pueden diferir.

Todas las actividades se detallan en las secciones siguientes:

* [Actividades de segmentación y administración de datos](#targeting)
* [Actividades del canal](#channel)
* [Actividades de control de flujo](#flow-control)

![Resumen de actividades de flujo de trabajo](../assets/workflow-activities.png)

## Actividades de segmentación {#targeting}

Estas actividades son específicas de la segmentación. Permiten crear una o más audiencias de destino definiendo una audiencia y dividiendo o combinando estas audiencias mediante operaciones de intersección, unión o exclusión.

* [Generar audiencia](build-audience.md): defina la población objetivo. Select crea una audiencia existente o utiliza el modelador de consultas para definir su propia consulta. También puede configurar **datos de enriquecimiento** (disponibles para consultas).
* [Cambiar origen de datos](change-data-source.md): cambie el origen de datos de la tabla de trabajo del flujo de trabajo.
* [Cambiar dimensión](change-dimension.md): cambie la dimensión de segmentación al crear el flujo de trabajo.
* [Combinar](combine.md): realice la segmentación en la población entrante. Utilice una unión, una intersección o una exclusión.
* [Anulación de duplicación](deduplication.md): elimine duplicados en los resultados de las actividades entrantes.
* [Enriquecimiento](enrichment.md): defina datos adicionales para procesar en el flujo de trabajo. Configure la actividad para completar la transición de salida con datos adicionales.
* [Consulta incremental](incremental-query.md): consulte la base de datos de forma programada. Cada vez que se ejecuta esta actividad, excluye los resultados de ejecuciones anteriores, dirigiéndose únicamente a los elementos nuevos.
* [Reconciliación](reconciliation.md): defina el vínculo entre los datos de la base de datos de Adobe Campaign y los datos de una tabla de trabajo, como los datos cargados desde un archivo externo.
* [Guardar audiencia](save-audience.md): actualice una audiencia existente o cree una nueva a partir de la población calculada en sentido ascendente en un flujo de trabajo.
* [Split](split.md): Segmente la población entrante en varios subconjuntos.

## Actividades de administración de datos {#data}

Estas actividades son específicas para manipular y enriquecer datos de población.

* [Carga de datos (RDBMS)](data-loading-rdbms.md): Cargue datos directamente de una base de datos relacional externa en el flujo de trabajo.
* [Extraer archivo](extract-file.md): Exporte datos de Adobe Campaign a otro sistema como un archivo externo.
* [Cargar archivo](load-file.md): Trabaje con perfiles y datos almacenados en un archivo externo.
* [Transferir archivo](transfer-file.md): Reciba o envíe archivos, pruebe la presencia de archivos o enumere archivos en un servidor. El protocolo que se utiliza puede ser un protocolo de servidor a servidor o el protocolo HTTP.
* [JavaScript code](javascript-code.md): ejecute un fragmento de código JavaScript en el contexto de un flujo de trabajo.
* [Servicios de suscripción](subscription-services.md): suscriba o cancele la suscripción de varios perfiles a o desde un servicio en una sola acción.
* [Actualizar datos](update-data.md): realice actualizaciones masivas en los campos de la base de datos. Varias opciones permiten personalizar la actualización de los datos.

## Actividades del canal {#channel}

Adobe Campaign Web le permite automatizar y ejecutar campañas de marketing en varios canales. Combine actividades de canal en el lienzo para crear flujos de trabajo entre canales que almacenen en déclencheur las acciones según el comportamiento del cliente. Las siguientes actividades de **Canal** están disponibles: notificaciones push por correo electrónico, SMS, Android y iOS. [Obtenga información sobre cómo configurar un envío en el contexto de un flujo de trabajo](channels.md).

## Actividades de control de flujo {#flow-control}

>[!CONTEXTUALHELP]
>id="acw_orchestration_start"
>title="Actividad Finalizar"
>abstract="La actividad **Iniciar** le permite marcar de forma gráfica el inicio de un flujo de trabajo. Esta actividad no tiene impacto funcional y, por lo tanto, es opcional."

Las siguientes actividades son específicas para organizar y ejecutar flujos de trabajo. Su tarea principal es coordinar las otras actividades:

* [Aprobación](approval.md): asigne una tarea a un grupo o a un operador individual y enrute el flujo de trabajo según su respuesta.
* [Señal externa](external-signal.md): Déclencheur la ejecución de un flujo de trabajo desde otro flujo de trabajo o una llamada de API.
* [Bifurcación](fork.md): cree transiciones salientes para iniciar varias actividades simultáneamente.
* [Unirse](join.md): sincronice varias ramas de ejecución de un flujo de trabajo.
* [Programador](scheduler.md): Programe cuando se inicie el flujo de trabajo.
* **Inicio** y [Fin](end.md): marcan gráficamente el comienzo y el final de un flujo de trabajo. Son opcionales y no tienen impacto funcional por sí solas.

  >[!NOTE]
  >
  >Tenga en cuenta que la actividad **Start** se agrega automáticamente a todos los flujos de trabajo creados antes de la versión 26.3. No se inserta de forma predeterminada en los nuevos flujos de trabajo.

* [Prueba](test.md): habilita transiciones basadas en condiciones especificadas.
* [Esperar](wait.md): Pausar temporalmente la ejecución de una parte de un flujo de trabajo.