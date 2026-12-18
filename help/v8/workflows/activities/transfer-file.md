---
audience: end-user
title: Uso de la actividad Transferir archivo
description: Descubra más información sobre cómo utilizar la actividad del flujo de trabajo Transferir archivo
exl-id: a40c007e-c0c6-4e0f-aa0d-0260ecb74a03
TQID: 'https://experienceleague.adobe.com/KUirsZa80G1TgwV8yjIqvxmSNG1MTQj1h0xVLywFa60'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1301'
ht-degree: 29%
---
# Transferencia de archivo {#transfer-file}

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile"
>title="Transferencia de archivo"
>abstract="La actividad **Transferir archivo** permite recibir o enviar archivos, probar la presencia de archivos o mostrar archivos en un servidor. El protocolo que se utiliza puede ser un protocolo de servidor a servidor o el protocolo HTTP."

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_options"
>title="Opciones de transferencia de archivo"
>abstract="Opciones de transferencia de archivo"

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_activity"
>title="Actividad de transferencia de archivo"
>abstract="Actividad de transferencia de archivo"

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_remoteserver"
>title="Transferir archivo al servidor remoto"
>abstract="Especifique el servidor al que desea conectarse."

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_source"
>title="Transferir origen de archivo"
>abstract="Introduzca el nombre de archivo deseado."

>[!BEGINSHADEBOX]

**En esta página:** Obtenga información sobre cómo elegir un protocolo y una operación de transferencia de archivos, definir el destino del servidor remoto, configurar el historial de archivos y, a continuación, revisar las opciones avanzadas y la administración de errores para recibir o enviar archivos de forma fiable.

>[!ENDSHADEBOX]

La actividad **Transferir archivo** es una actividad **Administración de datos**. Permite recibir o enviar archivos, probar la presencia de archivos o mostrar archivos en un servidor. El protocolo que se utiliza puede ser un protocolo de servidor a servidor o el protocolo HTTP.

>[!NOTE]
>
>Con la interfaz de usuario web de Campaign, se han consolidado dos actividades en una al combinar las capacidades **Transferencia de archivos** y **Descarga web**. Esta consolidación no afecta a la funcionalidad de la actividad de ninguna manera.

Siga los pasos detallados a continuación para configurar la actividad **Transferir archivo**.

## Seleccione el protocolo y la operación de transferencia {#protocol}

1. Agregue una actividad **Transferir archivo** al flujo de trabajo y, a continuación, especifique el tipo de transferencia que se realizará según el protocolo que desee utilizar:

   * Para el protocolo HTTP, seleccione **[!UICONTROL Descarga web]**. Esto le permite realizar una operación de GET o POST para descargar un archivo en una dirección URL explícita, una cuenta externa o una instancia de Adobe Campaign.
   * Para otros protocolos de servidor a servidor y acciones relacionadas, seleccione **[!UICONTROL Transferencia de archivos]**.

1. Select define la acción que se realizará con la actividad. Las acciones disponibles dependen del tipo de transferencia seleccionado. Expanda las secciones siguientes para obtener más información.

   +++Acciones disponibles con las actividades de tipo **Transferencia de archivos**

   * **[!UICONTROL Descarga de archivos]**: Descargue un archivo del servidor.
   * **[!UICONTROL Carga de archivos]**: Cargue un archivo en el servidor.
   * **[!UICONTROL Comprobar si el archivo existe]**: Compruebe si hay un archivo determinado en el servidor. Genera dos transiciones salientes después de la actividad: &quot;El archivo existe&quot; y &quot;El archivo no existe&quot;.
   * **[!UICONTROL Lista de archivos]**: enumera todos los archivos disponibles en el servidor.

   +++

   +++Acciones disponibles con las actividades de tipo **Web download**

   * **[!UICONTROL Transferencia simple (GET)]**: Recupere un archivo.
   * **[!UICONTROL Transferir mediante un formulario (POST)]**: Cargue un archivo y parámetros adicionales.

   +++

   ![Captura de pantalla que muestra opciones de acción de archivo de transferencia de flujo de trabajo](../assets/workflow-transfer-file-action.png)

