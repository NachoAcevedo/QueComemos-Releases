# ¿Qué comemos?

Aplicación Android local para organizar recetas, mantener la Alacena y completar automáticamente un plan móvil de siete días sin perder variedad.

La documentación interna para desarrollo está indexada en [`docs/README.md`](docs/README.md). Esa carpeta no se incluye en el APK.

## Estado actual

- Versión: **0.41.0 - Actualizaciones** (`versionCode 246`).
- Android mínimo: Android 8.0 / API 26.
- Paquete: `com.nacho.quecomemos`.
- Proyecto principal: `C:\Users\nacho\Documents\AndroidApp\QueComemos`.
- APK publicados: `C:\Users\nacho\Documents\AndroidApp\QueComemos\releases`.
- Último APK publicado: `releases\QueComemos-v0.41.0-Actualizaciones.apk`.
- La información sigue guardándose localmente. Opcionalmente puede sincronizarse con otros dispositivos mediante Firebase y una clave compartida.

## Resumen de funciones

Las reglas canónicas de desarrollo y entrega están en [AGENTS.md](AGENTS.md).

### Ruleta y variedad

- Al elegir Ruleta desde la planificación se abre un popup y el giro comienza automáticamente con la animación segmentada histórica.
- Al elegir otra comida se excluye la receta recién sorteada cuando existe otra opción válida.
- Cada receta tiene frecuencia Baja, Normal o Alta, usada como peso probabilístico.
- El bloqueo se configura mediante una categoría de comida asignada a cada receta y se calcula contra la fecha que se está planificando.
- Las recetas que comparten categoría respetan el mismo período sin repetición; una receta sin categoría no queda bloqueada.
- El bloqueo pertenece a la categoría de comida, mientras que la prioridad Baja, Normal o Alta se configura individualmente en cada receta.
- La opción “Priorizar Alacena” permite intentar primero las recetas preparables. Si no hay ninguna, se mantienen las demás opciones permitidas para completar el plan.
- Los acompañamientos habilitados se sortean de forma aleatoria y se evita repetir inmediatamente cuando hay alternativas.

### Plan de los próximos siete días

- Planificación destaca la comida de hoy y muestra los próximos seis días en la misma pantalla.
- Hoy y cada tarjeta del Plan muestran la secuencia completa de estados: Freezer y Preparación cuando corresponden, seguida siempre por Ingredientes, Comenzar a cocinar y Alacena.
- Ingredientes se calcula continuamente desde las existencias obligatorias; Comenzar a cocinar y los demás pasos se pueden marcar o revertir y se sincronizan entre dispositivos vinculados.
- Siempre comprende hoy y los seis días siguientes; no representa una semana fija de domingo o lunes.
- Cada fecha admite una sola comida.
- La ruleta planifica el próximo día libre por defecto y permite elegir otro día libre dentro de esos siete.
- El plan muestra comida, acompañamiento e ingredientes.
- Los ingredientes se despliegan; cada ingrediente obligatorio faltante aparece individualmente en rojo con una alerta.
- El gesto de retroceso desde el resultado restaura la pantalla inicial con el resumen del plan y el botón para girar.

### Recetas y Alacena

- Cada receta es una entidad directa con nombre, icono, frecuencia y estado en la ruleta.
- Una pulsación prolongada abre el menú con Editar, Copiar, Seleccionar y Eliminar. El toque normal abre el detalle.
- Cada receta puede marcarse como proveniente del freezer y admite ingredientes obligatorios u opcionales, sin cantidades.
- Cada receta puede tener varias categorías de comida. La primera sugiere un ícono que se puede cambiar manualmente.
- Las categorías se administran desde el selector del editor de recetas. Las secciones de Alacena se administran desde el selector del editor de ingredientes.
- La búsqueda flotante de Recetas encuentra resultados por nombre, categoría o ingrediente.
- La Alacena se genera a partir de los ingredientes utilizados por las recetas; no define las recetas.
- La disponibilidad de la Alacena puede usarse como prioridad mediante un control en Ajustes.
- Los cambios de orden no hacen saltar elementos mientras se editan; se reflejan al recargar la pantalla.

### Guarniciones

- Se administra desde la pestaña `Guarniciones` de Recetas.
- Existe una lista general editable de guarniciones.
- Cada receta puede asociar acompañamientos de esa lista y habilitarlos o deshabilitarlos.
- Al agregar una comida al plan se propone uno aleatoriamente y se puede cambiar desde un desplegable.

### Salsas

- Se administra desde la pestaña `Salsas` de Recetas.
- Existe una lista general editable de salsas, independiente de los acompañamientos.
- Cada receta puede asociar y habilitar salsas de esa lista.
- Al sortear una comida con salsas se propone automáticamente una salsa activa al azar y se puede cambiar desde un desplegable.
- Una receta puede usar acompañamientos o salsas, nunca ambos. Asignar un elemento de un tipo elimina las asignaciones del otro tipo.
- El plan semanal guarda y muestra la salsa seleccionada.

### Recordatorios y ajustes

- Preparación, Freezer e Ingredientes pendientes tienen recordatorios independientes, cada uno activable y con horario editable.
- El horario anterior se conserva para Preparación; Freezer comienza a las 09:00 y solo avisa para recetas marcadas como provenientes del freezer.
- La notificación diaria separa visualmente la comida, las acciones y los ingredientes faltantes.
- Las tareas de preparación pueden marcarse como realizadas desde la notificación o el plan semanal; el estado se sincroniza inmediatamente mediante el GUID.
- Aviso para planificar cuando se habilita un nuevo día, activable y programado a las 00:00.
- Cuando el plan está completo, el botón de giro informa cuánto falta para que se habilite el siguiente día.
- Las ayudas de Ajustes usan el icono `?` y se muestran como mensajes breves.

### Datos

- Persistencia local con Room y preferencias con DataStore.
- Importación, exportación y combinación de listas mediante JSON.
- Historial de resultados y opción para borrarlo.
- Sincronización opcional mediante clave para Recetas, categorías de comida, plan, Alacena, ingredientes, Acompañamientos y Salsas. Cada entidad se almacena por separado y solamente se publica la que cambió.
- Horarios, activación de recordatorios y demás preferencias de usuario permanecen locales en cada dispositivo. Las copias JSON manuales sí conservan esos ajustes.
- El plan se publica inmediatamente al cambiar y los demás datos compartidos se comprueban una vez por día.

## Evolución de versiones

### 0.41.0 - Actualizaciones

- La app consulta al abrirse los releases de `NachoAcevedo/QueComemos-Releases` cuando el ajuste local Actualizaciones automáticas está activo.
- Si hay una versión nueva, permite instalarla o posponerla. Comprueba la firma del APK y, cuando GitHub lo ofrece, su SHA-256 antes de abrir el instalador de Android.
- Tras instalar y volver a abrir la app, muestra las notas de esa versión una sola vez. Android requiere confirmar la instalación.

### 0.40.1 - Importación de recetas

- Compartir recetas aprovecha el texto y, si hace falta, el audio accesible del video para proponer ingredientes e instrucciones.
- El borrador elimina cantidades y condimentos básicos, traduce el texto en inglés al español y avisa cuando una traducción falla.
- Los ingredientes se comparan en singular con la Alacena. Se reutiliza el nombre existente con sus tildes y solo se elige una variante cuando el catálogo o el stock la distinguen.
- Las portadas de Instagram con el botón de reproducción incrustado se reconstruyen con un fotograma cercano del video, cuando está disponible.

### 0.40.0 — Fotos de recetas

- Las recetas admiten una foto opcional. Se selecciona desde el editor y se guarda al confirmar el borrador.
- El importador propone la portada cuando una fuente compatible ofrece una imagen accesible. Se puede cambiar o quitar antes de guardar.
- Recetas y la comida de hoy muestran la foto como fondo. Las recetas sin foto conservan su emoji.
- Las fotos se guardan en Room y se sincronizan por el identificador estable de la receta, en documentos separados. Room incorpora la tabla de fotos al actualizar la aplicación.
- Compras deja Agregar producto en el botón superior. La navegación destaca el ícono y el texto del destino activo, y el menú separa la asignación y la eliminación.

### 0.39.1 — Edición y navegación

- Planificación destaca la comida de hoy y muestra el Paso a paso cuando la receta tiene instrucciones. El enlace queda como acción secundaria cuando ambos están disponibles.
- La barra inferior se desliza y se desvanece al desplazarse. El buscador acompaña el movimiento.
- Recetas, Guarniciones y Salsas comparten el menú de pulsación larga. Editar tiene prioridad, Seleccionar activa el modo de edición y Eliminar queda separado.
- Las recetas desactivadas se muestran en escala de grises. Los editores de guarniciones y salsas reúnen nombre e ingredientes en la misma pantalla.
- Los selectores de categorías y secciones incluyen el acceso a su gestión. Compras conserva Ver Alacena arriba y Agregar producto abajo.
- Ajustes agrupa sus opciones con íconos y divisores.

### 0.39.0 — Transcripción y sincronización

- Compartir un enlace de una receta permite analizar su descripción y, cuando hay audio accesible, transcribirlo localmente para proponer título, ingredientes e instrucciones.
- El borrador generado se abre en el editor de recetas y solo se conserva al pulsar Guardar.
- Los cambios remotos se concilian por entidad: una edición pendiente de un día no bloquea ni pisa los demás días del plan.
- Una conciliación única compara Firebase con Room para reparar dispositivos cuya línea base hubiera avanzado sin aplicar datos remotos.
- Los documentos aplazados no avanzan el cursor hasta quedar correctamente conciliados.

### 0.38.0 — Edición segura

- El editor de recetas conserva todos los cambios como borrador y los escribe juntos únicamente al pulsar Guardar.
- Cancelar una edición, creación o copia ya no deja modificaciones parciales ni genera entidades temporales sincronizables.
- Ingredientes, Acompañamientos y Salsas comienzan contraídos al editar y desplegados al crear o copiar.
- La interfaz estable deja de exponer instrucciones y renombra el enlace como `Link a la receta`.

### 0.37.2.2 — Sincronización de recetas

- Una baja remota antigua ya no puede eliminar una receta que forma parte de una edición de nombre más reciente.
- Al activar el buscador se oculta la navegación inferior y el campo ocupa su espacio sobre el teclado.

