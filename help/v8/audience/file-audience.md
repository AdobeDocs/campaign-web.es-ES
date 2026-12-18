---
audience: end-user
title: Importación de un público de correo electrónico desde un archivo
description: Obtenga información sobre cómo cargar perfiles de un archivo externo para crear su audiencia de correo electrónico
exl-id: e6e0dd01-5573-4261-aace-fd173827c383
TQID: 'https://experienceleague.adobe.com/nYbaAG2fwqgnoE-Xnw-k5frpOAuD1bkHfUMC91LpXxc'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1051'
ht-degree: 17%
---
# Importación de un público de correo electrónico desde un archivo {#audience-from-file}

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_select"
>title="Selección de archivos"
>abstract="Seleccione el archivo local que desea subir. Los formatos compatibles son TXT y CSV. Alinee el formato del archivo con el archivo de muestra vinculado a continuación."

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_columns"
>title="Definición de columnas"
>abstract="Compruebe el formato de las columnas en el archivo externo."

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_formatting"
>title="Parámetros de formato"
>abstract="Especifique el formato del archivo externo para asegurarse de que los datos se importan correctamente."

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_preview"
>title="Vista previa del archivo"
>abstract="Compruebe la previsualización de las columnas del archivo externo. Esta pantalla solo muestra hasta 30 registros."

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a cumplir los requisitos para cargar perfiles de un archivo, seleccione y configure un archivo de entrada TXT o CSV, y previsualice y pruebe el correo electrónico para poder enviarlo a perfiles externos con confianza.

>[!ENDSHADEBOX]

La interfaz de usuario web de Adobe Campaign permite segmentar perfiles almacenados en un archivo externo. Una vez cargados los perfiles, todos los campos del archivo de entrada están disponibles para su uso para personalizar la entrega [Aprenda a personalizar el contenido](../personalization/personalize.md).