1. De forma predeterminada, para las acciones de carga de archivos, la actividad utiliza el archivo especificado en la actividad anterior. Para usar un archivo diferente, desactiva la opción **[!UICONTROL Usar archivo de actividad anterior]** y haz clic en el botón **[!UICONTROL Agregar archivo]**.

   En el campo **[!UICONTROL Source]**, escriba el nombre de archivo deseado o use el editor de expresiones para calcular el nombre de archivo mediante variables de evento. [Aprenda a trabajar con variables de eventos y el editor de expresiones](../event-variables.md). Repita la operación para agregar tantos archivos como sea necesario.

## Definir el destino de la transferencia {#destination}

1. En la sección **[!UICONTROL Servidor remoto]**, especifique el servidor al que desea conectarse mediante uno de estos métodos:

   * **[!UICONTROL Usar parámetros de conexión definidos en una cuenta externa]**: conéctese a un servidor mediante los parámetros de conexión de una cuenta externa. En el campo **[!UICONTROL Carpeta de servidor]**, especifique la ruta al archivo (o a la carpeta para las acciones de lista de archivos).
   * **[!UICONTROL Configuración rápida]**: escriba la dirección URL del archivo (o carpeta para acciones de lista de archivos).
   * **[!UICONTROL Adobe Campaign instance]** (actividades de tipo Web download): Descargue un archivo de un servidor de instancias de Adobe Campaign.

   ![Captura de pantalla que muestra las opciones de configuración del servidor de archivos de transferencia de flujo de trabajo](../assets/workflow-transfer-file-server.png)

1. Para las acciones POST de descarga web, puede pasar parámetros adicionales con la operación. Para ello, haga clic en el botón **[!UICONTROL Agregar parámetro]** y, a continuación, especifique el nombre y el valor de los parámetros. Puede añadir tantos parámetros como sea necesario.

1. De forma predeterminada, para la carga de archivos, los archivos cargados en un servidor se guardan automáticamente. Si no desea conservar este historial, desactive la opción **[!UICONTROL Mantener el historial de archivos enviados]**.

## Configuración de la historización {#historization}

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_historization"
>title="Historización de archivos"
>abstract="Cada vez que se ejecuta una actividad de **[!UICONTROL Transferencia de archivos]**, almacena los archivos cargados o descargados en una carpeta específica. Se crea una carpeta para cada actividad de Transferencia de archivos de un flujo de trabajo. De manera predeterminada, los archivos se guardan en el directorio de almacenamiento predeterminado de la carpeta de instalación de Adobe Campaign (`/vars`) antes de procesarse. Para usar una carpeta específica, desactive la opción **[!UICONTROL Usar un directorio de almacenamiento predeterminado]** e introduzca la ruta del directorio."

Cada vez que se ejecuta una actividad de **[!UICONTROL Transferencia de archivos]**, almacena los archivos cargados o descargados en una carpeta específica. Se crea una carpeta para cada actividad de Transferencia de archivos de un flujo de trabajo. De manera predeterminada, los archivos se guardan en el directorio de almacenamiento predeterminado de la carpeta de instalación de Adobe Campaign (`/vars`) antes de procesarse. Para usar una carpeta específica, desactive la opción **[!UICONTROL Usar un directorio de almacenamiento predeterminado]** e introduzca la ruta del directorio.

![Captura de pantalla que muestra la configuración de historial de archivos de transferencia de flujo de trabajo](../assets/workflow-transfer-file-historization.png)

Es importante limitar el tamaño de esta carpeta para conservar el espacio físico en el servidor. Para ello, defina un número máximo de archivos o un tamaño total para la carpeta de la actividad. De forma predeterminada, se autorizan 100 archivos y 50 MB.

Cada vez que se ejecuta la actividad, la carpeta se marca de la siguiente manera:

* Solo se tienen en cuenta los archivos creados más de 24 horas antes de la ejecución de la actividad.
* Si el número de archivos que se tienen en cuenta supera el valor del campo **[!UICONTROL Número de archivos]**, se eliminarán los archivos más antiguos hasta que se alcance el número máximo de archivos permitidos.
* Si el tamaño total de los archivos que se tienen en cuenta supera el valor del parámetro **[!UICONTROL Tamaño máximo (en MB)]**, se eliminarán los archivos más antiguos hasta que se alcance el tamaño máximo permitido.

>[!CAUTION]
>
>Si la actividad no se vuelve a ejecutar, no se comprueba ni depura la carpeta. Tenga cuidado al transferir archivos grandes.

## Opciones avanzadas y de administración de errores {#advanced}

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_advancedoptions_delete_file"
>title="Eliminar los archivos de origen tras la transferencia"
>abstract="Borre los archivos de origen cuando haya realizado correctamente una transferencia."

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_advancedoptions_display_logs"
>title="Mostrar los registros de sesión"
>abstract="La información relacionada con la operación de transferencia se muestra en los registros de flujo de trabajo."

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_advancedoptions_list_files"
>title="Listar todos los archivos"
>abstract="Esta opción indexa todos los archivos presentes en el servidor en la variable de evento **vars.filenames**."

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_process_missing_file"
>title="Procesar archivos que faltan"
>abstract="Esta opción le permite activar una transición de salida **No hay archivo** después de la actividad."

>[!CONTEXTUALHELP]
>id="acw_orchestration_transferfile_process_errors"
>title="Errores de proceso"
>abstract="Esta opción le permite activar una transición de salida de **Error** después de la actividad."

1. En **[!UICONTROL Opciones avanzadas]**, hay opciones adicionales disponibles según el tipo de actividad que esté configurando. Expanda las secciones siguientes para obtener más información.

   +++Opciones adicionales para las actividades de tipo **[!UICONTROL Transferencia de archivos]**

   * **[!UICONTROL Eliminar los archivos de origen después de la transferencia]**: borre los archivos de origen después de una transferencia correcta.
   * **[!UICONTROL Mostrar los registros de sesión]**: cuando se activa esta opción, la información relacionada con la operación de transferencia se muestra en los registros de flujo de trabajo una vez que se ha ejecutado el flujo de trabajo.
   * **[!UICONTROL Enumerar todos los archivos]** (Acciones de lista de archivos): esta opción indiza todos los archivos presentes en el servidor en la variable de evento `vars.filenames`, en la que los nombres de archivo están separados por los caracteres `n`. [Aprenda a trabajar con variables de eventos](../event-variables.md)

   +++

   +++Opciones adicionales para las actividades de tipo **[!UICONTROL Descarga web]**

   * **[!UICONTROL Seguir redirecciones]**: La redirección de archivos permite usar invalidaciones para dirigir la entrada o salida de datos a un dispositivo de un tipo diferente.
   * **[!UICONTROL Agregar los encabezados HTTP al archivo]**: en algunos casos, es posible que desee agregar encabezados HTTP adicionales a un archivo. Lo más habitual es que estos encabezados se utilicen para proporcionar información adicional para la resolución de problemas, para [Cross-origin Resource Sharing (CORS)](https://developer.mozilla.org/docs/Web/HTTP/CORS) o para establecer directivas específicas de almacenamiento en caché.
   * **[!UICONTROL Ignore el código de retorno HTTP]**: los códigos de retorno HTTP, también conocidos como códigos de estado HTTP, indican el resultado de una solicitud HTTP.

   +++

1. La opción **[!UICONTROL Process errors]** le permite activar una transición saliente de &quot;Error&quot; después de la actividad si se produce algún error durante la transferencia.

   Además, para las actividades de tipo **Transferencia de archivos**, la opción **[!UICONTROL Procesar archivo que falta]** le permite activar una transición saliente &quot;Sin archivo&quot; después de la actividad si el archivo no está disponible en la ruta especificada.