### 0.37.2.1 — Nombres en vivo

- Planificación usa el nombre actual de la receta como título canónico, incluso si una instalación anterior dejó desfasado el nombre interno de su variante.
- Al agregar o editar una comida, el plan y sus recordatorios guardan desde el inicio ese mismo nombre visible.

### 0.37.2 — Planificación en vivo

- El plan muestra en vivo los nombres actuales de recetas, variantes, guarniciones y salsas.
- Las comidas se incorporan al historial local recién cuando termina su día y dejan de formar parte del plan.
- Se corrigen registros históricos prematuros creados por versiones anteriores.
- Los controles inferiores respetan el área real de navegación del dispositivo, tanto con gestos como con botones.
- Las pestañas de Recetas usan el mismo fondo dinámico Material 3 que su pantalla.

### 0.36.0 — Importación inteligente

- Compartir un video, enlace o descripción inicia un análisis real mediante Firebase AI Logic y Gemini.
- Mientras se procesa el contenido se muestra una pantalla de carga; si falla, se informa el motivo y se permite reintentar.
- El borrador incluye nombre, ingredientes sin cantidades, instrucciones detalladas, categorías, Freezer y Preparación anticipada.
- Tras el análisis se abre el editor completo existente; nada se conserva si el usuario cancela el borrador.
- Guarniciones y salsas continúan siendo elecciones manuales.
- Los archivos de video compartidos se analizan con audio e imágenes hasta un máximo de 18 MB; los enlaces dependen de que su contenido sea públicamente accesible.
- Planificación agrega espacio inferior suficiente para que el séptimo día no quede detrás de la navegación.

### 0.35.3 — Controles refinados

- Los buscadores recuperan un fondo sólido adaptado al tema y mantienen una separación segura respecto de la navegación.
- Crear una receta nueva abre directamente su editor sin mostrar una acción de edición redundante.
- Alacena alinea su lápiz con el resto de las pantallas y presenta Secciones como una pestaña compacta sobre la lista.
- El buscador y la creación de ingredientes se ubican junto al borde inferior propio de Alacena, que no tiene navegación inferior.
- Agregar producto en Compras aparece desde abajo y comparte la posición de los controles flotantes de búsqueda.

### 0.35.2 — Ruleta restaurada

- La ruleta vuelve a utilizar dentro del popup su diseño, movimiento y animaciones históricas.
- Al abrirla comienza a girar automáticamente, sin exigir un paso adicional con el botón `GIRAR`.
- Se conservan la confirmación del resultado, guarniciones, salsas y la prioridad que evita repetir comidas consumidas durante los últimos siete días.
- Se corrigen la separación inferior de las listas, la posición de los buscadores y los controles de edición.
- La navegación inferior incorpora un degradado para separar el contenido sin formar un bloque opaco.
- Planificación muestra `¿Qué comemos?` junto al acceso a Ajustes y elimina el subtítulo redundante.

### 0.35.1 — Correcciones visuales

- La navegación inferior flota sobre el contenido sin reservar un bloque de fondo independiente.
- Los lápices de Recetas y Compras vuelven a la acción superior derecha, en la misma posición que Ajustes.
- Categorías desaparece suavemente al desplazar Recetas, queda recortada dentro de su área y ya no se superpone con las pestañas.
- La creación desde el buscador utiliza una separación breve tipo gota, sin sombras ni fundido del botón `+`.
- La animación de selección recupera la ruleta segmentada histórica con colores, iconos, centro y marcador.
- Material dinámico del sistema se aplica automáticamente cuando Android lo permite; se elimina el ajuste manual de apariencia.


### 0.35.0 — Navegación dinámica

- La píldora inferior queda libre del contenedor exterior, con espacios seguros equilibrados y colores dinámicos opcionales de Android 12 o superior.
- Las pantallas principales eliminan títulos redundantes; Recetas, Guarniciones y Salsas comparten el modo `Editar`/`Listo`.
- El buscador se transforma durante la edición y desprende el botón para crear el elemento correspondiente a la pestaña activa.
- Compras elimina la acción Compartir, lleva la edición al encabezado y muestra `+ Agregar producto` como control flotante.
- Alacena deja de repetir el acceso a la lista de compras.
- Agregar con la ruleta pasa a ser la acción principal, admite animación local activable, confirmación, cancelación y guarnición o salsa aleatoria.
- La ruleta evita repetir inmediatamente cuando hay alternativas y permite continuar si solo queda una receta válida.


### 0.34.0 — Planificación central

- Planificación pasa a ser el inicio y la navegación principal utiliza una píldora inferior con Recetas, Planificación y Compras.
- La ruleta deja de ser una pantalla independiente y se abre al agregar o cambiar una comida de un día concreto.
- Recetas, Acompañamientos y Salsas se unifican mediante pestañas; Alacena pasa a depender de Lista de compras.
- La planificación automática queda permanentemente activa y deja de sincronizarse como ajuste.
- Las recetas incorporan Video original, instrucciones ordenadas y lector horizontal Paso a paso, con migración compatible, JSON y Firebase.
- Android ofrece “Agregar receta” en Compartir y abre una pantalla de generación y revisión editable antes de guardar.


### 0.33.7 — Estados ordenados

- Ingredientes aparece antes de Preparación tanto en Plan semanal como en Hoy toca.
- La selección automática del próximo estado pendiente respeta el nuevo orden.
- Comenzar a cocinar puede marcarse manualmente aunque falten ingredientes; su estado y la lista visible quedan congelados con la situación de ese momento.
- El diálogo Actualizar Alacena incorpora desplazamiento vertical y un alto adaptable para listas extensas.

### 0.33.6 — Compras completadas

- Los productos comprados se marcan y tachan antes de desplazarse suavemente a una sección Completados al final de la lista.
- Los elementos completados permanecen visibles y pueden desmarcarse para revertir una selección accidental.
- El comportamiento incluye tanto ingredientes calculados como productos agregados manualmente.

### 0.33.5 — Comida cerrada

- Al marcar Comenzar a cocinar, el estado y la visualización de ingredientes de esa comida dejan de reaccionar a cambios posteriores de Alacena.
- Las comidas que ya comenzaron dejan de aportar ingredientes pendientes a la lista de compras.
- Los recordatorios de ingredientes también se cancelan al comenzar a cocinar.

### 0.33.4 — Horario exacto

- Los cambios de Alacena posteriores al horario de Ingredientes ya no generan una notificación atrasada.
- El estado de Ingredientes continúa recalculándose en vivo, pero el aviso solo puede ejecutarse en su horario programado.

### 0.33.3 — Aviso único

- El recordatorio de ingredientes pendientes se entrega una sola vez por comida y día.
- Las actualizaciones posteriores al horario ya no vuelven a programar continuamente el mismo aviso.

### 0.33.2 — Ayudas claras

- Las ayudas de Ajustes se muestran en ventanas independientes y ya no desplazan el contenido de la pantalla.
- Todos los textos de ayuda fueron revisados para describir cada función de manera clara, breve y profesional.

### 0.33.1 — Estados completos

- Actualizar el estado calculado Ingredientes conserva expresamente el estado independiente de la revisión final de Alacena.
- En edición, Freezer, Preparación, Comenzar a cocinar y Alacena continúan funcionando como toggles reversibles.

### 0.33.0 — Estados completos

- El plan semanal muestra siempre Ingredientes, Comenzar a cocinar y Alacena, además de Freezer o Preparación cuando correspondan.
- Ingredientes se recalcula desde la Alacena y permite actualizar existencias sin completar la revisión final del día.
- Comenzar a cocinar se guarda, se sincroniza y puede completarse automáticamente treinta minutos después del horario configurado solo si todos los pasos anteriores estaban resueltos.
- Nuevo recordatorio local de ingredientes pendientes, activo inicialmente a las 12:00, configurable y con cinco textos alternativos.
- Las acciones y avisos usan identificadores separados por comida y estado para impedir cruces entre notificaciones antiguas o simultáneas.
- La base de datos migra de forma compatible e incluye el nuevo estado en las copias JSON y la sincronización.

### 0.32.5 — Avisos nativos

- Eliminado el aviso personalizado con botón OK de Ajustes.
- Los mensajes de Ajustes ahora usan exclusivamente el Toast nativo de Android.
- El texto de versión vuelve a ser siempre el último elemento de la pantalla.

### 0.32.4 — Ajustes organizados

- Notificaciones reorganizadas en los bloques Comida y planificación y Estados de la comida.
- Nuevo horario local configurable para Comenzar a cocinar, inicialmente a las 20:30.
- Los horarios activos se muestran en la misma fila y abren el selector horario de Material 3.
- Las comidas con preparación anticipada reciben solo ese aviso; las demás usan Comenzar a cocinar.
- Planificación automática continúa siendo el único ajuste sincronizado con Firebase.

### 0.32.3 — Estados visibles

- Las tarjetas de Recetas muestran siempre los estados de Preparación y Freezer.
- Cada estado aparece a color cuando corresponde y atenuado cuando no está activo.
- El resumen de ingredientes no ocupa ese espacio en el listado.

### 0.32.2 — Vinculación explícita

- Introducir una clave muestra una confirmación separada antes de modificar cualquier dato.
- Confirmar elimina la base local sincronizable y el historial, importa Firebase como única fuente y después deja vinculado el dispositivo.
- Cancelar la advertencia conserva íntegramente la información local y no vincula el dispositivo.
- Las sincronizaciones normales posteriores siguen conservando el historial local.

### 0.32.1 — Sincronización segura

- La primera conexión con Firebase combina registros locales y remotos sin interpretar ausencias como eliminaciones.
- Una colección Firebase vacía o incompleta nunca puede reemplazar la base Room local.
- La escucha remota espera a que la migración del espacio haya terminado antes de aplicar datos.
- Las tarjetas de Recetas muestran indicadores a color de Preparación y Freezer en lugar del resumen de ingredientes.
- El detalle de cada receta continúa mostrando y editando sus ingredientes normalmente.

### 0.32.0 — Expressive Sync

