---
title: Lo que puede hacer
description: Descubra lo que Adobe Coworker puede hacer en Adobe Campaign con mensajes de ejemplo, los mensajes que sugiere en cada página y un ejemplo
feature: Overview
role: User
level: Beginner
mini-toc-levels: 2
exl-id: 5a2eb212-5bd7-48db-9631-849e7920d7e2
product_v2:
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: d0e9f0b2-1f2b-4134-9844-49cd4e950f27
    internal-label: Campaign v8
  - id: ccdd4c6f-8203-4e89-85f0-79883f86f5fd
    internal-label: Campaign v8 Web User Interface
feature_v2:
  - id: 237333ba-90fa-554c-bc8d-2047e6173477
    internal-label: Cross Channel Orchestration
subfeature_v2:
  - id: b2044d1a-3b9b-4bf9-af40-0a221e7e1e53
    internal-label: AI Assistant
  - id: fdac7813-bd56-47ae-9f6d-fa94ad1c5dee
    internal-label: Overview
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: df4469c72d42165c5edc7cfe60d59a556322f2f4
workflow-type: tm+mt
source-wordcount: '1507'
ht-degree: 1%
---
# Lo que puede hacer {#what-you-can-do}

>[!BEGINSHADEBOX]

**En esta página:** Aprenda lo que puede pedirle a su compañero que haga en Adobe Campaign, qué le pide que comience y cómo una sola conversación pasa de una idea a un correo electrónico de oferta.

>[!ENDSHADEBOX]

En Adobe Campaign, el colaborador ofrece habilidades en estas funciones:

* **[Descubrir](#discover):** Busque campañas, flujos de trabajo, envíos y plantillas y obtenga información detallada sobre un objeto.
* **[Generar flujos de trabajo](#build-workflows):** Describa un flujo de trabajo y obtenga un borrador validado para revisarlo.
* **[Ejecutar y supervisar](#run-monitor):** Controle los flujos de trabajo y comprenda por qué las ejecuciones fallan.
* **[Envíos y contenido](#deliveries):** Cree y actualice envíos de correo electrónico, SMS, iOS push y Android.
* **[Assets](#assets):** Cargue, publique y adjunte imágenes y archivos.
* **[Informes de rendimiento](#reporting):** Extraer los 18 informes de envío integrados de Campaign como datos.
* **[Modelo de datos](#data-model):** Explore esquemas y extienda el modelo de datos con tablas personalizadas.

A continuación se describe cada capacidad, con ejemplos de indicadores que puede utilizar.

## Descubrir {#discover}

Busque con términos comerciales en lugar de crear consultas en la consola.

* Busque campañas, flujos de trabajo y envíos por nombre, carpeta, estado, propietario o fecha.
* Examine las plantillas de entrega y contenido listas para reutilizar para nuevos envíos.
* Busque flujos de trabajo según su contenido; por ejemplo, todos los flujos de trabajo que envían SMS.
* Obtenga recuentos exactos, como cuántos flujos de trabajo se están ejecutando ahora.
* Obtenga todos los detalles sobre un objeto: sus actividades, flujo y envíos vinculados.

+++**Mensajes de ejemplo**

* &quot;Mostrar flujos de trabajo modificados en la última semana&quot;.
* &quot;¿Qué flujos de trabajo envían correo electrónico y están en pausa?&quot;
* &quot;Enumerar las entregas en la campaña Rebajas de primavera&quot;.

+++

## Generar flujos de trabajo {#build-workflows}

Describa el flujo de trabajo que necesita y obtenga un borrador para revisarlo. No se escribe nada en Campaign hasta que apruebe el borrador.

1. **Describir:** diga lo que debe hacer el flujo de trabajo, con sus propias palabras.
1. **Borrador:** Se genera un borrador, normalmente en unos minutos.
1. **Revisión:** Vea cada paso y sus condiciones en inglés sin formato.
1. **Refinar:** Solicitar cambios. El borrador se actualiza y se vuelve a comprobar.
1. **Guardar:** Elija un nombre y una carpeta. Se obtiene un vínculo para abrir el flujo de trabajo.

También puede editar los flujos de trabajo existentes del mismo modo (se conserva una copia de seguridad), comprobar si hay errores en algún flujo de trabajo antes de que se ejecute y redirigir sus actividades de envío a otro envío o plantilla. Guardar un flujo de trabajo nunca lo inicia.

+++**Mensajes de ejemplo**

* &quot;Borrador de un flujo de trabajo de audiencia para destinatarios con una dirección de correo electrónico&quot;.
* &quot;Mostrar qué campos de pedido podrían enriquecer una audiencia, marcando relaciones &quot;uno a varios&quot;.&quot;
* &quot;Busque flujos de trabajo dirigidos a destinatarios a los que les faltan direcciones de correo electrónico&quot;.

+++

## Ejecución y monitorización de flujos de trabajo {#run-monitor}

Mantenga los flujos de trabajo en funcionamiento y sepa por qué se detienen.

**Control**

* Iniciar, pausar, reanudar y detener un flujo de trabajo.
* Reinicie un flujo de trabajo o ejecútelo como una simulación (ejecución en seco).
* Activar un flujo de trabajo en espera.
* Limpie los registros antiguos y las tareas finalizadas.

**Supervisar y solucionar problemas**

* Obtenga un resumen de estado para hasta 10 flujos de trabajo a la vez.
* Lea el registro de errores para ver por qué ha fallado una ejecución.
* Ver cuándo se ejecutó un flujo de trabajo por última vez y cómo se inició.
* Buscar flujos de trabajo fallidos, paralizados u olvidados.

+++**Mensajes de ejemplo**

* &quot;¿Qué flujos de trabajo tienen errores actualmente?&quot;
* &quot;Explique los errores de flujo de trabajo más recientes en lenguaje sencillo y sugiera qué comprobar primero&quot;.
* &quot;¿Qué flujos de trabajo programados aparecen con retraso según la programación configurada?&quot;
* &quot;¿Qué flujos de trabajo están esperando aprobación o un evento externo?&quot;

+++

## Envíos y contenido {#deliveries}

Cree y ajuste envíos de correo electrónico, SMS, iOS push y Android desde sus plantillas.

* Cree envíos a partir de una plantilla de envíos o cree nuevas plantillas.
* Configure el contenido: asunto, HTML, texto, remitente y respuesta.
* Reutilice los diseños de correo electrónico guardados como cuerpo de un nuevo correo electrónico.
* Actualizar borradores sin perder el resto del contenido.
* Establezca las opciones de correo electrónico: direcciones de rechazo y error, codificación y cancelación de suscripción de un solo clic.
* Añadir etiquetas de análisis web a los envíos de correo electrónico.
* Conecte una entrega a la actividad envío de un flujo de trabajo.
* Prepare una entrega para comprobar la segmentación y la personalización. Lo envía desde Campaign.

+++**Mensajes de ejemplo**

* &quot;Mostrar los envíos realizados durante los últimos siete días con su estado y enviar volumen&quot;.
* &quot;¿Qué borradores de envíos de correo electrónico tienen líneas de asunto vacías o contenido de mensaje faltante?&quot;
* &quot;¿Qué borradores de envíos de correo electrónico contienen campos de personalización que no se pueden resolver a partir de los datos de destino?&quot;
* &quot;¿Qué envíos preparados siguen teniendo advertencias que es necesario revisar?&quot;

+++

## Recursos {#assets}

Incluya imágenes y archivos en sus mensajes.

1. **Cargar:** Traer un archivo desde un vínculo público, hasta 10 MB.
1. **Elegir almacenamiento:** Use el almacenamiento público para las imágenes mostradas en un mensaje de correo electrónico o el almacenamiento privado para los archivos adjuntos.
1. **Publicar:** Haga que un archivo privado sea público más tarde, si es necesario.
1. **Adjuntar o vincular:** Adjunte un archivo a un envío u obtenga su vínculo público.

+++**Mensaje de ejemplo**

* &quot;Sube esta imagen de banner y dame su enlace público.&quot;

+++

## Informes de rendimiento {#reporting}

Obtenga los 18 informes de envío integrados de Campaign como datos, para una entrega, una lista de envíos o una campaña completa. Las tarifas se vuelven a calcular a partir de los totales reales, por lo que los informes combinados siguen siendo precisos.

* **Alcance:** Resumen de envíos, estadísticas por envío, exclusiones y rendimiento de envíos.
* **Envío:** causas de rechazo, rechazos por dominio y resultados por proveedor de correo electrónico.
* **Participación:** abre y hace clic en el transcurso del tiempo, la hora del día y el día de la semana, los vínculos en los que más se hizo clic, y los dispositivos, sistemas y exploradores.
* **Uso compartido:** Lo comparte por red social y aperturas mensuales, visitantes y recursos compartidos.

+++**Mensajes de ejemplo**

* &quot;Resume el rendimiento de las entregas de correo electrónico de los últimos siete días&quot;.
* &quot;¿Qué envíos de correo electrónico tuvieron las tasas de devolución más altas en los últimos siete días?&quot;
* &quot;¿Qué vínculos han recibido la mayor cantidad de clics en los envíos de correo electrónico en los últimos siete días?&quot;
* &quot;Compare las entregas de correo electrónico enviadas en los últimos siete días con las enviadas en los últimos siete días&quot;.

+++

## Modelo de datos {#data-model}

Comprenda y amplíe su modelo de datos de.

**Explorar**

* Ver todos los esquemas de la instancia.
* Ver los campos, vínculos, listas de valores y claves de una tabla.
* Lea las filas de cualquier tabla.
* Consulte cómo se conectan las tablas, por ejemplo, los destinatarios a los pedidos.

**Extender**

* Cree una tabla personalizada a partir de una descripción sencilla.
* Todas las definiciones se comprueban antes de guardar nada.
* Previsualice primero el cambio de la base de datos y, a continuación, aplíquelo.

+++**Mensajes de ejemplo**

* &quot;¿Qué esquemas personalizados están disponibles en esta instancia?&quot;
* &quot;¿Qué esquemas personalizados amplían el esquema de destinatario?&quot;
* &quot;¿Hay referencias rotas entre esquemas?&quot;
* &quot;¿Qué esquemas y campos hacen referencia los flujos de trabajo?&quot;

+++

## Indicaciones sugeridas {#suggested-prompts}

Cuando abre Compañero de trabajo desde una página de la interfaz de Campaign, sugiere mensajes relacionados con esa página. Puede usarlas tal cual, o como punto de partida para sus propias preguntas.

+++**Hogar**

* &quot;Proporcióneme una descripción general del estado de esta instancia de Campaign&quot;.
* &quot;¿Qué problemas operativos necesitan mi atención en este momento?&quot;
* &quot;Resumir la actividad del flujo de trabajo durante los últimos siete días&quot;.
* &quot;¿Qué flujos de trabajo y esquemas se han modificado recientemente?&quot;
* &quot;¿Qué envíos tuvieron las tasas de errores más altas en los últimos siete días?&quot;
* &quot;¿Por qué se excluyó a los destinatarios de las entregas durante los últimos siete días?&quot;
* &quot;¿Qué objetos no han registrado actividad en los últimos 90 días?&quot;
* &quot;Proponer una revisión de limpieza con pruebas de apoyo, sin eliminar nada&quot;.

+++

+++**Flujos de trabajo**

* &quot;¿Qué flujos de trabajo tienen errores actualmente?&quot;
* &quot;¿Qué flujos de trabajo han registrado la mayor cantidad de errores en los últimos siete días?&quot;
* &quot;¿Qué flujos de trabajo están en pausa?&quot;
* &quot;¿Qué flujos de trabajo se ejecutaron hoy y cuántas veces se ejecutó cada uno?&quot;
* &quot;¿Qué flujos de trabajo están tardando más que sus ejecuciones recientes?&quot;
* &quot;¿Qué flujos de trabajo escriben en la misma lista o destino de salida?&quot;
* &quot;¿Qué flujos de trabajo se han editado desde la última ejecución?&quot;
* &quot;Borrador de un flujo de trabajo de audiencia para destinatarios con una dirección de correo electrónico&quot;.

+++

+++**Esquemas**

* &quot;¿Qué esquemas personalizados están disponibles en esta instancia?&quot;
* &quot;¿Qué esquemas se modificaron en los últimos siete días?&quot;
* &quot;¿Qué campos de destinatario son personalizados y para qué se utilizan?&quot;
* &quot;¿Qué esquemas no tienen descripciones?&quot;
* &quot;¿Cuántos valores de correo electrónico duplicados existen en los datos del destinatario?&quot;
* &quot;¿Qué esquemas personalizados no tienen referencias de flujo de trabajo detectadas?&quot;
* &quot;Proponer mejoras del modelo de datos y explicar su impacto sin aplicar cambios&quot;.

+++

+++**Entregas**

* &quot;¿Qué envíos están programados para realizarse en los próximos siete días?&quot;
* &quot;¿Qué envíos han registrado errores en los últimos siete días?&quot;
* &quot;¿Qué envíos excluyeron la mayor parte de su audiencia objetivo?&quot;
* &quot;¿Qué errores de entrega se repiten con mayor frecuencia, agrupados por motivo de error?&quot;
* &quot;¿Qué dominios de correo electrónico representan la mayor cantidad de mensajes fallidos en los últimos siete días?&quot;
* &quot;¿Qué envíos generaron la mayor cantidad de bajas en los últimos 30 días?&quot;
* &quot;Sugerir mejoras en futuros envíos en función de los resultados de los últimos 30 días&quot;.

+++

+++**Campañas**

* &quot;Mostrar campañas programadas para los próximos 30 días con su estado actual&quot;.
* &quot;¿Qué campañas se ven afectadas por flujos de trabajo fallidos o en pausa?&quot;
* &quot;¿Qué campañas tienen envíos en espera de aprobación?&quot;
* &quot;Resumir los resultados de la campaña de los últimos 30 días, agrupados por canal&quot;.
* &quot;¿Qué campañas se superponen en las fechas configuradas durante los próximos 30 días?&quot;
* &quot;¿Qué campañas tuvieron las tasas más altas de cancelación de suscripción en los últimos 30 días?&quot;
* &quot;Redacte un informe para una campaña de seguimiento utilizando los resultados de participación recientes, sin guardar nada&quot;.

+++

## Ejemplo: de idea a correo electrónico de oferta {#example}

En una sola conversación, puede pasar de una idea a un correo electrónico de oferta. Por ejemplo, pregunte a su compañero: &quot;Dirija los destinatarios de California con un nuevo correo electrónico de oferta&quot;.

1. **Buscar:** El compañero busca los campos de destinatario, como el código de estado.
1. **Borrador:** Crea el flujo de trabajo de direccionamiento y le muestra una vista previa para revisarla.
1. **Crear:** Crea el correo electrónico a partir de la plantilla y el diseño guardado.
1. **Comprobación:** Valida el flujo de trabajo y prepara la entrega.
1. **Informe:** Después de realizar la entrega, extrae las aperturas, los clics y los rebotes.

Usted aprueba cada paso que cambia algo y realiza la entrega desde Campaign.
