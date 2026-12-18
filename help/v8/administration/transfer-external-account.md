---
title: Administrar cuenta externa
description: Obtenga información sobre cómo configurar cuentas externas
exl-id: 6daa35c2-21cf-4121-ba57-3749e1ed9c2d
TQID: 'https://experienceleague.adobe.com/3bDvcavO8Ias-8gWnaSJr6GAo-Otn9l-W5Qx7uCOaWg'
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '828'
ht-degree: 32%
---
# Transferir datos a cuentas externas {#transfer-external-account}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar las cuentas externas de transferencia de datos para Amazon Simple Storage Service (S3), Azure Blob Storage, SFTP, HTTP y FTP para que pueda importar o exportar datos con Adobe Campaign.

>[!ENDSHADEBOX]

## Amazon Simple Storage Service (S3) {#amazon-simple-storage-service--s3--external-account}

El conector de Amazon Simple Storage Service (S3) se puede utilizar para importar o exportar datos a Adobe Campaign. Se puede configurar en una actividad de flujo de trabajo. Para obtener más información, consulte [esta página](https://experienceleague.adobe.com/en/docs/campaign-web/v8/wf/design-workflows/transfer-file){target=_blank}.

![Captura de pantalla que muestra los campos de configuración de cuenta externa de Amazon Simple Storage Service S3.](assets/external-AWS.png)

Al configurar esta nueva cuenta externa, debe proporcionar los siguientes detalles:

* **[!UICONTROL AWS S3 Account Server]**

  La URL del servidor debe completarse de la siguiente manera:

  `  <S3bucket name>.s3.amazonaws.com/<s3object path>`

* **[!UICONTROL AWS access key ID]**

  Para saber dónde encontrar el ID de clave de acceso de AWS, consulte [esta página](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys).

* **[!UICONTROL Secret access key to AWS]**

  Para saber dónde encontrar la clave de acceso secreta a AWS, consulte [esta página](https://aws.amazon.com/fr/blogs/security/wheres-my-secret-access-key/).

* **[!UICONTROL AWS Region]**

  Para obtener más información sobre la región AWS, consulte esta [página](https://aws.amazon.com/about-aws/global-infrastructure/regions_az/).

* La casilla de verificación **[!UICONTROL Use server side encryption]** permite almacenar el archivo en modo codificado S3.

Para saber dónde encontrar el ID de clave de acceso y la clave de acceso secreta, consulte la [documentación](https://docs.aws.amazon.com/general/latest/gr/aws-sec-cred-types.html#access-keys-and-secret-access-keys) de los servicios web de Amazon.

## Azure Blob Storage {#azure-blob-external-account}

La cuenta externa **[!UICONTROL Azure Blob Storage]** se puede usar para importar o exportar datos a Adobe Campaign mediante la actividad de flujo de trabajo **[!UICONTROL Transferir archivo]**. Para obtener más información, consulte [esta sección](https://experienceleague.adobe.com/en/docs/campaign-web/v8/wf/design-workflows/transfer-file){target=_blank}.

![Captura de pantalla que muestra los campos de configuración de cuenta externa de almacenamiento de Azure Blob.](assets/external-azure.png)

Para configurar la **[!UICONTROL cuenta externa de Azure]** para que funcione con Adobe Campaign, proporcione los siguientes detalles:

* **[!UICONTROL Servidor]**

  URL del servidor de Azure Blob Storage.

* **[!UICONTROL Cifrado]**

  Tipo de cifrado elegido entre **[!UICONTROL None]** o **[!UICONTROL SSL]**.

* **[!UICONTROL Tecla de acceso]**

  Para saber dónde encontrar su **[!UICONTROL clave de acceso]**, consulte esta [página](https://docs.microsoft.com/en-us/azure/storage/common/storage-account-keys-manage?tabs=azure-portal).

  >[!NOTE]
  >
  >Azure Blob Storage filtra los archivos por prefijo de nombre, no por patrón. Se quitó un asterisco final (`*`) en una máscara de archivo, por lo que `TEST_EXPORT_AZURE_*` coincide con todos los archivos que comienzan con `TEST_EXPORT_AZURE_`. No se admiten los caracteres que aparecen después del asterisco, como en `TEST_EXPORT_AZURE_*.csv`. [Obtenga más información en la documentación de Microsoft](https://learn.microsoft.com/en-us/rest/api/storageservices/list-blobs){target="_blank"}.

## SFTP

La cuenta externa SFTP permite configurar y probar el acceso a un servidor fuera de Adobe Campaign.

![Captura de pantalla que muestra los campos de configuración de la cuenta externa SFTP.](assets/ext-account-sftp.png)

Para configurar la cuenta externa **[!UICONTROL SFTP]**, rellene los campos siguientes:

* **[!UICONTROL Servidor]**

  Introduzca el nombre o la dirección del servidor SFTP.

* **[!UICONTROL Puerto]**

  Especifique el número de puerto de la conexión SFTP. El puerto predeterminado es 22.

* **[!UICONTROL Cuenta]**

  Introduzca el nombre de usuario utilizado para conectarse al servidor SFTP.

* **[!UICONTROL Contraseña]**

  Introduzca la contraseña de la cuenta SFTP.

* **[!UICONTROL Tipo de autenticación SFTP]**

  Elija el método para autenticarse con el servidor SFTP. Las opciones incluyen:

  * **[!UICONTROL Contraseña]**: realice la autenticación con la contraseña de la cuenta.

  * **[!UICONTROL Clave pública]**: realice la autenticación mediante un par de claves SSH (clave privada y pública).

Si se selecciona la autenticación de **[!UICONTROL clave pública]**, deben rellenarse los siguientes campos:

* **[!UICONTROL Archivo de clave privada]**

  Especifique el archivo de clave SSH privada utilizado para la autenticación.

* **[!UICONTROL Archivo de clave pública]**

  Especifique la clave SSH pública correspondiente registrada en el servidor SFTP.

* **[!UICONTROL Frase de contraseña de clave SSH]**

  Introduzca la frase de contraseña para descifrar la clave privada si está protegida.

## HTTP

La cuenta externa HTTP permite configurar y probar el acceso a un servidor fuera de Adobe Campaign.

![Captura de pantalla que muestra los campos de configuración de cuenta externa HTTP.](assets/ext-account-http.png)

Para configurar la cuenta externa **[!UICONTROL HTTP]**, rellene los campos siguientes:

* **[!UICONTROL Servidor]**

  Introduzca el nombre o la dirección del servidor HTTP.

* **[!UICONTROL Puerto]**

  Especifique el número de puerto de la conexión HTTP. El puerto predeterminado es 80.

* **[!UICONTROL Cuenta]**

  Introduzca el nombre de usuario para la autenticación.

* **[!UICONTROL Contraseña]**

  Introduzca la contraseña asociada a la cuenta de usuario.

* **[!UICONTROL Tipo de autenticación SFTP]**

  Select el tipo de autenticación para la conexión. Las opciones incluyen:

  * Contraseña
  * Clave pública

Si está usando la autenticación de **[!UICONTROL clave pública]**, en el menú **[!UICONTROL Autenticación de clave pública]**, introduzca los valores necesarios para:

* **[!UICONTROL Contraseña]**: La frase de contraseña que protege la clave privada, si corresponde.

* **[!UICONTROL Clave privada]**: La clave privada utilizada para autenticar la cuenta de Snowflake.



## FTP

La cuenta externa de FTP permite configurar y probar el acceso a un servidor fuera de Adobe Campaign.

![Captura de pantalla que muestra los campos de configuración de cuenta externa de FTP.](assets/ext-account-ftp.png)

Para configurar la cuenta externa **[!UICONTROL FTP]**, rellene los campos siguientes:

* **[!UICONTROL Servidor]**

  Introduzca el nombre o la dirección del servidor FTP.

* **[!UICONTROL Puerto]**

  Especifique el número de puerto de la conexión FTP. El puerto predeterminado es 21.

* **[!UICONTROL Cuenta]**

  Introduzca el nombre de usuario para la autenticación.

* **[!UICONTROL Contraseña]**

  Introduzca la contraseña asociada a la cuenta de usuario.

* **[!UICONTROL Cifrado]**

  Select el tipo de cifrado para la conexión. Las opciones incluyen:

  * De forma predeterminada
  * POP3 + STARTTLS
  * POP3 no seguro
  * POP3 secure