- Actualización a Material 3 estable con un sistema visual Expressive común: mayor jerarquía tipográfica, superficies más amplias y formas redondeadas coherentes.
- El menú, las acciones de copia, edición y selección usan iconos Material reales en lugar de caracteres de texto.
- Botones principales, tarjetas, diálogos, campos y chips reciben sus formas desde el tema para mantener el mismo lenguaje en toda la aplicación.
- Firebase usa el esquema 3 con documentos independientes para recetas, ingredientes, categorías, adicionales, días planificados y el ajuste de planificación automática.
- Cada sincronización publica únicamente entidades creadas, modificadas o eliminadas; el historial y los horarios continúan siendo locales.
- Los espacios del formato anterior se convierten al nuevo esquema al conectarse desde esta versión.

### 0.31.2.23 — Edición ordenada

- Recetas, Alacena y Adicionales ajustan dinámicamente el inicio de sus listas cuando la cabecera de edición se expande, evitando que el primer elemento quede tapado.
- Las tres pantallas conservan el mismo flujo: acción principal y lápiz arriba, `Agregar` únicamente durante la edición y buscador independiente abajo.
- Las recetas de Acompañamientos y Salsas se abren en modo visualización.
- Agregar, renombrar, quitar ingredientes o cambiar su opcionalidad solo aparece después de tocar el lápiz del diálogo.

### 0.31.2.22 — Detalle alineado

- Los iconos de ayuda de Ajustes se desplazaron más arriba y hacia la derecha, independientes de la alineación vertical del título.
- `Hoy toca` recuperó el separador visual antes de las tareas de Freezer o Preparación.
- La tarea activa se ubica más abajo dentro del widget y se agregó aire entre el encabezado `Hoy toca` y el nombre de la comida.

### 0.31.2.21 — Resumen compacto

- En `Hoy toca`, el estado de ingredientes se representa con una alerta o tilde pequeña en la esquina superior derecha.
- La zona inferior muestra una sola tarea: primero Freezer y, una vez completada, Preparación cuando corresponda.
- Los indicadores de página del widget se acercaron al margen inferior para aprovechar mejor el espacio.
- En Ajustes, los iconos de ayuda son más pequeños y quedan alineados en la esquina superior derecha de cada tarjeta.

### 0.31.2.20 — Edición fluida

- Las cabeceras flotantes usan exactamente el mismo color de fondo que el encabezado de cada pantalla.
- Al habilitar la edición, la cabecera se extiende y `Agregar` se desliza hacia abajo como un único movimiento.
- Al finalizar la edición, el botón y la extensión se retraen juntos hacia arriba.
- La animación específica de edición se redujo a 280 ms para ofrecer una respuesta más directa.

### 0.31.2.19 — Plan visible

- Los siete días del Plan semanal permanecen siempre desplegados; se eliminó la flecha que ocultaba el contenido completo de cada fecha.
- Los ingredientes de `Hoy` permanecen siempre visibles y ya no muestran un control para colapsarlos.
- Los demás días conservan el desplegable específico de ingredientes para evitar que el plan resulte excesivamente largo.
- `Hoy` muestra las tareas de Freezer y Preparación cuando corresponden, con controles para marcarlas o desmarcarlas como realizadas.

### 0.31.2.18 — Comida destacada

- El icono de cada comida es más grande y queda centrado respecto del bloque completo de nombre y adicional.
- Cuando no hay acompañamiento ni salsa, el icono y el nombre quedan centrados verticalmente y no aparentan dejar una segunda línea vacía.
- El nombre de la comida gana prioridad visual y el acompañamiento o la salsa usan una tipografía menor.
- La misma composición se utiliza en las tarjetas del Plan semanal y en el resumen `Hoy toca` de la ruleta.

### 0.31.2.17 — Cabeceras claras

- Las cabeceras flotantes de Recetas, Alacena y Adicionales usan fondo blanco, independiente del color dinámico del tema.
- `Agregar` vuelve a formar parte de la cabecera y aparece debajo de la acción principal únicamente durante la edición.
- La acción principal queda grisada y deshabilitada mientras se edita.
- El buscador recupera su píldora independiente de ancho fijo y conserva la espera actual de 1,5 segundos.

### 0.31.2.16 — Menús visibles

- Las cabeceras flotantes de Recetas, Alacena y Adicionales tienen un fondo opaco con elevación para no mezclarse con los elementos de la lista.
- En Recetas, `Categorías de comida` usa el espacio disponible y ya no se superpone con el botón de edición.
- La cabecera reaparece inmediatamente al desplazar hacia arriba, sin fundido y con un deslizamiento vertical ligado a la dirección del scroll.
- El buscador inferior reaparece un segundo antes: espera 1,5 segundos después de detener el desplazamiento.

### 0.31.2.15 — Menús flotantes

- Recetas y Alacena adoptan la misma cabecera visual de Adicionales.
- La acción principal y el lápiz forman una capa flotante sobre las listas y no desplazan los elementos.
- La cabecera desaparece al scrollear hacia abajo y solo reaparece al desplazarse hacia arriba.
- El buscador y `Agregar` mantienen su barra inferior animada.

### 0.31.2.14 — Búsqueda flexible

- El buscador conserva su ancho y posición habitual en modo visualización.
- Al activar edición se contrae con animación y `Agregar` entra a su derecha con fade y desplazamiento horizontal.
- Al salir de edición el buscador recupera suavemente su ancho original.
- `Compartir lista de compras` y `Categorías de comida` permanecen visibles dentro de sus listas durante la edición.

### 0.31.2.13 — Controles suaves

- El buscador y la píldora flotante `Agregar` se ocultan al desplazar las listas.
- Después de detener el scroll esperan 2,5 segundos antes de reaparecer.
- Las animaciones de entrada y salida se extendieron aproximadamente un segundo.
- Al activar edición sin estar desplazando la lista, `Agregar` continúa apareciendo inmediatamente.

### 0.31.2.12 — Categorías al inicio

- En Recetas, `Categorías de comida` es ahora el primer elemento desplazable de la lista y ocupa todo el ancho.
- El lápiz permanece fijo arriba y `Agregar` continúa como píldora flotante durante la edición.

### 0.31.2.11 — Lista al inicio

- En Alacena, `Compartir lista de compras` ocupa todo el ancho y es el primer elemento desplazable de la lista.
- Para volver a compartir después de recorrer la Alacena es necesario regresar al inicio.
- El lápiz permanece fijo arriba y `Agregar` continúa como píldora flotante durante la edición.

### 0.31.2.10 — Agregar flotante

- La acción `Agregar` de Recetas, Alacena y Adicionales ahora es una píldora flotante superpuesta a la lista.
- La píldora no forma parte de la cabecera ni desplaza el lápiz o la acción principal.
- Los elementos se desplazan por detrás del control y la lista reserva espacio inicial para no tapar el primer elemento.
- Se conserva la animación al entrar y salir del modo edición.

### 0.31.2.9 — Edición limpia

- En el Plan semanal el tacho sobre la tarjeta fue reemplazado por un lápiz.
- El editor permite cambiar la receta y su adicional conservando el día planificado.
- `Eliminar` aparece dentro del editor, abajo a la izquierda, como acción de texto sin fondo.
- La eliminación utiliza el diálogo de confirmación estándar.
- Al modificar una comida se recalculan la Alacena y sus recordatorios sin agregar una entrada duplicada al historial.

### 0.31.2.8 — Acciones claras

- Se restauró el widget `Hoy toca` en el carrusel de la ruleta; solo se eliminó la antigua pestaña interna del Plan semanal.
- Todos los días del plan muestran inicialmente la comida cargada.
- Los ingredientes de `Hoy` aparecen desplegados inicialmente y los de los demás días permanecen contraídos.

### 0.31.2.7 — Acciones claras

- Las cabeceras de Recetas, Adicionales y Alacena comparten la misma distribución.
- La acción principal queda en la primera fila, alineada a la izquierda, y el lápiz permanece a la derecha.
- `Agregar` aparece debajo durante la edición como una píldora independiente, sin desplazar el lápiz.

### 0.31.2.6 — Acciones claras

- Las acciones de Recetas, Adicionales y Alacena usan la misma animación de aparición y desaparición que el buscador.
- `Agregar` aparece únicamente en modo edición en las tres pantallas.
- `Compartir lista de compras` y `Categorías de comida` aparecen únicamente en modo visualización.
- El selector Acompañamientos/Salsas permanece siempre visible.

### 0.31.2.5 — Plan directo

- Se retiró la pestaña independiente `Hoy`; la ruleta conserva únicamente el widget del plan semanal.
- El plan muestra `Hoy` en lugar del nombre y número del día actual.
- El día actual aparece desplegado inicialmente y los demás días contraídos.
- Las comidas del plan muestran su icono.
- `Eliminar`, `Agregar comida` y `Actualizar Alacena` aparecen únicamente dentro del modo de edición.

### 0.31.2.4 — Texto claro

- Al guardar nombres se aplica formato de título en español.
- Conectores como `de`, `del`, `con`, `y`, `a`, `al`, `en`, `para` y artículos permanecen en minúscula, salvo al comenzar el nombre.

### 0.31.2.3 — Texto claro

- Los campos para nombres activan mayúscula al comenzar cada palabra desde el teclado.
- Se aplica a recetas, categorías, ingredientes, acompañamientos y salsas; los códigos de sincronización no se modifican.

### 0.31.2.2 — Editor estable

- La sincronización automática espera cinco minutos sin cambios; cada guardado reinicia la espera.
- Subir cambios propios ya no reconstruye la base local ni cierra el editor abierto.
- `Agregar` abre directamente el editor completo de la nueva receta, igual que una copia.
- Cancelar la creación elimina el borrador; guardar conserva la receta.
- `Sincronizar ahora` continúa enviando lo pendiente y descargando los datos remotos inmediatamente.

### 0.31.2.1 — Avisos locales

- Firebase comparte si una comida requiere Freezer o Preparación y el estado completado, pero no comparte horarios, activación ni registro de entrega.
- Los horarios se leen siempre desde los Ajustes locales de cada dispositivo.
- Se corrige la alarma local que quedaba asociada a un ID anterior cuando la sincronización reconstruía el plan al abrir la app.
- Completar Freezer cancela solamente su alarma y conserva intacto el futuro aviso de Preparación, y viceversa.

### 0.31.2 — Hoy claro

