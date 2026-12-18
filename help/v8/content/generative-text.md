---
audience: end-user
title: Contenido generativo
description: Obtenga información sobre cómo generar experiencias de contenido de texto mediante IA
exl-id: da60d57e-d17f-40eb-9c24-0bfea940d236
TQID: 'https://experienceleague.adobe.com/yV28iGW0nS-R6ZgQnfOrpfZlCzQu-1Ng1TH6aWD8QOg'
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
topic_v2:
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
source-git-commit: f8cc0a9e5b44e86d5d816361332deb22e4bcdeb9
workflow-type: tm+mt
source-wordcount: '1490'
ht-degree: 2%
---
# Generar texto {#generative-text}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda a configurar mensajes y configuraciones de texto para correos electrónicos y páginas de aterrizaje en Adobe Campaign Web, refinar las variaciones generadas y producir texto para notificaciones push y mensajes SMS que se ajuste a su marca y a sus objetivos de comunicación.

>[!ENDSHADEBOX]

>[!IMPORTANT]
>
>Antes de empezar a usar esta capacidad, lea las [Protecciones y limitaciones](generative-gs.md#generative-guardrails) relacionadas.
></br>
>
>Debe aceptar un [acuerdo de usuario](https://www.adobe.com/es/legal/licenses-terms/adobe-dx-gen-ai-user-guidelines.html){target="_blank"} antes de usar IA para generar contenido en Adobe Campaign Web. Para obtener más información, póngase en contacto con su representante Adobe.

Utilice IA en la web de Adobe Campaign para generar texto atractivo que resuene con la audiencia. Tanto si mejora la copia de correo electrónico, crea contenido de página de aterrizaje persuasivo, escribe mensajes de notificación push o redacta texto SMS, la IA le ayuda a proporcionar una comunicación clara e impactante.

## Para correo electrónico y páginas de destino {#email-web-channels}

Utilice IA para generar contenido de texto de alta calidad para sus envíos de correo electrónico y páginas de aterrizaje. Esta capacidad le permite crear mensajes atractivos y en la marca que se conectan con su audiencia en puntos de contacto digitales.

### Acceso y configuración {#access-configure}

Antes de empezar a generar contenido de texto con IA, debe configurar la entrega y acceder al editor de contenido. Siga estos pasos para preparar su espacio de trabajo y abrir el panel Generar contenido.

1. Cree y configure su envío:

   * **Correo electrónico**: Después de crear y configurar tu envío de correo electrónico, haz clic en **[!UICONTROL Editar contenido]**. [Más información](../email/create-email-content.md)
   * **Página de aterrizaje**: Después de crear y configurar la página de aterrizaje, haga clic en **[!UICONTROL Editar contenido]**. [Más información](../landing-pages/create-lp.md)

1. Select usa un **[!UICONTROL componente Texto]** para segmentar contenido específico y acceder al menú **[!UICONTROL Generar contenido]**.

   ![Captura de pantalla que muestra la selección de componentes de texto en Adobe Campaign Web](assets/text-genai-1.png){zoomable="yes"}

### Generar texto {#generate-content}

Aprenda a crear mensajes claros, ajustar la configuración y generar texto adaptado mediante IA, lo que garantiza que la mensajería se ajuste a los objetivos de comunicación y de marca.

1. Select su **[!UICONTROL marca]** para garantizar que el contenido generado por IA se ajuste a las especificaciones de su marca. [Más información](brands.md) sobre marcas.

1. Ajuste el contenido describiendo lo que desea generar en el campo **[!UICONTROL Preguntar]**.

   Si necesita ayuda para redactar el mensaje, acceda a la **[!UICONTROL Biblioteca de mensajes]**, que ofrece una amplia gama de ideas para mejorar los envíos. [Más información sobre las prácticas recomendadas para los mensajes](ai-assistant-prompting-guide.md)

   ![Captura de pantalla que muestra la biblioteca de mensajes en Adobe Campaign Web](assets/text-genai-2.png){zoomable="yes"}

1. Adapte el mensaje utilizando la opción **[!UICONTROL Configuración de texto]**:

   * **[!UICONTROL Estrategia de comunicación]**: elige el estilo de comunicación más adecuado para el texto generado.
   * **[!UICONTROL Idiomas]**: elige el idioma del contenido generado.
   * **[!UICONTROL Tono]**: Asegúrese de que el tono del correo electrónico resuene en la audiencia. Tanto si desea sonar informativa, lúdica o persuasiva, AI adapta el mensaje en consecuencia.
   * **Longitud del texto**: utilice el control deslizante para seleccionar la longitud deseada del texto.

     ![Captura de pantalla que muestra las opciones de configuración de texto en Adobe Campaign Web](assets/text-genai-4.png){zoomable="yes"}

1. En el menú **[!UICONTROL Contenido de referencia]**, haga clic en **[!UICONTROL Cargar archivo]** para agregar cualquier recurso de marca que contenga contenido que pueda proporcionar IA de contexto adicional o seleccione uno cargado anteriormente.

   Los archivos cargados anteriormente están disponibles en la lista desplegable **[!UICONTROL Contenido de referencia cargado]**. Simplemente, cambie los recursos que desee incluir en la generación.

1. Una vez que la solicitud esté lista, haga clic en **[!UICONTROL Generar]**.

### Refinamiento y finalización {#refine-finalize}

Aprenda a revisar el texto generado, realizar refinamientos y aplicar personalizaciones para finalizar el contenido, creando mensajes atractivos y refinados listos para su envío.

1. Examine las **[!UICONTROL variaciones]** generadas.

1. Haga clic en el icono de porcentaje para ver su **[!UICONTROL puntuación de alineación de marca]** e identificar cualquier desalineación con su marca.

   Más información sobre [puntuación de alineación de marca](brands-score.md).

   ![](assets/text-genai-6.png){zoomable="yes"}

1. Haz clic en **[!UICONTROL Vista previa]** para ver una versión en pantalla completa de la variación seleccionada o en **[!UICONTROL Aplicar]** para reemplazar el contenido actual.

1. Vaya a la opción **[!UICONTROL Refinar]** en la ventana de **[!UICONTROL vista previa]** para obtener acceso a características de personalización adicionales:

   * **[!UICONTROL Usar como contenido de referencia]**: la variante elegida sirve como contenido de referencia para generar otros resultados.
   * **[!UICONTROL Elaborar]**: amplía temas específicos y proporciona detalles adicionales para una mejor comprensión y participación.
   * **[!UICONTROL Resumir]**: condense los puntos clave en resúmenes claros y concisos para atraer la atención y alentar a que sigan leyendo.
   * **[!UICONTROL Reformular]**: reformula tu mensaje de diferentes maneras, manteniendo tu escritura fresca y atractiva para diversas audiencias.
   * **[!UICONTROL Use un lenguaje más sencillo]**: Simplifique su idioma para garantizar la claridad y accesibilidad para una audiencia más amplia.
   * **[!UICONTROL Traducir]**: Simplifique su idioma para garantizar la claridad y accesibilidad para una audiencia más amplia.

   También puedes cambiar el **[!UICONTROL tono]** y la **[!UICONTROL estrategia de comunicación]** de tu texto.

   ![Captura de pantalla que muestra las opciones de refinamiento en Adobe Campaign Web](assets/text-genai-5.png){zoomable="yes"}

1. Abra la pestaña **[!UICONTROL Alineación de marca]** para ver cómo se ajusta su contenido a las [directrices de marca](../content/brands.md).

1. Haz clic en **[!UICONTROL Select]** cuando encuentres el contenido apropiado.

1. Inserte campos de personalización para personalizar el contenido en función de los datos del perfil. A continuación, haga clic en el botón **[!UICONTROL Simular contenido]** para controlar la renderización y comprobar la configuración de personalización con perfiles de prueba. [Más información](../preview-test/preview-content.md)

1. Revise y active el contenido:
   * **Correo electrónico**: Una vez que haya definido el contenido, la audiencia y la programación, estará listo para preparar su envío de correo electrónico. [Más información](../monitor/prepare-send.md)
   * **Página de aterrizaje**: Una vez que la página de aterrizaje esté lista, puede publicarla para que esté disponible para usarla en un mensaje. [Más información](../landing-pages/create-lp.md)

## Para canales móviles {#mobile-channels}

Utilice IA para generar contenido de texto atractivo para sus notificaciones push y mensajes SMS, lo que le ayuda a crear comunicaciones móviles atractivas que se conectan con su audiencia en todos los puntos de contacto móviles.

### Acceso y configuración {#mobile-access-configure}

Antes de empezar a generar texto con IA para canales móviles, debe configurar la entrega y acceder a Generar contenido.

1. Cree y configure su envío móvil:
   * **Notificaciones push**: después de crear y configurar la entrega de notificaciones push, haga clic en **[!UICONTROL Editar contenido]**. [Más información](../push/create-push.md)
   * **SMS**: después de crear y configurar tu envío de SMS, haz clic en **[!UICONTROL Editar contenido]**. [Más información](../sms/create-sms.md)

1. Personalice el mensaje según sea necesario:
   * **Notificaciones push**: [Más información](../push/content-push.md)
   * **SMS**: [Más información](../sms/content-sms.md)

1. Acceda al menú **[!UICONTROL Mostrar contenido generado]**.

   ![Captura de pantalla que muestra el menú Mostrar contenido generado](assets/sms-genai-1.png){zoomable="yes"}

### Generar texto {#mobile-generate-content}

Una vez que haya accedido a Generar contenido, puede configurar los ajustes de generación para crear contenido móvil que coincida con su marca y los objetivos de entrega. Personalice los parámetros de texto, añada recursos de marca y proporcione indicadores para guiar a la IA en la generación de variaciones relevantes.

1. Select su **[!UICONTROL marca]** para garantizar que el contenido generado por IA se ajuste a las especificaciones de su marca. [Más información](brands.md) sobre marcas.

1. Ajuste el contenido describiendo lo que desea generar en el campo **[!UICONTROL Preguntar]**.

   Si está buscando ayuda para redactar el mensaje, acceda a la **[!UICONTROL Biblioteca de mensajes]**, que proporciona una amplia gama de ideas para mejorar su envío. [Más información sobre las prácticas recomendadas para los mensajes](ai-assistant-prompting-guide.md)

   ![Generar contenido con campo de solicitud y opciones](assets/sms-genai-2.png){zoomable="yes"}

1. **Para las notificaciones push**, elige el campo de texto que quieras generar: **[!UICONTROL Título]**, **[!UICONTROL Subtítulo]** y/o **[!UICONTROL Mensaje]**.

1. Adapte el mensaje con la opción **[!UICONTROL Configuración de texto]**:

   * **[!UICONTROL Estrategia de comunicación]**: elige el estilo de comunicación más adecuado para el texto generado.
   * **[!UICONTROL Idiomas]**: elige el idioma del contenido generado.
   * **[!UICONTROL Tono]**: el tono debería interesar a su audiencia. Tanto si desea sonar informativa, lúdica o persuasiva, la IA puede adaptar el mensaje en consecuencia.
   * **[!UICONTROL Longitud]**: Select especifica la longitud del contenido mediante el regulador de intervalo.

     ![Panel de configuración de texto](assets/sms-genai-3.png){zoomable="yes"}

1. En el menú **[!UICONTROL Contenido de referencia]**, haga clic en **[!UICONTROL Cargar archivo]** para agregar cualquier recurso de marca que contenga contenido que pueda proporcionar IA de contexto adicional o seleccione uno cargado anteriormente.

   Los archivos cargados anteriormente están disponibles en la lista desplegable **[!UICONTROL Contenido de referencia cargado]**. Simplemente, cambie los recursos que desee incluir en la generación.

1. Una vez que la solicitud esté lista, haga clic en **[!UICONTROL Generar]**.

### Refinamiento y finalización {#mobile-refine-finalize}

Después de generar variaciones de texto para los mensajes móviles, puede ajustar los resultados para asegurarse de que cumplen con los requisitos exactos. Revise la alineación de la marca, ajuste el tono y el idioma y prepare el contenido para su activación.

1. Después de la generación, examine **[!UICONTROL Variaciones]**.

1. Haga clic en el icono de porcentaje para ver su **[!UICONTROL puntuación de alineación de marca]** e identificar cualquier desalineación con su marca.

   Más información sobre [puntuación de alineación de marca](brands-score.md).

   ![Refinar menú](assets/sms-genai-4.png){zoomable="yes"}

1. Haga clic en **[!UICONTROL Vista previa]** para ver una versión en pantalla completa de la variación seleccionada o haga clic en **[!UICONTROL Aplicar]** para reemplazar el contenido actual.

1. Vaya a la opción **[!UICONTROL Refinar]** en la ventana de **[!UICONTROL vista previa]** para obtener acceso a características de personalización adicionales:

   * **[!UICONTROL Usar como contenido de referencia]**: la variante elegida servirá como contenido de referencia para generar otros resultados.

   * **[!UICONTROL Reformular]**: vuelva a escribir el mensaje conservando su significado. Esta opción le ayuda a generar frases alternativas, mejorar el flujo o ajustar el estilo sin cambiar el mensaje principal.

   * **[!UICONTROL Use un lenguaje más sencillo]**: Use IA para editar o perfeccionar su idioma, lo que garantiza claridad y accesibilidad para una audiencia más amplia.

   * **[!UICONTROL Traducir]**: Simplifique su idioma para garantizar la claridad y accesibilidad para una audiencia más amplia.

   * **[!UICONTROL Cambiar tono]**: Ajuste el tono del mensaje para que coincida mejor con su estilo de comunicación, es decir, para que sea más amable, profesional, urgente o inspirador.

   * **[!UICONTROL Cambiar estrategia de comunicación]**: modifique el enfoque de mensajería en función de sus objetivos, como crear urgencia o enfatizar atractivo interesante.

     ![Variaciones de texto generadas con la puntuación de alineación de marca](assets/sms-genai-5.png){zoomable="yes"}

1. Abra la pestaña **[!UICONTROL Alineación de marca]** para ver cómo se ajusta su contenido a las [directrices de marca](brands.md).

1. Haga clic en **[!UICONTROL Select]** cuando encuentre el contenido apropiado.

1. Inserte campos de personalización para personalizar el contenido en función de los datos de perfiles. A continuación, haga clic en el botón **[!UICONTROL Simular contenido]** para controlar la renderización y compruebe la configuración de personalización con perfiles de prueba. [Más información](../personalization/personalize.md)

1. Revise y active el contenido:
   * **Notificación push**: cuando haya definido el contenido, la audiencia y la programación, estará listo para preparar la entrega de notificaciones push. [Más información](../push/send-push.md)
   * **SMS**: una vez que tu SMS esté listo, puedes publicarlo para que esté disponible para usarlo en un mensaje. [Más información](../sms/send-sms.md)