Puede elegir cargar únicamente perfiles para este envío de correo electrónico independiente específico, sin añadirlos a la base de datos, o importarlos y reconciliarlos en la base de datos. [Más información](#upload).

>[!NOTE]
>
>Esta página describe cómo cargar perfiles externos desde un archivo al crear un envío de correo electrónico independiente. Para cargar datos de un archivo en el contexto de un flujo de trabajo, consulte [esta página](../workflows/activities/load-file.md).

## Lectura obligatoria {#must-read}

* Esta funcionalidad solo está disponible para **envíos de correo electrónico**.
* Los formatos de archivo admitidos son: texto (TXT) y valor separado por comas (CSV).
* No puede utilizar [grupos de control](control-group.md) al cargar la población de público destinatario desde un archivo externo.

## Select y configuración del archivo de entrada {#upload}

Para segmentar perfiles a partir de un archivo en los correos electrónicos, siga estos pasos:

1. Abra una entrega de correo electrónico existente o [cree una nueva entrega de correo electrónico](../email/create-email.md).
1. En la sección **Audiencia**, haga clic en el botón **Audiencia de Select** y, a continuación, elija **Select en el archivo**.

   ![Captura de pantalla que muestra la opción Select desde archivo en la sección Audiencia](assets/select-from-file.png){zoomable="yes"}

1. Select carga el archivo local. El formato de archivo debe alinearse con el [archivo de muestra](#sample-file).
1. Obtenga una vista previa y compruebe cómo se asignan los datos en la sección central de la pantalla.

   ![Captura de pantalla que muestra la vista previa de asignación de datos en la sección central](assets/select-from-file-map.png)

1. Especifique la columna que contiene la dirección de correo electrónico de la lista desplegable **Campo de dirección**. También puede seleccionar la columna de lista de bloqueados de la si dispone de dicha información en el archivo de entrada.
1. En la sección **[!UICONTROL Columnas]**, expanda una columna para ajustar su configuración y definir cómo dar formato a los datos mediante las opciones disponibles. Para cada columna que desee usar para la reconciliación, use **[!UICONTROL campo de destino de Select]** para asignarlo a un atributo de esquema de destinatario.

1. Use el modificador **[!UICONTROL Do not import the recipients into the database]** para controlar si los perfiles del archivo se importan y se reconcilian en la base de datos. Si decide importarlos, aparecerá la sección **[!UICONTROL Asignación de campos y reconciliación]**. Configure los siguientes parámetros:

   ![Captura de pantalla que muestra la vista previa de asignación de datos en la sección central](assets/select-from-file-map2.png)

   +++**[!UICONTROL Operación]**

   Elija la acción que se realizará en la base de datos:

   * **[!UICONTROL Actualizar o insertar]**: actualiza el registro si existe en la base de datos y lo crea en caso contrario.
   * **[!UICONTROL Insertar]**: inserta registros en la base de datos.
   * **[!UICONTROL Actualización]**: actualiza solo los registros existentes.
   * **[!UICONTROL Solo reconciliación]**: busca el registro en la base de datos, pero no realiza ninguna actualización.
   * **[!UICONTROL Eliminar]**: elimina registros de la base de datos.

   +++

   +++**[!UICONTROL Administración de duplicados]**

   Elija cómo gestionar un registro que existe tanto en el archivo como en la base de datos:

   * **[!UICONTROL Actualización]** (predeterminada): actualiza el registro.
   * **[!UICONTROL Rechazar entidad]**: la excluye y registra un error.
   * **[!UICONTROL Ignorar]**: lo excluye sin mantener un seguimiento.

   +++

   +++**[!UICONTROL Administración de dobles]**

   Elija cómo gestionar un registro que aparece más de una vez en el propio archivo:

   * **[!UICONTROL Actualización]** (predeterminada): no anula la duplicación; el último registro coincidente tiene prioridad.
   * **[!UICONTROL Rechazar entidad]**: excluye los registros adicionales y registra un error.
   * **[!UICONTROL Ignorar]**: excluye los registros adicionales sin mantener un seguimiento.

   +++

   +++**[!UICONTROL Tipo de rechazo]**

   Elija cómo gestionar un error de nivel de campo durante la reconciliación:

   * **[!UICONTROL Ignorar y registrar una advertencia]**: importa todos los demás campos y registra el error.
   * **[!UICONTROL Rechazar elemento principal]**: rechaza todo el registro.
   * **[!UICONTROL Rechazar todos los elementos]**: detiene la importación y rechaza todo.

   +++

   +++**[!UICONTROL Campos de clave de reconciliación]**

   En la sección **[!UICONTROL Columnas]** ha asignado algunas columnas a un campo de destino. Aquí, seleccione cuál de esos campos asignados debe utilizarse para identificar un registro.

   +++

1. En la sección **[!UICONTROL Formatting]**, especifique la codificación, el delimitador de cadena y el separador de columnas que utiliza el archivo.
1. Haga clic en **Confirmar** una vez que la configuración sea correcta.

Al crear el contenido del mensaje, agregue personalización aprovechando los campos del archivo de entrada. [Obtenga información sobre cómo personalizar el contenido](../personalization/personalize.md)

![Captura de pantalla que muestra opciones de personalización usando campos del archivo de entrada](assets/select-external-perso.png){zoomable="yes"}

## Archivo de muestra {#sample-file}

>[!CONTEXTUALHELP]
>id="acw_audience_fromfile_samplefile"
>title="Importación de un público desde un archivo"
>abstract="Los formatos compatibles son TXT y CSV. Usar la primera línea como encabezado de columna. Alinee el formato del archivo con el archivo de muestra proporcionado en el vínculo siguiente."

Al cargar un archivo externo para segmentar perfiles en los envíos, asegúrese de que el archivo de entrada coincida con las recomendaciones siguientes:

* Los formatos compatibles son TXT y CSV.
* La primera línea del archivo es el encabezado de columna.
* Alinee el formato del archivo con el archivo de ejemplo siguiente:

  ```
  lastname,firstname,city,birthdate,email,denylist
  Smith,Hayden,Paris,23/05/1985,hayden.smith@example.com,0
  Mars,Daniel,London,17/11/1999,danny.mars@example.com,0
  Smith,Clara,Roma,08/02/1979,clara.smith@example.com,0
  Durance,Allison,San Francisco,15/12/2000,allison.durance@example.com,1
  ```

## Previsualización y prueba del correo electrónico {#test}

La web de Campaign le permite obtener una vista previa y enviar pruebas cuando se utiliza una audiencia cargada desde un archivo. Para ello, siga estos pasos:

1. Haga clic en el botón **[!UICONTROL Simular contenido]** de la pantalla de edición de contenido de envío y luego haga clic en el botón **[!UICONTROL Agregar perfiles de prueba]**.

1. Se muestran los perfiles contenidos en el archivo cargado. Select usa los perfiles que deseas usar para obtener una vista previa del contenido y haz clic en **[!UICONTROL Select]**.

1. En el panel derecho de la pantalla aparece una vista previa del contenido de la entrega. Los elementos personalizados se sustituyen por los datos del perfil seleccionado en el panel izquierdo. [Más información sobre la vista previa del contenido de envío](../preview-test/preview-content.md)

   ![Captura de pantalla que muestra la vista previa del contenido de la entrega con elementos personalizados](assets/file-upload-preview.png){zoomable="yes"}

1. Para enviar pruebas, haga clic en el botón **[!UICONTROL Enviar prueba]**.

1. Haga clic en el botón **[!UICONTROL Cargar perfiles de prueba]** y seleccione el archivo .txt o .csv que contiene los destinatarios de prueba.

   >[!CAUTION]
   >
   >Asegúrese de que el formato de archivo coincida con el utilizado para cargar la audiencia. Cualquier error de formato mostrará una alerta.

1. Cuando se agreguen los perfiles de prueba y esté listo para enviar las pruebas, haga clic en el botón **[!UICONTROL Enviar prueba]** y confirme el envío.

   ![Captura de pantalla que muestra el proceso de envío de pruebas](assets/file-upload-test.png){zoomable="yes"}

1. Monitorice el envío de la prueba en cualquier momento con el botón **[!UICONTROL Ver pruebas]**. [Más información sobre la supervisión de pruebas](../preview-test/test-deliveries.md#access-test-deliveries)