- El resumen `Hoy toca` mantiene su tamaño y reorganiza comida, adicional, disponibilidad y preparativos en niveles compactos.
- Se elimina el tilde lateral grande para recuperar espacio para nombres de hasta dos renglones.
- La disponibilidad se expresa como `Ingredientes listos` o `Faltan ingredientes`.
- Freezer pendiente aparece como un botón que puede completarse directamente desde el resumen.
- Al completar Freezer, el mismo lugar muestra `Preparación pendiente` cuando la receta también la requiere.

### 0.31.1 — Aviso freezer

- Los planes recibidos o actualizados mediante Firebase vuelven a programar sus avisos de Freezer, Preparación y revisión de Alacena en el dispositivo receptor.
- Si una tarea de Freezer para hoy llega después de su horario, se avisa una vez al detectarla en lugar de descartarla.
- Los avisos entregados quedan registrados para evitar duplicados al reabrir la app o reiniciar el teléfono.
- Una tarea de Freezer ya completada no genera una notificación vacía.

### 0.31 — Sync automático

- Los dispositivos vinculados reciben cambios de Firebase automáticamente mientras la app está visible.
- Las ediciones normales se agrupan durante 2,5 segundos para evitar una escritura por cada toque.
- Plan, Alacena y preparativos solicitan sincronización inmediata.
- Si existe un cambio local pendiente cuando llega uno remoto, ambos se combinan usando las secciones modificadas.
- Al salir de la app se intenta enviar lo pendiente y se desconecta el listener para ahorrar datos y batería.
- Al volver se comprueban novedades inmediatamente; la sincronización diaria y el botón manual permanecen como respaldo.
- Se publica el APK firmado `QueComemos-v0.31-Sync-automatico.apk`.

### 0.30.2 — Preparativos claros

- El resumen `Hoy toca` aprovecha mejor el mismo espacio para evitar que la comida y los preparativos queden cortados.
- Freezer y Preparación conservan estados independientes.
- Cuando una receta requiere ambos pasos, primero aparece `Sacar del freezer` y, al completarlo, aparece `Comenzar preparación`.
- Las acciones de las notificaciones marcan como completado solamente el preparativo correspondiente.
- Se publica el APK firmado `QueComemos-v0.30.2-Preparativos-claros.apk`.

### 0.30.1 — Alacena directa

- La notificación de revisión ahora invita a marcar los ingredientes agotados con un texto más claro.
- Al tocarla abre el Plan semanal y despliega directamente el cuadro funcional para actualizar la Alacena de esa comida.

### 0.30 — Asignación masiva

- Al mantener apretado un acompañamiento o una salsa aparece un menú con `Copiar` y `Asignar`.
- `Asignar` permite agregar el elemento a varias recetas en una sola operación y muestra marcadas las asignaciones existentes.
- Al asignar un acompañamiento se quitan las salsas de las recetas seleccionadas, y viceversa, conservando la exclusión entre ambos tipos.
- `Copiar` replica el elemento con sus ingredientes y opcionales, usa el sufijo `(2)` o el siguiente disponible y abre la copia directamente para editarla.

### 0.29.9 — Teclado adaptable

- La actividad usa `adjustResize` para reducir el espacio visible cuando aparece el teclado.
- La estructura principal respeta el área ocupada por el teclado mediante insets de Compose.
- Los buscadores inferiores y las listas permanecen visibles y desplazables sin quedar recortados.
- Se publica el APK firmado `QueComemos-v0.29.9-Teclado-adaptable.apk`.

### 0.29.8 — Estado visible

- El indicador de estado de la hoja Hoy aumenta de tamaño y queda centrado en su espacio lateral.
- La alerta roja depende exclusivamente de ingredientes obligatorios faltantes; si no falta ninguno se muestra la tilde verde.
- El texto de Freezer o Preparación vuelve a aparecer debajo de la comida sin modificar el indicador de ingredientes.
- Se publica el APK firmado `QueComemos-v0.29.8-Estado-visible.apk`.

### 0.29.7 — Compras en Alacena

- `Compartir lista de compras` se retira del Plan semanal y pasa a la pantalla Alacena.
- La lista conserva los ingredientes obligatorios faltantes de las comidas, acompañamientos y salsas planificados.
- Se publica el APK firmado `QueComemos-v0.29.7-Compras-en-Alacena.apk`.

### 0.29.6 — Estado compacto

- La hoja Hoy del widget elimina los textos de ingredientes y preparativos para evitar cortes.
- A la derecha de la comida aparece un indicador grande: alerta roja si falta un ingrediente obligatorio o existe un preparativo pendiente.
- Cuando no hay ninguna acción pendiente se muestra una tilde verde.

### 0.29.5 — Color uniforme

- Recetas y Alacena dejan de imponer un fondo de tarjeta diferente al resto de las pestañas.
- Todas las tarjetas comunes vuelven a tomar sus colores directamente del mismo tema Material.
- Se conservan los colores semánticos de alertas, tareas completas y el diseño propio de la ruleta.
- Se publica el APK firmado `QueComemos-v0.29.5-Color-uniforme.apk`.

### 0.29.4 — Copia completa

- Duplicar una receta espera a que la copia y todas sus relaciones estén cargadas antes de abrir el editor.
- La copia se identifica por su ID interno, evitando confundirla con un diálogo de nombre o con otra receta.
- Se abre directamente el editor completo con Ingredientes, Acompañamientos y Salsas desplegados.

### 0.29.3 — Widget limpio

- La hoja Hoy del widget deja de enumerar todos los ingredientes.
- Solo se muestran los ingredientes obligatorios que falten en la Alacena.
- Los indicadores de página pasan al interior de cada tarjeta, centrados en el borde inferior.

### 0.29.2 — Copia contextual

- Mantener apretada una Receta o un ingrediente abre un menú contextual con `Copiar` y, debajo, `Eliminar`.
- Copiar crea una copia con sufijo `(2)` —o el siguiente número libre— y abre inmediatamente su editor.
- El modo Editar de las listas queda reservado para la eliminación individual.
- Se descartan la selección múltiple y la eliminación masiva.

### 0.29.1 — Búsqueda ampliada

- El buscador de Recetas encuentra coincidencias por nombre de receta, ingredientes y categoría de comida.
- Buscar una categoría como Carne, Pollo o Pasta muestra todas sus recetas asociadas.

### 0.29 — Widget del plan

- El resumen superior de la Ruleta se convierte en un widget horizontal deslizable.
- La hoja izquierda resume la comida de Hoy, ingredientes y preparativos; al tocarla abre directamente la página Hoy.
- La hoja derecha conserva el resumen de los próximos siete días; al tocarla abre directamente Plan semanal.
- Las dos páginas completas de Plan permanecen disponibles y conservan su navegación interna.

### 0.28.5 — Copia individual

- Mantener apretada una Receta o un ingrediente de Alacena selecciona únicamente ese elemento y habilita Duplicar.
- La copia abre un diálogo con el nombre original terminado en `(2)` y no se crea hasta tocar Guardar.
- Las recetas conservan categoría, icono, ingredientes, prioridad, Freezer, Preparación y asignaciones de Acompañamientos o Salsas.
- Los ingredientes conservan disponibilidad y bloqueo.
- No se incorpora selección múltiple ni eliminación masiva; eliminar continúa siendo una operación individual.

### 0.28.4 — Versión simple

- La información al final de Ajustes queda en una única línea: nombre de la app, número de versión y nombre de versión.
- Se elimina el bloque visible `Últimos cambios`.

### 0.28.3 — Ayuda compacta

- Las tarjetas de Ajustes muestran normalmente solo el título y sus controles.
- Al tocar `?`, el subtítulo y la explicación aparecen dentro de la misma tarjeta con animación.
- Al tocar nuevamente la ayuda, el texto se contrae.
- Se eliminan los popups explicativos de Ajustes.

### 0.28.2 — Preparación 20

- El horario predeterminado del recordatorio de Preparación cambia a las 20:00.
- Las instalaciones existentes conservan cualquier horario que el usuario ya haya configurado.

### 0.28.1 — Filtro manual

- El selector Categoría de la carga manual muestra categorías reales como Carne, Pollo o Pasta, en lugar de repetir las recetas.
- Elegir una categoría filtra el selector Comida a sus recetas asociadas.
- La opción `Todas` permite dejar la categoría sin filtro y ver todas las recetas disponibles.

### 0.28 — Plan deslizable

- Plan se convierte en una vista horizontal de dos páginas dentro del mismo espacio.
- La página izquierda muestra `Hoy toca`, el icono, la receta, sus ingredientes y las alertas correspondientes.
- Freezer y Preparación se agrupan como una sección propia debajo de la información de la comida.
- La página derecha conserva la planificación completa, su edición, los ingredientes y la lista de compras.
- Los preparativos se retiran de las tarjetas semanales para evitar información duplicada.

### 0.27.4 — Orden estable

- Al ingresar a Recetas, la lista se ordena alfabéticamente.
- Editar una receta o cualquier dato relacionado no altera su posición durante esa visita.
- Una receta nueva aparece primera y la pantalla se desplaza automáticamente hasta ella.
- Una receta duplicada queda debajo de la original hasta salir y volver a ingresar.
- Al reingresar, todas las recetas vuelven a ordenarse alfabéticamente.

### 0.27.3 — Alerta limpia

- Se elimina del Plan semanal el texto redundante `Falta en la alacena`.
- La alerta del desplegable Ingredientes y la identificación individual de cada faltante permanecen sin cambios.

### 0.27.2 — Menú adicional

- La hamburguesa vuelve a mostrar una única opción `Adicionales`.
- Dentro de esa pantalla, un selector permite administrar Acompañamientos o Salsas.
- En cada receta, Acompañamientos y Salsas continúan como secciones independientes y se ocultan por separado cuando están vacías.

### 0.27.1 — Avisos separados

- Preparación y Freezer pasan a ser ajustes independientes, cada uno con activación y horario propios.
- Las alarmas se programan y cancelan por separado para evitar que un horario sustituya al otro.
- El horario existente se conserva como horario de Preparación y el nuevo aviso de Freezer comienza a las 09:00.
- Se elimina de Ajustes la acción `Restaurar ejemplos`.

### 0.27 — Secciones separadas

- Se elimina la categoría genérica `Adicionales` del menú y del detalle de Receta.
- Acompañamientos y Salsas tienen pantallas independientes en el menú hamburguesa.
- Dentro de cada receta aparecen como desplegables separados.
- En modo visualización, Acompañamientos o Salsas se ocultan individualmente cuando la receta no tiene elementos asignados.
- En modo edición se mantienen disponibles ambas secciones para realizar asignaciones.

