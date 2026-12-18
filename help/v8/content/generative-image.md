---
audience: end-user
title: Contenido generativo
description: Obtenga información sobre cómo generar imágenes mediante IA
exl-id: 9de12187-c437-467b-974a-1e165adc5fe1
TQID: 'https://experienceleague.adobe.com/kMFMddQ-ZYGJIZ7-0BfrUMQzJ701fQlpehO15llbJAw'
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
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1294'
ht-degree: 2%
---
# Generación de imágenes {#generative-image}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar la generación de imágenes de IA para correos electrónicos y páginas de aterrizaje en Adobe Campaign Web, revise las variaciones y la alineación de marca, y genere imágenes para notificaciones push, lo que producirá imágenes de marca que resuenen con su audiencia.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Antes de empezar a usar esta capacidad, lea las [Protecciones y limitaciones](generative-gs.md#generative-guardrails) relacionadas.
></br>
>
>Debe aceptar un [acuerdo de usuario](https://www.adobe.com/es/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html){target="_blank"} antes de usar IA para generar contenido en Adobe Campaign Web. Para obtener más información, póngase en contacto con su representante Adobe.

Utilice IA en Adobe Campaign Web para crear contenido visual convincente que mejore los mensajes en el correo electrónico, las páginas de aterrizaje y las notificaciones push. La IA le ayuda a generar y optimizar imágenes, lo que garantiza que el contenido sea visualmente atractivo y esté alineado con la marca.

>[!IMPORTANT]
>
>Los vínculos a imágenes generadas por IA son temporales y no se pueden utilizar para ofrecer imágenes a los destinatarios. Al guardar la entrega, las imágenes generadas se guardan en la instancia de Campaign y los vínculos se sustituyen. Guarde la entrega antes de enviarla.

## Para correo electrónico y páginas de destino {#email-web-channels}

Utilice IA para generar experiencias visuales completas para sus envíos de correo electrónico y páginas de aterrizaje. Esta capacidad le permite producir imágenes de marca y que llamen la atención y que resuenen con la audiencia en puntos de contacto digitales.

### Acceso y configuración {#access-configure}

Para empezar a generar imágenes con IA, primero configure la entrega y abra el editor de contenido. Siga los pasos a continuación para preparar su espacio de trabajo y acceder al panel Generar contenido.

1. Cree y configure su envío:

   * **Correo electrónico**: Después de crear y configurar tu envío de correo electrónico, haz clic en **[!UICONTROL Editar contenido]**. [Más información](../email/create-email-content.md)
   * **Página de aterrizaje**: Después de crear y configurar la página de aterrizaje, haga clic en **[!UICONTROL Editar contenido]**. [Más información](../landing-pages/create-lp.md)

1. Select el recurso que deseas cambiar y accede al menú **[!UICONTROL Generar contenido]**.

   ![Captura de pantalla que muestra la selección de componentes de texto en Adobe Campaign Web](assets/image-genai-1.png){zoomable="yes"}

### Generar imagen {#generate-content}

Aprenda a crear indicadores efectivos y configurar ajustes de imagen para generar imágenes visualmente atractivas mediante IA. Personalice parámetros como la proporción de aspecto, la intensidad visual y la iluminación para crear imágenes que se alineen con los objetivos de su marca y campaña.

1. Habilite la opción **[!UICONTROL Estilo de referencia]** para usar IA a fin de personalizar el nuevo contenido en función del contenido seleccionado.

1. Select su **[!UICONTROL marca]** para garantizar que el contenido generado por IA se ajuste a las especificaciones de su marca. [Más información](brands.md) sobre marcas.

1. Ajuste el contenido describiendo lo que desea generar en el campo **[!UICONTROL Preguntar]**.

   Si necesita ayuda para redactar el mensaje, acceda a la **[!UICONTROL Biblioteca de mensajes]**, que ofrece una amplia gama de ideas para mejorar los envíos. [Más información sobre las prácticas recomendadas para los mensajes](ai-assistant-prompting-guide.md)

   ![Captura de pantalla que muestra la biblioteca de mensajes para la generación de imágenes en Adobe Campaign Web](assets/image-genai-2.png){zoomable="yes"}

1. Adapte el mensaje utilizando la opción **[!UICONTROL Configuración de imagen]**:

   * **[!UICONTROL Modelo generador]**: Select del **[!UICONTROL modelo Adobe]** listo para usar, el **[!UICONTROL modelo de socio]** para funciones especializadas o **[!UICONTROL modelos personalizados]** entrenados en los recursos de su marca. [Más información](generative-models.md)
   * **[!UICONTROL Proporción de aspecto]**: determine la anchura y la altura del recurso. Elija entre proporciones comunes, como 16:9, 4:3, 3:2 o 1:1, o introduzca un tamaño personalizado.
   * **[!UICONTROL Tipo de contenido]**: Categorice la naturaleza del elemento visual y distinga entre distintas formas de representación visual, como fotografías, gráficos o arte.
   * **[!UICONTROL Intensidad visual]**: controla el impacto de la imagen ajustando su intensidad. Un ajuste más bajo (2) crea un aspecto más suave, mientras que un ajuste más alto (10) hace que la imagen sea más vibrante.
   * **[!UICONTROL Color y tono]**: ajusta el aspecto general de los colores y el estado de ánimo o atmósfera transmitidos.
   * **[!UICONTROL Iluminación]**: modifique la iluminación de la imagen para dar forma a su atmósfera y resaltar elementos específicos.
   * **[!UICONTROL Composición]**: organice los elementos dentro del marco de la imagen.

     ![Captura de pantalla que muestra las opciones de configuración de imagen en Adobe Campaign Web](assets/image-genai-4.png){zoomable="yes"}

1. En el menú **[!UICONTROL Contenido de referencia]**, haga clic en **[!UICONTROL Cargar archivo]** para agregar cualquier recurso de marca que contenga contenido que pueda proporcionar IA de contexto adicional o seleccione uno cargado anteriormente.

   Los archivos cargados anteriormente están disponibles en la lista desplegable **[!UICONTROL Contenido de referencia cargado]**. Simplemente, cambie los recursos que desee incluir en la generación.

1. Una vez que esté satisfecho con la configuración de la solicitud, haga clic en **[!UICONTROL Generar]**.

### Refinamiento y finalización {#refine-finalize}

Después de generar variaciones de imagen, puede revisar los resultados, comprobar la alineación de la marca y seleccionar la mejor opción para el contenido.

1. Examine las **[!UICONTROL variaciones]** generadas.

1. Haga clic en el icono de porcentaje para ver su **[!UICONTROL puntuación de alineación de marca]** e identificar cualquier desalineación con su marca.

   Más información sobre [puntuación de alineación de marca](../content/brands-score.md).

   ![](assets/image-genai-3.png){zoomable="yes"}

1. Haz clic en **[!UICONTROL Vista previa]** para ver una versión en pantalla completa de la variación seleccionada o en **[!UICONTROL Aplicar]** para reemplazar el contenido actual.

1. Elija **[!UICONTROL Generar]** similar si desea ver imágenes relacionadas con esta variante.

1. Abra la pestaña **[!UICONTROL Alineación de marca]** para ver cómo se ajusta su contenido a las [directrices de marca](../content/brands.md).

1. Haz clic en **[!UICONTROL Select]** cuando encuentres el contenido apropiado.

1. Después de definir el contenido del mensaje, haga clic en el botón **[!UICONTROL Simular contenido]** para controlar la representación y comprobar la configuración de personalización con perfiles de prueba. [Más información](../preview-test/preview-content.md)

1. Revise y active el contenido:
   * **Correo electrónico**: Una vez que haya definido el contenido, la audiencia y la programación, estará listo para preparar su envío de correo electrónico. [Más información](../monitor/prepare-send.md)
   * **Página de aterrizaje**: Una vez que la página de aterrizaje esté lista, puede publicarla para que esté disponible para usarla en un mensaje. [Más información](../landing-pages/create-lp.md)

## Para canales móviles {#mobile-channels}

Utilice la IA para generar imágenes atractivas para las notificaciones push, lo que le ayuda a crear comunicaciones móviles visualmente atractivas que capturan la atención y resuenan en su audiencia.

### Acceso y configuración {#mobile-access-configure}

Para empezar a generar imágenes para notificaciones push con IA, primero configure la entrega y abra Generar contenido.

1. Después de crear y configurar su entrega de notificaciones push, haga clic en **[!UICONTROL Editar contenido]**. [Más información](../push/create-push.md)

1. Acceda al menú **[!UICONTROL Mostrar contenido generado]**.

   ![Captura de pantalla que muestra el menú Mostrar contenido generado](assets/push-img-1.png){zoomable="yes"}

### Generar imagen {#mobile-generate-content}

Después de acceder a Generar contenido, puede ajustar la configuración de generación para crear imágenes que se alineen con su marca y admitan los objetivos de las notificaciones push. Configure los parámetros de solicitud e imagen para generar imágenes optimizadas para pantallas móviles.

1. Select su **[!UICONTROL marca]** para garantizar que el contenido generado por IA se ajuste a las especificaciones de su marca. [Más información](brands.md) sobre marcas.

1. Ajuste el contenido describiendo lo que desea generar en el campo **[!UICONTROL Preguntar]**.

   Si está buscando ayuda para crear su mensaje, acceda a la **[!UICONTROL Biblioteca de mensajes]**, que proporciona una amplia gama de ideas para mejorar sus campañas. [Más información sobre las prácticas recomendadas para los mensajes](ai-assistant-prompting-guide.md)

   ![Generar contenido con campo de solicitud y opciones](assets/push-img-2.png){zoomable="yes"}

1. Select **[!UICONTROL Image]** para generar recursos solamente.

1. Elija su **[!UICONTROL configuración de imagen]**:

   * **[!UICONTROL Modelo generador]**: Select del **[!UICONTROL modelo Adobe]** listo para usar, el **[!UICONTROL modelo de socio]** para funciones especializadas o **[!UICONTROL modelos personalizados]** entrenados en los recursos de su marca. [Más información](generative-models.md)
   * **[!UICONTROL Tipo de contenido]**: Categorice la naturaleza del elemento visual y distinga entre distintas formas de representación visual, como fotografías, gráficos o arte.
   * **[!UICONTROL Intensidad visual]**: controla el impacto de la imagen ajustando su intensidad. Un ajuste más bajo (2) crea un aspecto más suave y restringido, mientras que un ajuste más alto (10) hace que la imagen sea más vibrante y visualmente potente.
   * **[!UICONTROL Iluminación]**: ajusta la iluminación de la imagen para dar forma a su atmósfera y resaltar elementos específicos.
   * **[!UICONTROL Composición]**: organice los elementos dentro del marco de la imagen.

     ![Captura de pantalla que muestra las opciones de configuración de imagen](assets/push-img-3.png){zoomable="yes"}

1. En el menú **[!UICONTROL Contenido de referencia]**, haga clic en **[!UICONTROL Cargar archivo]** para agregar cualquier recurso de marca que contenga contenido que pueda proporcionar IA de contexto adicional o seleccione uno cargado anteriormente.

   Los archivos cargados anteriormente están disponibles en la lista desplegable **[!UICONTROL Contenido de referencia cargado]**. Simplemente, cambie los recursos que desee incluir en la generación.

1. Una vez que la solicitud esté lista, haga clic en **[!UICONTROL Generar]**.

### Refinamiento y finalización {#mobile-refine-finalize}

Después de generar variaciones de imagen para los mensajes móviles, puede ajustar los resultados para asegurarse de que cumplen con sus requisitos exactos.

1. Después de la generación, examine **[!UICONTROL Variaciones]**.

1. Haga clic en el icono de porcentaje para ver su **[!UICONTROL puntuación de alineación de marca]** e identificar cualquier desalineación con su marca.

   Más información sobre [puntuación de alineación de marca](../content/brands-score.md).

   ![](assets/push-img-4.png){zoomable="yes"}

1. Haga clic en **[!UICONTROL Vista previa]** para examinar las **[!UICONTROL variaciones]**.

1. Abra la pestaña **[!UICONTROL Alineación de marca]** para ver cómo se ajusta su contenido a las [directrices de marca](brands.md).

1. Haga clic en **[!UICONTROL Select]** cuando encuentre el contenido apropiado.

Una vez definido el contenido, la audiencia y la programación, prepare la entrega push. [Más información](../monitor/prepare-send.md)