### 0.26.1 — Prioridad individual

- La prioridad vuelve a cada receta para permitir que algunas opciones, como Delivery/Takeaway, tengan menor probabilidad dentro de una misma categoría.
- El bloqueo continúa compartido por categoría de comida y no se mezcla con la prioridad.
- El editor de Receta incorpora nuevamente el desplegable Baja, Normal o Alta.
- La ruleta usa el peso individual de la receta seleccionable.

### 0.26 — Preparación previa

- Cada receta incorpora el indicador `Preparación` debajo de Freezer para señalar que necesita trabajo anticipado.
- El recordatorio configurable de Ajustes pasa a llamarse `Preparación y freezer` y conserva activación y selector de horario.
- La notificación distingue sacar del freezer, comenzar la preparación y faltantes de Alacena.
- El plan y la pantalla de la ruleta muestran la tarea pendiente y permiten marcarla como realizada.
- El indicador se guarda en la base local, el plan, las copias completas y la sincronización de recetas.

### 0.25.9 — Ingrediente directo

- `Agregar manualmente` aparece debajo del buscador y centrado únicamente cuando no existen coincidencias seleccionables.
- El botón usa directamente el texto buscado para crear y asignar el ingrediente, sin abrir un segundo popup.
- Se evita ofrecer la creación manual cuando ya existe un ingrediente con exactamente el mismo nombre.

### 0.25.8 — Botones corregidos

- Se corrige la acción del botón `Guardar` del popup de Receta: ahora ejecuta la actualización, refleja el nuevo nombre y cierra el popup cuando finaliza.
- El botón `Listo` vuelve a cerrar correctamente el detalle de la receta.
- Se revisaron los demás botones condicionales para descartar el mismo error.

### 0.25.7 — Ajustes locales

- Firebase deja de publicar y descargar la configuración personal del usuario.
- Los horarios, recordatorios y preferencias permanecen independientes en cada dispositivo vinculado.
- Recetas, categorías, plan, historial, Alacena, ingredientes, Acompañamientos y Salsas continúan sincronizándose.
- Se eliminan también los ajustes que pudieran permanecer en espacios Firebase creados por versiones anteriores.
- La exportación e importación manual de una copia completa continúa incluyendo la configuración.

### 0.25.6 — Guardado confiable

- Guardar espera la confirmación de la base de datos antes de cerrar el popup.
- Los nombres visibles de Recetas se actualizan conjuntamente en la receta y en su elemento interno.
- Si el nombre está vacío, duplicado o no puede guardarse, el editor permanece abierto y muestra el error.
- El mismo flujo se aplica a ingredientes, Alacena, categorías de comida, Acompañamientos y Salsas.

### 0.25.5 — Nombres editables

- Los ingredientes de una receta incorporan lápiz para renombrarlos durante la edición, además de eliminar y marcar como opcional.
- Alacena muestra explícitamente el lápiz para indicar que el nombre se puede editar tocando la tarjeta.
- Las categorías de comida permiten modificar posteriormente su nombre e ícono.
- Acompañamientos, Salsas y sus ingredientes conservan sus editores de nombre existentes.

### 0.25.4 — Acciones externas

- Los tachos de Acompañamientos y Salsas se muestran fuera de la tarjeta, alineados a su izquierda durante la edición.
- El lápiz permanece dentro de la tarjeta junto al contenido que modifica.

### 0.25.3 — Búsqueda dinámica

- Recetas, Adicionales y Alacena incorporan el mismo buscador inferior opaco y de ancho limitado.
- El buscador se oculta mientras la lista se desplaza y reaparece automáticamente cuando se detiene.
- Acompañamientos y Salsas filtran independientemente la lista seleccionada dentro de Adicionales.

### 0.25.2 — Detalle limpio

- El detalle normal de una receta deja de mostrar switches deshabilitados; conserva únicamente sus textos informativos.
- El lápiz del detalle de Receta recupera el fondo circular de edición.
- Ingredientes, Adicionales y los demás desplegables comienzan cerrados por defecto.

### 0.25.1 — Prioridad agrupada

- Prioridad se mueve desde cada receta hacia su categoría de comida, junto al bloqueo.
- El popup de categorías permite configurar `No repetir` y prioridad Baja, Normal o Alta en un mismo lugar.
- La migración conserva la prioridad previa tomando el valor más alto de las recetas de cada categoría.
- La prioridad de categorías se incluye en copias de seguridad y sincronización.

### 0.25 — Categorías comida

- El bloqueo deja de depender de ingredientes y pasa a una categoría asignable por receta.
- Se incorporan Carne, Carne picada, Pollo, Milanesa y Pasta con tres días de bloqueo inicial.
- Recetas agrega el popup `Categorías de comida` para crear, eliminar y configurar los días de cada categoría.
- Al asignar una categoría se propone su ícono, manteniendo disponible la selección manual de otro.
- Las categorías y sus asignaciones forman parte de la copia completa y de la sincronización.

### 0.24.14 — Edición estándar

- Recetas elimina la pulsación prolongada y la selección múltiple; usa un modo global `Editar/Listo`.
- Recetas, Alacena, Acompañamientos y Salsas comparten el mismo patrón: `Agregar` a la izquierda y `Editar` a la derecha.
- En Recetas, tocar una tarjeta abre su detalle en modo normal o su editor cuando la edición global está activa; el tacho aparece directamente a la izquierda.
- Se retiraron los subtítulos descriptivos de los encabezados; el selector del tipo de Adicional se conserva en una fila independiente.

### 0.24.13 — Editor ordenado

- La selección de ícono recupera la grilla visual anterior, ahora contenida dentro de una sección `Ícono` desplegable como Ingredientes y Adicionales.
- El encabezado muestra el ícono actual sin ocupar permanentemente el espacio de toda la colección.
- Prioridad reemplaza el selector segmentado ancho por un desplegable compacto con Baja, Normal y Alta.

### 0.24.12.1 — Bloqueo centralizado

- Los controles `No repetir` y los días de bloqueo fueron retirados del detalle de Receta.
- El bloqueo de cada ingrediente se consulta y modifica únicamente desde Alacena; la ruleta sigue aplicando esos valores internamente.

### 0.24.12 — Alacena separada

- Alacena muestra secciones independientes `Con bloqueo` y `Sin bloqueo` tanto en modo normal como durante la edición.
- Al activar o desactivar el bloqueo de un ingrediente, éste se mueve automáticamente a la sección correspondiente.
- La disponibilidad, la edición y los tachos externos mantienen su comportamiento anterior dentro de ambas secciones.

### 0.24.11.1 — Tachos externos

- En el editor de recetas, el tacho de cada ingrediente aparece por fuera de su tarjeta gris y alineado a la izquierda, igual que en Alacena.
- El tacho sólo se muestra durante la edición; fuera de ese modo la tarjeta recupera todo el ancho disponible.

### 0.24.11 — Vista limpia

- Fuera del modo edición, el detalle de receta oculta cualquier sección u opción sin un valor activo.
- Freezer sólo aparece cuando está activado; Ingredientes y Adicionales sólo aparecen cuando contienen elementos.
- En Acompañamientos y Salsas sólo se muestran los elementos asignados, y el control `Opcional` sólo aparece cuando está activo.
- Al entrar en edición vuelven a mostrarse todas las opciones y selectores necesarios para configurar la receta.

### 0.24.10.1 — Ícono coincidente

- La receta se sigue eligiendo entre el catálogo completo antes de iniciar la animación.
- Su ícono se incorpora a la muestra visual de hasta diez segmentos cuando todavía no estaba presente.
- La rotación termina exactamente sobre el ícono correspondiente a la receta seleccionada.

### 0.24.10 — Ruleta legible

- La representación visual de la ruleta muestra una muestra aleatoria de hasta diez íconos de recetas para conservar segmentos grandes y legibles.
- El límite es únicamente visual: la selección real continúa considerando todas las recetas activas, sus prioridades, los bloqueos y la Alacena.
- La muestra visual se mantiene independiente del tamaño total del catálogo.

### 0.24.9 — Bloqueo selectivo

- Los ingredientes nuevos ya no reciben bloqueo automáticamente; comienzan en `Sin bloqueo` y puede activarse desde la edición de Alacena.
- Al actualizar, Carne, Pollo, Carne picada y Asado conservan un bloqueo inicial de tres días; ingredientes generales como Aceite quedan sin bloqueo.
- Los ingredientes con bloqueo aparecen primero en Alacena y se reubican automáticamente cuando se activa o desactiva esa opción.
- Se agregó la migración de base 19 → 20 para aplicar la nueva regla sin borrar recetas, disponibilidad ni planificación.

### 0.24.8 — Editor compacto

- El ícono de cada receta se elige desde un desplegable en lugar de mostrar toda la colección permanentemente.
- Se retiró del diálogo la tarjeta redundante `Incluir en la ruleta`; el interruptor rápido de la lista sigue administrando ese estado.
- El selector de prioridad Baja, Normal o Alta ocupa menos espacio vertical.
- Los estados visuales de Ingredientes y Adicionales desplegados o contraídos son locales de la pantalla y no se guardan ni sincronizan.

### 0.24.7 — Selectores uniformes

- Ingredientes y Adicionales utilizan interruptores deslizables consistentes dentro del detalle de una receta.
- Las casillas cuadradas de acompañamientos y salsas fueron reemplazadas sin modificar la lógica de asignación ni la exclusión entre ambos tipos.

### 0.24.6 — Permiso contextual

- La opción para permitir alarmas puntuales sólo aparece en Notificaciones cuando Android todavía no concedió el permiso correspondiente.
- Al habilitar el permiso y regresar a la app, la opción desaparece automáticamente; los ajustes habituales de recordatorios permanecen visibles.

### 0.24.5 — Buscador flotante

- El buscador inferior de Recetas usa un fondo opaco con elevación para que el contenido no se transparente.
- Permanece visible al entrar, se oculta en la parte intermedia del desplazamiento y reaparece al llegar al principio o al final de la lista.
- La aparición y desaparición utilizan una transición breve de deslizamiento y fundido.

### 0.24.4 — Selectores receta

- El detalle de cada receta organiza `Ingredientes` y `Adicionales` como secciones desplegables independientes.
- Los ingredientes muestran controles de opcionalidad y bloqueo dentro de su sección, disponibles al editar.
- Los acompañamientos y las salsas vuelven a asignarse mediante selectores visibles, en lugar de resumirse como una línea de texto.
- En modo lectura se muestra el estado de los selectores sin permitir cambios; la regla que impide combinar acompañamientos y salsas se conserva.

### 0.24.3 — Alacena editable

- En el modo edición de Alacena, tocar un ingrediente permite modificar su nombre y su bloqueo compartido.
- Cada ingrediente muestra sus días de bloqueo o `Sin bloqueo` mientras se edita.
- El bloqueo puede desactivarse individualmente; al volver a activarlo propone el valor inicial de tres días.
- Fuera del modo edición se conserva el interruptor habitual para marcar el ingrediente como disponible o agotado.

### 0.24.2 — Ajustes simples

- Se retiró el bloqueo global residual: cada ingrediente nuevo comienza con tres días y puede ajustarse desde su receta.
- Historial dejó de mostrarse en Ajustes; sus registros internos se conservan para la planificación, las copias y la sincronización.
- La copia de seguridad ofrece una única acción `Guardar copia`, además de `Importar`; se eliminó la acción redundante `Compartir`.
- La versión y sus últimos cambios aparecen como texto simple al final de Ajustes, sin sección, tarjeta ni ayuda.

### 0.24.1 — Migración segura

- Se corrigió el cierre al iniciar que podía ocurrir al actualizar desde una versión anterior con recetas de igual nombre en categorías diferentes.
- La conversión crea una receta independiente por cada variante, conserva sus vínculos y evita fusionar registros sólo por compartir el nombre.
- La migración fallida anterior se revierte automáticamente, por lo que esta corrección vuelve a ejecutarla sin borrar los datos locales.

### 0.24 — Recetas directas

- “Comidas” pasa a llamarse “Recetas” y desaparece de la interfaz la estructura categoría → variante: cada variante existente migra automáticamente a una receta independiente.
- Cada receta conserva su icono, ingredientes, freezer, acompañamientos, salsas, historial y referencias del plan semanal.
- El bloqueo deja de pertenecer a la categoría y se configura en cada ingrediente obligatorio; si una receta comparte un ingrediente todavía bloqueado, queda fuera de la ruleta.
- Los ingredientes opcionales no generan bloqueos.
- Cada receta admite frecuencia Baja, Normal o Alta para modificar su probabilidad sin dejar de ser aleatoria. Esto permite cargar “Pedir comida” con frecuencia Baja sin crear un tipo especial.
- La pantalla Recetas incorpora búsqueda fija inferior por nombre o ingrediente, con una píldora centrada de ancho limitado.
- Una pulsación prolongada activa la selección y habilita Duplicar, Editar y Eliminar; el toque normal abre el detalle.
- El subtítulo “Administrá categorías y variantes” fue eliminado.
- Las copias completas y la sincronización incluyen frecuencia y días de bloqueo de ingredientes, manteniendo compatibilidad con archivos anteriores.

### 0.23.6 — Destinos directos

- El aviso para volver a girar abre directamente la Ruleta.
- El recordatorio diario abre el Plan semanal correspondiente.
- El aviso “Actualizar Alacena” abre la pantalla Alacena y despliega inmediatamente el control de ingredientes de la comida, sin pasar por el planificador.

### 0.23.5 — Entrega confiable

- Al concederse el permiso especial “Alarmas y recordatorios”, la app recibe el evento del sistema y vuelve a registrar inmediatamente todos los avisos como alarmas exactas.
- Los recordatorios usan receptores del sistema y abren la app al tocarlos, aunque la aplicación se haya retirado de Recientes.
- Se mantiene el aviso único por tipo para evitar acumulaciones sin descartar una entrega atrasada válida.

### 0.23.4 — Avisos retenidos

- Los recordatorios válidos ya no se descartan por llegar con atraso: se muestran cuando Android finalmente entrega la alarma.
- Se conserva un único aviso visible por tipo para evitar una pila de notificaciones cuando Samsung libera varias alarmas juntas.
- Retirar la app de Recientes no se trata como una detención forzada y las alarmas continúan registradas en el sistema.

### 0.23.3 — Avisos únicos

- Los receptores descartan alarmas que Android entrega con más de tres horas de atraso.
- El recordatorio de comida y la revisión de Alacena usan un identificador estable por tipo, evitando que se acumulen múltiples avisos.
- El recordatorio de comida valida además que la comida siga perteneciendo al día actual.
- Las alarmas futuras continúan funcionando con la app cerrada; una detención forzada del sistema sigue impidiendo avisos hasta volver a abrirla.

### 0.23.2 — Versiones nombradas

- “Versión instalada” muestra siempre el número y el nombre corto de la versión.
- La ayuda de versión usa el mismo nombre unificado y enumera los cambios de la versión instalada.
- El número y el nombre visible quedan centralizados en la configuración de compilación para mantenerlos consistentes.

### 0.23.1 — Avisos puntuales

- Los recordatorios usan alarmas exactas cuando Android concede el permiso especial “Alarmas y recordatorios”.
- Ajustes muestra si el permiso está activo y permite abrir directamente la pantalla del sistema para concederlo.
- Si el permiso no está disponible, la app conserva las alarmas inexactas como respaldo.
- Quitar la app de Recientes no debería impedir los avisos; la detención forzada de Android sí los bloquea hasta abrir nuevamente la app.

### 0.23 — Control consumo

- Planificar una comida ya no descuenta automáticamente ingredientes de la Alacena.
- Nuevo recordatorio obligatorio posterior a la comida, programado a las 21:00 por defecto; en Ajustes se puede cambiar la hora pero no desactivarlo.
- Al tocar el aviso se abre el Plan semanal y un popup con todos los ingredientes de la comida, acompañamiento o salsa.
- Cada ingrediente puede registrarse como Disponible o Agotado; al guardar se actualiza la Alacena y se sincroniza inmediatamente entre dispositivos.
- El mismo popup puede abrirse manualmente desde cada comida del Plan semanal.

### 0.22.7 — Detalle diario

- Al tocar el icono de un día ocupado en el resultado de la ruleta se muestra brevemente el día y la comida planificada.
- Los días libres continúan seleccionándose normalmente para agregar la nueva comida.

### 0.22.6 — Días uniformes

- Los días ya ocupados muestran el icono de la categoría planificada en lugar de una tilde.
- Los siete selectores conservan una sola fila y ahora reparten el ancho disponible en partes idénticas.
- Se recuperó espacio horizontal dentro del resultado de la ruleta para mantener un tamaño cómodo sin enviar días a una segunda fila.

### 0.22.5 — Prioridad Alacena

- Se elimina el recordatorio recurrente y toda su reprogramación automática.
- Nuevo control “Priorizar Alacena” en Ajustes, activado por defecto.
- Activado, la ruleta intenta elegir primero comidas que se puedan preparar con lo disponible; si ninguna cumple, vuelve a usar todas las categorías permitidas.
- Desactivado, la Alacena no influye en el sorteo.
- El bloqueo por fecha sigue siendo obligatorio en ambos modos.

### 0.21 — Preparativos compartidos

- Notificaciones diarias reorganizadas con la comida como título y cada aviso en una línea independiente.
- Acción rápida para marcar como realizado el preparativo de sacar una comida del freezer.
- Estado del preparativo visible y editable en el plan semanal.
- Sincronización inmediata del estado para que todos los dispositivos vinculados sepan que la tarea ya fue realizada.

### 0.21.2 — Sincronización manual forzada

- “Sincronizar ahora” ignora la frecuencia de la sincronización automática.
- Toda modificación local pendiente se publica aunque otro dispositivo tenga una marca horaria más adelantada.
- Después de subir los cambios, la app vuelve a descargar el documento confirmado por Firebase y actualiza la pantalla con ese resultado.

### 0.21.4 — Acceso desde notificaciones

- Al tocar un recordatorio se abre la aplicación.
- Cuando vuelve a habilitarse un día, el aviso dice “¡Ya podés girar la ruleta de nuevo!”.
- Los recordatorios se restauran después de reiniciar el teléfono o actualizar la aplicación.
- Quitar la app de recientes no cancela los avisos; la detención forzada de Android sí los bloquea hasta abrirla nuevamente.

### 0.22 — Recordatorio recurrente local

- Se descartó el envío push de tareas completadas entre dispositivos y se retiraron Cloud Messaging y Cloud Functions de la aplicación.
- Nueva opción “Recordatorio recurrente” dentro de Recordatorio diario.
- Si la comida requiere una acción de freezer, el aviso vuelve a aparecer cada 30 minutos hasta marcarla como completa.
- Desactivar el recordatorio diario o la recurrencia cancela cualquier repetición pendiente.
- Se conserva internamente el estado de la tarea y Kotlin continúa en 2.0.21.

### 0.22.1 — Estado del preparativo en el resumen

- El resumen de los próximos siete días muestra la tarea de preparación correspondiente a hoy.
- Para comidas provenientes del freezer indica “Recordatorio: sacar del freezer”.
- Al completar la tarea aparece una tilde verde y el estado queda visible junto a “Semana completa”.
- Completar o reabrir una tarea sincroniza inmediatamente tanto el plan como el estado actual de la Alacena entre los dispositivos vinculados.

### 0.22.2 — Resumen orientado a tareas

- Se elimina el texto “Semana completa” del resumen de la ruleta.
- En su lugar siempre se muestra el estado operativo de hoy.
- Si hay un preparativo pendiente se muestra su recordatorio; al completarlo, la tilde y el texto completo aparecen en verde.
- Cuando la comida de hoy no necesita ninguna acción no se muestra ninguna línea adicional.

### 0.22.3 — Plan semanal más limpio

- Se elimina por completo del Plan semanal el texto sobre el horario o estado del recordatorio de preparativos.
- La configuración de notificaciones queda centralizada únicamente en Ajustes.

### 0.22.4 — Códigos de vinculación cortos

- Los espacios compartidos nuevos usan códigos de 7 caracteres fáciles de copiar.
- Se omiten caracteres visualmente confusos como `0/O` y `1/I` al generar códigos.
- Antes de crear el espacio se valida en Firebase que el código no esté ocupado.
- Los GUID largos creados por versiones anteriores continúan siendo compatibles y no necesitan migración.

### 0.6.1 — Plan semanal

- Primer plan de siete días integrado con la ruleta.
- Eliminación del botón redundante “Girar otra vez”; el botón principal permite volver a elegir.
- Una sola comida por fecha.
- Nuevo icono de la aplicación con una persona pensando en comidas.

### 0.6.2 — Recordatorios y Freezer

- Recordatorio diario convertido en ajuste global.
- La opción Freezer pasó de cada fecha del plan a la comida/receta, porque es una característica estable de la variante y siempre editable.

### 0.6.3 — Recetas y Alacena

- Recetas vinculadas con la Alacena.
- Ingredientes configurables por variante y generación de la Alacena a partir de las recetas.
- Soporte para ingredientes compartidos entre platos.

### 0.6.4 — Ruleta visual

- Limpieza de la pantalla principal y foco automático en el resultado después de girar.
- Iconos elegibles desde la lista de comidas y ruleta generada dinámicamente desde las categorías activas.

### 0.6.5 — Ingredientes opcionales

- Ingredientes obligatorios y opcionales, sin cantidades.
- Ingredientes visibles dentro del plan semanal.
- Reorganización del menú: Plan semanal, Ruleta, Comidas, Alacena y las demás secciones.
- Varias mejoras de separación, edición y consistencia visual en Comidas, Recetas y Alacena.

### 0.7 — Edición unificada

- Consolidación de la edición mediante lápiz/Listo.
- Alta, edición, activación y eliminación contextual de categorías, variantes, recetas e ingredientes.
- Estado de desplegables conservado durante el desplazamiento.
- Tiempo fijo de giro de 3 segundos.
- Indicadores de ingredientes faltantes dentro del plan.
- Primera entrega estable exportada para pruebas en dispositivo.

### 0.8 — Movimiento

- Animaciones de la pantalla de ruleta: salida del resumen, centrado previo, giro y entrada deslizada del resultado.
- Desplazamiento automático para mantener enfocado el panel de planificación.
- Uso y ajuste de componentes Material 3.

### 0.8.1 — Navegación pulida

- Limpieza visual de lápices y navegación de retroceso.
- La ruleta permanece centrada antes de comenzar a girar.

### 0.8.2 — Aviso para planificar

- Nuevo aviso opcional cuando aparece un día disponible para planificar.
- Contador hasta la próxima selección cuando los siete días están completos.

### 0.8.3 — Ajustes claros

- Ayudas contextuales en Ajustes.
- Rediseño de los controles de recordatorios y horarios.
- Mensajes de confirmación breves tipo toast.
- Mejoras de foco, botones, tachos, edición de categorías y presentación de ingredientes faltantes.
- Recordatorio de preparativos predeterminado a las 09:00 y aviso para planificar a las 00:00.

### 0.9 — Acompañamientos

- Nueva funcionalidad de acompañamientos.
- Lista general, asignación por categoría, activación individual, selección desde el plan y propuesta aleatoria.

### 0.9.x — Refinamiento de acompañamientos

- Refinamiento del desplegable de acompañamientos y de la edición de categorías.
- Prioridad de Alacena como regla opcional y bloqueo por fecha como regla obligatoria.
- Indicadores de disponibilidad más claros y eliminación de mensajes redundantes.
- Aleatoriedad de categorías, variantes y acompañamientos revisada.

### 0.10 — Planificación inteligente

- Revisión integral de la lógica de planificación y selección.
- Separación entre prioridad de Alacena, variedad y bloqueo por fecha.
- Reintento de la ruleta sin repetir la categoría anterior cuando hay alternativas.
- El plan volvió al formato móvil de siete días contados desde hoy.

### 0.10.1 — Bloqueo por fecha

- Corrección del bloqueo: ahora usa la fecha planificada de cada comida.
- Las comidas agregadas en una misma sesión ya no quedan bloqueadas como si todas hubieran ocurrido hoy.
- Ejecución del sorteo contra el día elegido, conservando el bloqueo real, la variedad y la Alacena como preferencia.

### 0.10.2 — Acompañamientos contextuales

- El selector de acompañamientos solo aparece cuando la categoría sorteada tiene al menos un acompañamiento habilitado.
- Se eliminaron el título y el mensaje vacío cuando no existen acompañamientos disponibles.

### 0.11 — Salsas

- Nueva lista general de Salsas accesible desde el menú hamburguesa.
- Asignación y activación de salsas por categoría.
- Selección aleatoria de una salsa al girar y posibilidad de cambiarla antes de agregar la comida al plan.
- Exclusividad entre acompañamientos y salsas por categoría.
- Persistencia de la salsa en el plan semanal, migración de base de datos sin pérdida de información e inclusión en importaciones y exportaciones JSON.

### 0.11.1 — Transición sincronizada

- El regreso a la pantalla inicial después de agregar una comida ahora sincroniza el ocultamiento del resultado, la reaparición del plan y el desplazamiento de la ruleta.

### 0.11.2 — Identidad cálida

- Paleta Material 3 fija en terracota, crema y tonos neutros cálidos para evitar acentos rosa o azul ajenos a la identidad de la app.
- Paleta oscura equivalente con contraste definido.
- Mayor separación entre los encabezados y el inicio de las listas desplazables en las pantallas principales.

### 0.12 — Edición manual del plan

- El plan semanal incorpora el mismo modo de edición con lápiz/Listo utilizado en las demás pantallas.
- Los días vacíos permiten agregar manualmente una categoría y una variante sin girar la ruleta.
- La carga manual admite acompañamiento o salsa según la configuración de la categoría.
- El botón para quitar una comida solamente aparece durante la edición.
- Las comidas manuales conservan la lógica existente de Alacena, historial y recordatorios.

### 0.12.1 — Historial por fecha planificada

- El historial representa las comidas guardadas y no los giros de la ruleta.
- Cada entrada usa la fecha para la que se planificó la comida; por ejemplo, una comida guardada para el 31 aparece como día 31 aunque se haya elegido antes.
- Se eliminó la hora del historial porque no representa la hora de la comida ni del giro.
- La migración corrige registros anteriores cuando puede relacionarlos de forma inequívoca con una comida planificada.

### 0.12.2 — Secciones contextuales

- En la lista de Comidas, Acompañamientos y Salsas solo aparecen cuando la categoría tiene elementos asignados.
- Durante la edición, las secciones vacías permanecen disponibles para permitir su configuración y vuelven a ocultarse al tocar Listo.

### 0.13 — Recetas completas

- Cada acompañamiento y cada salsa incorpora una receta editable.
- Sus ingredientes pueden ser obligatorios u opcionales, igual que en las variantes de comidas.
- La Alacena se genera a partir de las recetas de comidas, acompañamientos y salsas.
- Al planificar se combinan los ingredientes de la variante con los del acompañamiento o salsa seleccionados.
- Los ingredientes faltantes del conjunto se muestran individualmente en la ruleta y en el plan semanal.
- Cuando se guarda una comida se descuenta de la Alacena el conjunto de ingredientes utilizado.
- Nueva migración de base de datos que conserva las recetas y datos existentes.

### 0.13.1 — Historial dentro de Ajustes

- Historial dejó de ocupar una opción permanente en el menú hamburguesa.
- La pantalla continúa disponible desde Ajustes, dentro de la sección Datos.
- Se actualizaron las explicaciones para describir el historial de comidas planificadas y no el historial de la ruleta.

### 0.13.2 — Ajustes organizados

- La pantalla de Ajustes se divide visualmente en Bloqueo, Notificaciones, Datos e Información.
- Se agregaron encabezados y separación entre grupos sin modificar el funcionamiento de sus controles.

### 0.14 — Adicionales

- Acompañamientos y Salsas se agrupan bajo una única opción Adicionales en el menú hamburguesa.
- La pantalla utiliza un desplegable en el encabezado para cambiar entre tipos de adicional.
- Las listas, recetas y asignaciones de Acompañamientos y Salsas continúan siendo independientes.
- Se agregó Condimentos al selector exclusivamente como WIP visual, sin persistencia ni relación con comidas.
- La estructura queda preparada para incorporar más tipos de adicionales en versiones futuras.

### 0.15 — Lista personal predeterminada

- El archivo recibido desde el celular se incorporó como `app/src/main/assets/default-data.json` y reemplaza a la lista genérica para instalaciones nuevas.
- Se conservaron el archivo original de Quick Share y una copia idéntica dentro del proyecto.
- Se agregaron recetas iniciales para los diez acompañamientos y cuatro salsas incluidos en el archivo.
- Las recetas distinguen ingredientes obligatorios y opcionales, sin cantidades, y pueden editarse posteriormente desde la app.

### 0.15.1 — Espaciado consistente

- Se unificó el padding de los encabezados internos en Alacena, Comidas, Adicionales e Historial.
- Alacena utiliza ahora el mismo margen horizontal y vertical que las demás pantallas, evitando que su texto o botón de edición se vean cortados.
- Se conserva una separación uniforme antes del inicio de cada lista desplazable.

### 0.15.2 — Menú visual

- Las opciones del menú hamburguesa incorporan emojis representativos para reconocer rápidamente Ruleta, Comidas, Adicionales, Alacena y Ajustes.
- Los títulos internos de las pantallas permanecen sin emojis para conservar una presentación limpia.

### 0.15.3 — Recordatorio de preparación completo

- El recordatorio diario indica siempre qué comida está planificada para hoy.
- Si corresponde, recuerda sacar la comida del freezer.
- Revisa la Alacena al enviar el aviso y enumera los ingredientes obligatorios que todavía faltan.
- También incluye el acompañamiento o la salsa elegidos en el nombre de la comida.

### 0.16 — Edición de ingredientes

- Los nombres de los ingredientes pueden editarse directamente desde las recetas de comidas, acompañamientos y salsas.
- Al cambiar un ingrediente se conserva su disponibilidad en la Alacena, su condición de opcional y todos los vínculos con otras recetas.
- Se evita crear nombres vacíos o duplicados.

### 0.16.1 — Selector de Adicionales compacto

- Se redujo el ancho del selector de Acompañamientos, Salsas y Condimentos.
- El selector ahora reserva una separación estable antes del botón de edición y evita superponerse con él.

### 0.17 — Lista de compras

- El Plan semanal incorpora un único botón para compartir la lista de compras.
- La lista incluye los ingredientes obligatorios faltantes de las comidas, acompañamientos y salsas planificados, sin duplicados.
- Los productos se agrupan por Verdulería, Carnicería, Lácteos y fiambres, Pastas/arroz/panificados, Almacén y Otros.
- Se exporta como texto mediante el menú de Android y puede enviarse a Google Keep, mensajería u otras aplicaciones compatibles.

### 0.18 — Ingredientes reutilizables y sugeridos

- Al agregar ingredientes a una receta se muestran primero los ingredientes ya utilizados, con buscador.
- En salsas y acompañamientos se priorizan los ingredientes provenientes de otras recetas del mismo tipo.
- Los ingredientes ya presentes en la receta se ocultan de las sugerencias y se reutiliza el mismo elemento de la Alacena, evitando duplicados.
- Siempre permanece disponible la opción de agregar un ingrediente manualmente.

### 0.19 — Copia de seguridad completa

- Exportar genera un JSON completo con categorías, variantes, recetas, Alacena, acompañamientos, salsas, asignaciones, bloqueos, historial, plan semanal y ajustes.
- La copia puede compartirse o guardarse y luego restaurarse en otro dispositivo.
- La restauración completa reemplaza los datos locales y reconstruye las relaciones internas sin depender de los identificadores del dispositivo original.
- Los archivos anteriores continúan siendo compatibles como importaciones parciales de listas.

### 0.19.1 — Indicador visible de la ruleta

- La flecha de selección de la ruleta utiliza siempre un rojo intenso independiente de la paleta dinámica de Material.
- Los colores propios de los segmentos se mantienen estables y el centro conserva su tratamiento visual actual.

### 0.19.2 — Acciones del historial

- La opción para borrar el historial se eliminó de Ajustes y permanece únicamente dentro de la pantalla Historial.
- El botón “Borrar todo” ahora tiene fondo de color y conserva la confirmación antes de eliminar los registros.

### 0.19.3 — Optimización interna

- Room utiliza una única conexión compartida para la aplicación y los recordatorios.
- El historial incorpora un índice por fecha para mantener rápida su consulta al crecer.
- Se evitan emisiones de datos iguales que provocarían recomposiciones innecesarias.
- La ruleta reutiliza los objetos de dibujo durante la animación, reduciendo asignaciones por cuadro.
- Las compilaciones de publicación activan reducción y optimización de código y recursos.
- La entrega final fue validada con compilación limpia, pruebas unitarias, lint, R8, instalación como actualización y arranque en un emulador Android.

### 0.19.4 — Orden y ayuda de Ajustes

- La tarjeta Copia de seguridad aparece debajo de la tarjeta Datos.
- La ayuda de Versión muestra los últimos cambios incorporados en la versión instalada.

### 0.20 — Sincronización entre dispositivos

- Nuevo espacio compartido mediante GUID desde Ajustes.
- Se sincronizan categorías, variantes, recetas, ingredientes, Alacena, acompañamientos, salsas, asignaciones, bloqueos, plan semanal, historial y ajustes.
- El funcionamiento es local primero: la app continúa operativa sin conexión y conserva los cambios para el siguiente envío.
- Las modificaciones del plan se envían inmediatamente; el resto se sincroniza mediante una tarea diaria o con el botón “Sincronizar ahora”.
- Firebase usa autenticación anónima y membresía por GUID. Las reglas bloquean el listado de espacios y solo permiten leer o modificar un espacio después de haberse unido a él.
- La pantalla muestra el GUID, la fecha de la última sincronización y cualquier error de configuración o conexión.

### 0.20.1 — Sincronización incremental

- Corrección del estado diferente de la Alacena entre dispositivos vinculados.
- El plan continúa enviándose inmediatamente al agregar, editar o quitar una comida.
- Comidas, recetas, adicionales, Alacena, historial y ajustes continúan sincronizándose una vez por día o manualmente.
- La copia remota se combina por secciones y conserva la sección modificada más recientemente, evitando que un cambio del plan reemplace la Alacena o el catálogo con una copia anterior.

## Regla de versionado

Esta regla reemplaza los esquemas anteriores y debe conservarse para futuras tareas:

- **Funcionalidad nueva importante:** aumentar el segundo número. Se reserva para módulos o capacidades grandes, por ejemplo incorporar la Alacena, acompañamientos, sincronización u otra sección principal. Ejemplo: `0.9` → `0.10` → `0.11`.
- **Cambio pequeño, opción nueva o corrección sobre algo existente:** aumentar el tercer número. Incluye controles como “Priorizar Alacena”, retoques de comportamiento, interfaz y correcciones. Ejemplo: `0.9.1` → `0.9.2`, o `0.10` → `0.10.1`.
- No agregar cuartos o quintos números.
- `versionCode` siempre aumenta en uno en cada versión instalada/exportada.
- Cada versión debe tener un nombre breve de una o dos palabras que resuma su cambio principal. Los detalles completos quedan en las viñetas del historial.
- Generar un APK únicamente cuando se cierre una versión completa o se solicite expresamente. Durante las iteraciones se prueba desde Android Studio.
- El APK debe quedar dentro de `releases` en este proyecto, nunca en una carpeta externa de Codex.
- El nombre del APK debe incluir versión y nombre corto: `QueComemos-v<versión>-<Nombre-corto>.apk`. El nombre usa una o dos palabras, sin tildes ni espacios, separadas por guiones.

## Funcionalidades pendientes

- Incorporar una introducción explicativa de la aplicación mediante un popup. Debe mostrarse una sola vez después de instalarla y no volver a aparecer automáticamente. Desde Ajustes tiene que existir una opción para abrirlo nuevamente.
- Agregar ayudas explicativas específicas para cada sección disponible en el menú hamburguesa.
- Validar la sincronización entre dos dispositivos reales una vez habilitados Authentication anónimo, Firestore y las reglas del archivo `firestore.rules` en la consola de Firebase.

## Dónde se edita cada parte

| Parte | Ruta |
|---|---|
| Versión, firma y dependencias | `app\build.gradle.kts` |
| Actividad de entrada | `app\src\main\java\com\nacho\quecomemos\MainActivity.kt` |
| Navegación y estructura principal | `app\src\main\java\com\nacho\quecomemos\ui\QueComemosApp.kt` |
| Estado y acciones de interfaz | `app\src\main\java\com\nacho\quecomemos\ui\AppViewModel.kt` |
| Ruleta y panel de planificación | `app\src\main\java\com\nacho\quecomemos\ui\wheel\WheelScreen.kt` |
| Plan de siete días | `app\src\main\java\com\nacho\quecomemos\ui\calendar\CalendarScreen.kt` |
| Lista de comidas y recetas | `app\src\main\java\com\nacho\quecomemos\ui\meals` |
| Alacena | `app\src\main\java\com\nacho\quecomemos\ui\pantry` |
| Acompañamientos | `app\src\main\java\com\nacho\quecomemos\ui\sidedishes` |
| Salsas | `app\src\main\java\com\nacho\quecomemos\ui\sauces` |
| Lista de acompañamientos | `app\src\main\java\com\nacho\quecomemos\ui\sidedishes` |
| Lista de salsas | `app\src\main\java\com\nacho\quecomemos\ui\sauces` |
| Ajustes | `app\src\main\java\com\nacho\quecomemos\ui\settings\SettingsScreen.kt` |
| Modelos y reglas de selección | `app\src\main\java\com\nacho\quecomemos\domain` |
| Base de datos y repositorio | `app\src\main\java\com\nacho\quecomemos\data` |
| Sincronización Firebase | `app\src\main\java\com\nacho\quecomemos\data\FirebaseSync.kt` |
| Configuración del proyecto Firebase | `app\google-services.json`, `firebase.json` y `firestore.rules` |
| Notificaciones | `app\src\main\java\com\nacho\quecomemos\notifications\ReminderScheduler.kt` |
| Recursos, iconos y manifiesto | `app\src\main\res` y `app\src\main\AndroidManifest.xml` |
| Datos predeterminados personales | `app\src\main\assets\default-data.json` |
| Pruebas | `app\src\test` |
| APK entregables | `releases` |

## Abrir y probar en Android Studio

1. Abrir Android Studio.
2. Elegir **Open** y seleccionar `C:\Users\nacho\Documents\AndroidApp\QueComemos`.
3. Esperar la sincronización de Gradle.
4. Ejecutar `app` en un dispositivo o emulador con Android 8.0 o superior.

Validación completa desde la terminal del proyecto:

```powershell
$env:JAVA_HOME='C:\Program Files\Android\Android Studio\jbr'
.\gradlew.bat :app:assembleRelease :app:testDebugUnitTest :app:lintDebug
```

El APK de release se genera inicialmente en `app\build\outputs\apk\release\app-release.apk` y luego se copia a `releases\QueComemos-vVERSION.apk`.

## Firma e instalación

- La configuración de firma está en `app\build.gradle.kts` bajo `signingConfigs.compatible`.
- Por defecto utiliza `C:\Users\nacho\.android\debug.keystore`, alias `androiddebugkey`.
- Las variables `QUECOMEMOS_SIGNING_STORE`, `QUECOMEMOS_SIGNING_STORE_PASSWORD`, `QUECOMEMOS_SIGNING_KEY_ALIAS` y `QUECOMEMOS_SIGNING_KEY_PASSWORD` permiten reemplazar esos datos.
- Para que Android acepte una actualización, la aplicación instalada y el APK nuevo deben usar la misma firma. Si existe una instalación con otra firma, hay que desinstalarla antes de instalar esta entrega; eso elimina los datos locales de esa instalación.

## Tecnologías

- Kotlin y Java 17.
- Jetpack Compose con Material 3.
- Room y DataStore.
- Coroutines.
- Storage Access Framework para importar y exportar JSON.

## Textos de notificaciones

Las variantes se mantienen en `app\src\main\res\raw\notification_messages.json`. Cada sección contiene una lista: se puede agregar más de un objeto con `title`, `text` y, cuando corresponda, `action`; la aplicación elige uno al azar. Las variables entre llaves, como `{meal}`, `{mealPhrase}`, `{missingWarning}` y `{missingOnlyText}`, se completan automáticamente. El JSON forma parte del APK, por lo que cualquier edición requiere volver a compilar e instalar la aplicación.
