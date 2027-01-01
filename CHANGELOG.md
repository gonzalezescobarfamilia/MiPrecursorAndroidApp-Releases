# Historial de cambios

## v1.60.1
- ANDROID: Ajustadas las **7 paletas de colores** en **modo claro** y **modo oscuro** a las recomendaciones tonales de **Material Design 3**, con fondos claros más luminosos, gris carbón equilibrado en oscuro, mejor contraste y separación más nítida entre tarjetas y superficies.

## v1.60.0
- ANDROID: Nueva sección **Tonos predeterminados de la app** en **Ajustes → Alarmas y recordatorios** para elegir por separado el tono predeterminado de **Notificaciones y recordatorios** y de **Alarmas**, con vista previa y restablecimiento al del sistema.
- ANDROID: Ahora también puedes fijar cualquier sonido como tono predeterminado directamente desde el **selector de tonos** y desde la **Suite de Sonidos**, con distintivo visual para identificar los predeterminados actuales.
- ANDROID: Cada nuevo evento, recordatorio, horario de predicación, alarma o rutina hereda automáticamente el tono predeterminado correspondiente sin alterar los existentes, con soporte en **copias de seguridad** y **sincronización en Google Drive**.

## v1.59.2
- ANDROID: Al buscar actualizaciones después de saltar una o más versiones, ahora se reúnen automáticamente las novedades de todas las versiones intermedias tanto desde el historial general como desde los lanzamientos recientes publicados.

## v1.59.1
- ANDROID: Actualizado el ícono de la aplicación con la nueva versión en alta resolución, eliminando el marco de color en el ícono del launcher para que se ajuste a borde completo en cualquier formato.

## v1.59.0
- ANDROID: Tipografía personalizada en toda la interfaz con **Nunito** como fuente predeterminada (distinta a la del sistema) y contraste nítido en títulos y negritas.
- ANDROID: Nuevo selector de **Fuente tipográfica** en **Ajustes → Apariencia y Tema** y en el asistente inicial con **22 opciones** de estilos (**Sans**, **Serif**, **Manuscrita**, **Mono**, **Display** y **Sistema**), vista previa en vivo y respaldo en copias de seguridad y sincronización con Google Drive.

## v1.58.1
- ANDROID: Actualizado el ícono oficial de la aplicación, las pantallas de bienvenida y versión, y el ícono de notificaciones con el nuevo diseño de cronómetro, ruta y lista de verificación sobre degradado morado y coral.

## v1.58.0
- ANDROID: Corregido el **volumen gradual** de las alarmas para que suba de forma natural y perceptual desde 0% hasta el volumen configurado, evitando que el respaldo lo fuerce al 100% antes de tiempo.
- ANDROID: Notificación del **cronómetro** mucho más visible: ahora aparece fuera de la sección *Silenciadas* (manteniéndose en silencio) y muestra el reloj en tamaño grande tanto en vista colapsada como expandida.
- ANDROID: Agregada la acción **Finalizar** en la notificación del cronómetro cuando alcanza 5 minutos, junto con un selector en **Ajustes** y en la pestaña **Cronómetro** para elegir entre **abrir confirmación** (predeterminado) o **guardar directo** con notificación para **Deshacer** y **Editar**.

## v1.57.0
- ANDROID: Agregado un botón de **visualización (ojo)** en las tarjetas expandidas de **Eventos**, **Tareas**, **Recordatorios**, **Metas** y **Registros de predicación** (incluidos meses cerrados) para abrir una vista de **solo lectura** con todos los detalles completos sin entrar a edición.
- ANDROID: Desde la nueva vista de solo lectura puedes leer y seleccionar texto completo (título, ubicación y notas), consultar fecha/horario, repetición, recordatorios, tono/vibración, progreso de meta o subtareas, y pasar rápidamente a **Editar**, **Copiar**, **Convertir**, **Completar** o **Eliminar** cuando aplique.

## v1.56.0
- ANDROID: El **volumen incremental** de las alarmas ahora inicia desde **0%** y sube suavemente hasta el **100% del volumen actual de alarma del dispositivo** durante el tiempo configurado.
- ANDROID: Agregados **10 tonos cortos y 10 largos discretos** en formato **8-bit** (*Susurro*, *Niebla*, *Rocío*, *Bruma*, *Terciopelo*, *Sutil*, *Calma*, *Alba Sereno*, *Seda* y *Eco Tenue*), filtrables bajo la nueva categoría **Discreto** en la suite de sonidos.

## v1.52.1
- ANDROID: Los campos de texto ahora inician con **mayúscula** automáticamente (excepto contraseñas, PIN, teléfonos y campos numéricos) y muestran un botón **X** a la derecha para borrar todo el contenido cuando hay texto.
- ANDROID: En diálogos, paneles y la nota flotante, el **foco** se ubica automáticamente en el campo principal y la vista se desplaza para mantener visibles el campo activo y los botones de acción cuando aparece el teclado en pantalla.

## v1.52.0
- ANDROID: Nueva gestión de **Cursos bíblicos** con perfiles de estudiante (**Nombre**, **Dirección**, **Teléfono**, **Publicación** y **Notas**), opción para archivar/reactivar o eliminar con **Deshacer**, búsqueda y estadísticas del mes. Accesible desde la nueva tarjeta en **Informes** y mediante acceso rápido en la tarjeta *Cursos bíblicos* de **Inicio**.
- ANDROID: En **Registrar horas de predicación** ahora puedes marcar la casilla **Curso bíblico** (o elegir la faceta **Curso bíblico**), seleccionar uno o varios estudiantes (con creación y edición rápida en línea) y **separar el tiempo dedicado** entre la actividad principal y cada curso como registros independientes, manteniendo el contador manual como opción secundaria.
- ANDROID: El conteo mensual de **Cursos bíblicos** en **Inicio**, **Informes**, **Metas** y el widget ahora contabiliza **estudiantes únicos** que recibieron curso ese mes (por ejemplo, 3 registros de Juan y 4 de Sofía cuentan como 2 cursos).
- ANDROID: Base de datos local (migración segura), respaldos cifrados y sincronización en Google Drive actualizados para conservar los perfiles de estudiantes y sus vínculos con total compatibilidad con copias anteriores.

## v1.51.1
- ANDROID: Colores de **Eventos** más diferenciados visualmente entre categorías y opciones de color, con tarjetas mejor distinguidas (fondo suave, borde y barra lateral en su color) e indicadores más visibles en el calendario mensual.
- ANDROID: Al pulsar **Copiar** en un evento o elemento individual (desde **Inicio**, **Agenda**, selección simple o dentro del editor), ahora se abre el formulario de nuevo elemento con los datos precargados (conservando cambios sin guardar como la fecha) listo para ajustar y guardar sin modificar el original, mostrando la fecha de destino al confirmar.

## v1.51.0
- ANDROID: Nueva acción para **copiar** un **Evento**, **Meta**, **Recordatorio** o **Tarea** sin generar duplicados conflictivos: asigna identificadores independientes, desvincula series repetitivas o plantillas de horario, diferencia el título automáticamente (`(Copia)`, `(Copia 2)`, …) y reinicia el progreso, registros y posposiciones manteniendo subtareas o metas listas para reutilizarse.
- ANDROID: **Selección múltiple** en **Agenda** al **mantener pulsado** cualquier elemento para seleccionar varios a la vez, marcar todo/nada y ejecutar acciones rápidas en lote (**Eliminar**, **Copiar**, **Completar** o **Marcar pendiente**) con opción para **Deshacer**.

## v1.50.0
- ANDROID: Los **Recordatorios** ahora permiten **posponer** (**snooze**) alertas directamente desde la notificación o desde el editor, además de configurar un **vínculo opcional** con otro elemento de la agenda (se limpia automáticamente si el destino deja de existir o se elimina).
- ANDROID: Tarjetas de **Recordatorio** y **Evento** más claras con una sola línea de metadata principal: hora, repetición e indicador breve si está pospuesto en **Recordatorios**; horario con etiquetas compactas de categoría y faceta en **Eventos**.
- ANDROID: Nueva acción explícita **Convertir a…** para cambiar entre **Evento**, **Tarea**, **Recordatorio** y **Meta**. Al convertir hacia **Evento** se abre el editor para asignar categoría y faceta de predicación; al convertir desde **Evento** hacia otro tipo se muestra un aviso breve de los datos que se descartarán.

## v1.49.0
- ANDROID: Las **Tareas** ahora admiten **subtareas opcionales** desde el editor para agregar pasos, marcarlos o desmarcarlos, reordenarlos y eliminarlos, manteniendo ocultos categorías, facetas y ubicación.
- ANDROID: Tarjeta de **Tarea** simplificada con **casilla interactiva** en su color de acento, **fecha corta** y contador compacto de subtareas (por ejemplo, `2/4`), permitiendo marcar pasos directamente al expandir la tarjeta sin abrir el editor.
- ANDROID: Base de datos local (migración segura), borradores y sincronización/respaldos en Google Drive actualizados para conservar subtareas manteniendo total compatibilidad con copias anteriores.

## v1.48.0
- ANDROID: Las **Metas** ahora admiten seguimiento cuantitativo opcional con **barra de progreso**, **periodo o ventana** (diario, semanal, mensual, anual o fecha objetivo) y tipos de meta (**Horas**, **Estudios**, **Racha** y **Personalizada**).
- ANDROID: Las metas de **Horas** y **Estudios** se calculan automáticamente desde tus registros de predicación del periodo sin reemplazar la meta mensual configurada en **Ajustes**; las metas de **Racha** y **Personalizada** permiten registrar el avance manualmente.
- ANDROID: Las metas existentes sin objetivo numérico se conservan como hitos simples (`Objetivo: <fecha>`), y los respaldos y la sincronización en Google Drive ahora incluyen los datos de progreso manteniendo compatibilidad con copias anteriores.

## v1.47.0
- ANDROID: Los respaldos y la sincronización en Google Drive ahora limpian automáticamente categorías, facetas de predicación, ubicaciones y campos no admitidos en **Tareas**, **Recordatorios** y **Metas**, conservando intactos los datos de **Eventos**.
- ANDROID: Mayor solidez interna al diferenciar **Evento**, **Tarea**, **Recordatorio** y **Meta** desde la importación y exportación, evitando conflictos innecesarios con copias anteriores sin alterar tu historial local.

## v1.46.0
- ANDROID: Diferenciación visual y funcional entre **Evento**, **Tarea**, **Recordatorio** y **Meta** en la **Agenda** e **Inicio**, desde el más completo (**Evento**) hasta el más simple (**Meta**).
- ANDROID: Las **categorías** y **facetas de predicación** ahora solo están disponibles en **Eventos**, y los filtros de categoría se ocultan al filtrar por **Tareas**, **Recordatorios** o **Metas**.
- ANDROID: Nuevas tarjetas distintivas para cada tipo (barra de categoría en **Eventos**, lista de verificación con casilla cuadrada en **Tareas**, aviso suave con campana en **Recordatorios** e insignia de hito con bandera en **Metas**), junto con indicadores propios en el calendario mensual y notificaciones.

## v1.45.3
- ANDROID: Mantenido visible el indicador del día de **Hoy** en las vistas **Diaria**, **Semanal** y **Mensual** de la **Agenda** al cambiar de fecha, semana o mes, con acceso directo para volver a hoy y marca distintiva en el calendario y encabezados del día actual.

## v1.45.1
- ANDROID: Blindado el orden de escritura en la sincronización con Google Drive (SAF) para validar la frescura del respaldo remoto y completar la subida antes de aplicar cambios locales y actualizar el estado base.
- ANDROID: Preservación de tonos locales exclusivos del sistema en eventos y alarmas al restaurar copias de seguridad (tanto en modo Fusionar como en Reemplazar).

## v1.45.0
- ANDROID: Respaldos cifrados completos (`.mbenc` / `MBENC2`) que ahora incluyen fotos y audios de notas activas y del borrador, foto de perfil y tonos propios, con aviso si algún archivo falta localmente o supera los 18 MB.
- ANDROID: Restauración e inspección compatibles tanto con copias anteriores (`MBENC1`) como con copias completas (`MBENC2`), mostrando en el diálogo el conteo de adjuntos multimedia y tonos propios antes de restaurar.

## v1.44.0
- ANDROID: Nuevos filtros por tipo en la **Agenda** (**Todos**, **Eventos**, **Tareas**, **Recordatorios** y **Metas**) con conteo de pendientes en vivo.
- ANDROID: Nueva tarjeta desplegable de **Pendientes** en la **Agenda** que agrupa tareas, recordatorios y metas sin completar (resaltando las vencidas), para completarlas en un toque o abrirlas directamente.

## v1.43.0
- ANDROID: El editor de la **Agenda** ahora permite cambiar entre **Evento**, **Tarea**, **Recordatorio** y **Meta**, adaptando automáticamente los títulos, sugerencias, fechas y texto de finalización a cada tipo.
- ANDROID: Las tareas, recordatorios y metas nuevas ahora usan valores más prácticos por defecto (categoría **Personal** si no hay filtro activo, título listo para escribir y **Meta** marcada por fecha sin hora fija) y pueden tener título libre incluso dentro de **Mi Predicación**.
- ANDROID: Las tarjetas de **Agenda** e **Inicio** ahora distinguen visualmente cada **Tarea**, **Recordatorio** y **Meta** con su etiqueta e ícono, tachan las tareas y recordatorios completados y actualizan los avisos de borrador y eliminación según el tipo.

## v1.42.0
- ANDROID: Nuevo botón flotante desplegable en la **Agenda** para crear directamente un **Evento**, **Tarea**, **Recordatorio** o **Meta**, con el título del editor adaptado al tipo elegido.
- ANDROID: Agregado el botón flotante para **volver al inicio** en las pestañas con listas de **Reloj** (Alarmas, Rutinas, Temporizador y Cronómetro), igual que en Inicio, Agenda, Notas, Informes, Estadísticas y Ajustes.

## v1.41.0
- ANDROID: Agregadas nuevas categorías en la **Agenda** (**Asamblea**, **Asignación** y **Personal**) que no suman horas al informe de predicación, con sus filtros e íconos correspondientes.
- ANDROID: Preparada la base de datos y la sincronización en Google Drive para distinguir entre **Evento**, **Tarea** y **Recordatorio**, manteniendo compatibilidad con respaldos anteriores.

## v1.40.0
- ANDROID: Nuevos ajustes en **Ajustes** para elegir el **día de inicio de semana** (lunes o domingo) y mostrar el **número de semana del año**; la **Agenda** (semanal y mensual), las **Estadísticas** y la sincronización de horarios semanales ahora respetan automáticamente estas preferencias (incluidas en copias de seguridad y sincronización).
- ANDROID: Corregido el funcionamiento de **alertas, alarmas, recordatorios y temporizador** para una programación y entrega más confiable en segundo plano.
- ANDROID: Mejorada la sincronización de **horarios semanales** para que coincidan con la semana mostrada según tu configuración y eviten duplicados al aplicar cambios.

## v1.39.0
- ANDROID: Nuevo **contacto para envío de informes** (editable manualmente o seleccionado desde tu directorio sin permisos extra) tanto en **Informes** como en **Ajustes → Perfil**.
- ANDROID: Envío rápido del informe mensual por **WhatsApp en PDF o imagen (PNG)** en un toque desde el formulario de **Informes** y la vista previa S-4-S, además de acceso directo para enviar el resumen en texto al chat del contacto.
- ANDROID: El contacto guardado para tus informes se incluye en las copias de seguridad cifradas y en la sincronización con Google Drive (SAF).

## v1.38.0
- ANDROID: Perfil de usuario más completo en **Ajustes** y en el asistente inicial: ahora puedes añadir tu **imagen de perfil** (con vista previa ampliada y sin permisos extra de almacenamiento), **congregación**, **grupo**, **fecha de inicio** con cálculo de antigüedad y una **meta o texto personal**.
- ANDROID: La pantalla de **Inicio** ahora muestra tu avatar circular (o tus iniciales) junto al saludo y tu congregación, con acceso directo a tu perfil al tocarlo.
- ANDROID: La foto y los datos del perfil se conservan en tus copias de seguridad cifradas y se sincronizan automáticamente con Google Drive (SAF).

## v1.37.0
- ANDROID: El cronómetro ahora requiere un mínimo de 5 minutos para poder registrarse o mostrar el diálogo de guardado; si se detiene antes, se descarta directamente sin preguntar.
- ANDROID: Límite máximo de 15 horas seguidas por sesión en el cronómetro: al cumplirse, se detiene automáticamente, libera todos los procesos y alarmas en segundo plano para cuidar la batería y muestra una alerta avisando que debes iniciar de nuevo si deseas seguir contando.

## v1.36.1
- ANDROID: Actualizados los íconos de notificación en la barra de estado con siluetas monocromáticas definidas (ícono de la app, cronómetro, temporizador, alarma y agenda) para evitar que aparezcan como un cuadro blanco.

## v1.36.0
- ANDROID: Eliminada la dualidad entre ventanas flotantes internas y sobre otras apps: ahora puedes elegir un único modo activo en **Ajustes → Ventanas flotantes** (o cambiar desde la propia ventana), abriendo directamente solo el modo seleccionado.
- ANDROID: Las ventanas flotantes **sobre otras apps** (Cronómetro/Temporizador y Nota rápida) ahora se pueden redimensionar libremente arrastrando la esquina inferior derecha (con doble toque o botón en Ajustes para restablecer el tamaño), recordando tus medidas.
- ANDROID: Corregido el cierre inesperado al abrir o mostrar las herramientas flotantes mediante contexto de ventana (`WindowContext`) dedicado, manejo seguro del servicio en primer plano y ajustes de diseño interno.

## v1.35.0
- ANDROID: Nuevo modo opcional **«Mostrar sobre otras apps»** en las ventanas flotantes de **Cronómetro / Temporizador** y **Nota rápida**, para mantenerlas visibles y arrastrables mientras usas otras aplicaciones (como JW Library o Zoom), con opción de minimizarlas a burbuja, pestañas entre cronómetro y temporizador, borrador de nota sincronizado con la app y cierre rápido desde la notificación persistente.

## v1.34.0
- ANDROID: La ventana flotante de cronómetro ahora incluye pestañas para cambiar entre **Cronómetro** (por defecto) y **Temporizador**, sincronizado con el reloj de la app y con atajos de duración rápida, ajuste de horas/minutos/segundos y controles de pausa, +1 minuto y detención.

## v1.33.0
- ANDROID: Nuevas plantillas rápidas de recordatorios para los eventos de la agenda: puedes crear, editar y eliminar plantillas (incluyendo «Evento grande» de ejemplo), aplicarlas en un toque y sincronizarlas automáticamente con Google Drive.
- ANDROID: Ahora los recordatorios configurados en días antes del evento admiten una hora fija opcional (por ejemplo, «1 día antes a las 7:00 PM») en lugar de depender de la hora de inicio.
- ANDROID: Nuevo horario de silencio configurable en Ajustes y sincronizado con Google Drive; las alertas que caigan dentro de esa franja se posponen al finalizar el silencio (sin retrasarse después del inicio del evento).

## v1.32.0
- ANDROID: Los eventos de la agenda ahora admiten hasta 5 recordatorios diferentes antes de comenzar, con anticipación de hasta 5 días (mediante opciones rápidas o valores personalizados en minutos, horas o días), sincronización y notificaciones independientes.

## v1.31.0
- ANDROID: Los eventos de la agenda ahora permiten agregar fecha y hora de finalización de forma opcional mediante casillas «Tiene finalización», desplegando campos iguales a los de inicio y actualizando cómo se muestran en las tarjetas y la sincronización.

## v1.30.1
- ANDROID: En tabletas y pantallas grandes, Ajustes y el botón de sincronización con Google Drive (cuando está activa) ahora se muestran en la parte inferior de la barra lateral de navegación, evitando duplicarlos en el menú superior.

## v1.30.0
- ANDROID: Nuevos controles `-` / `+` para ajustar rápidamente horas, minutos y minutos previos en los registros diarios y en los informes mensuales, con paso automático de minutos a horas y diseño cómodo en todo tipo de pantallas.
- ANDROID: Ahora puedes ajustar manualmente las horas y minutos del informe mensual, ver cuándo fue modificado respecto a lo registrado y restablecer el total calculado en un toque.
- ANDROID: Al guardar un informe mensual con minutos sobrantes puedes decidir si trasladarlos al siguiente mes; si aceptas, se crea o actualiza un registro «Mes anterior» el día 1 del mes siguiente para evitar duplicaciones.
- ANDROID: Protección de meses anteriores: la aplicación ahora avisa y pide confirmación antes de crear, editar o eliminar registros o informes de meses ya cerrados, enviados, con plazo del día 10 vencido o cuyo informe S-4-S ya fue generado o exportado (PDF, PNG o texto).

## v1.29.0
- ANDROID: Rediseñado el widget de pantalla de inicio para mostrar la información de la pestaña Inicio y adaptarse al redimensionar: formato solo texto en 4×1 dando protagonismo a las horas registradas, y círculo de progreso con métricas de cursos, jornadas, actividad de hoy y alarmas al ampliarlo a 4×2 o mayor tamaño, respetando la paleta y modo de tema globales y abriendo la pestaña Inicio al pulsarlo.
- ANDROID: Agregados accesos directos al mantener pulsado el ícono de la aplicación en el launcher para iniciar el cronómetro, crear un evento, escribir una nota nueva o configurar una alarma.
- ANDROID: Añadidos los cuatro accesos directos como mosaicos (tiles) disponibles para agregar al panel de Ajustes rápidos de la barra de notificaciones.

## v1.28.0
- ANDROID: Nuevo selector explícito de perfil (Publicador, Precursor Auxiliar, Precursor Regular y Precursor Especial / Misionero) en el asistente inicial y en Ajustes, adaptando las metas y los campos del informe mensual.
- ANDROID: Nueva faceta «Horas Acreditadas» para precursores regulares y especiales, con campo de concepto en lugar de notas, ocultación de cursos bíblicos, vista previa en tiempo real y suma mensual agrupada por concepto (separada por comas) en los Comentarios del informe sin afectar las horas de predicación ni el año de servicio.
- ANDROID: Exportación visual del informe mensual en formato oficial S-4-S (11/23) con vista previa en pantalla y opciones para compartir o guardar en PDF, imagen PNG o texto.

## v1.27.0
- ANDROID: Nueva opción en las alarmas para aumentar gradualmente el volumen del tono hasta por 1 minuto, con selector libre de cualquier duración entre 0 y 60 segundos, ajustes rápidos y respaldo en sincronización.
- ANDROID: Ampliada la suite original de sonidos 8-bit a 40 tonos (10 nuevas melodías con versión corta para notificaciones y versión larga para alarmas).
- ANDROID: Eliminado el botón redundante para abrir en el Reloj del sistema desde el editor de alarmas y retirado el permiso innecesario.

## v1.26.1
- ANDROID: La sincronización con Google Drive (SAF) ahora solicita refrescar la carpeta y los archivos antes de leerlos, y evita dar un falso éxito si el respaldo remoto está vacío o aún se está sincronizando.
- ANDROID: El mensaje al finalizar cada sincronización ahora muestra un resumen real de los cambios descargados y subidos (por ejemplo, eventos, notas, horarios, alarmas o «Todo al día»).

## v1.26.0
- ANDROID: Actualizado el instalador de actualizaciones dentro de la app al sistema moderno de Android (`PackageInstaller`), con manejo claro de cancelaciones y errores durante la instalación.
- ANDROID: Al finalizar una actualización iniciada desde la app se limpian los archivos temporales, se envía una notificación para reabrirla (con permiso opcional en Android 13+ solicitado justo antes de instalar) y se muestra confirmación al volver a abrirla.

## v1.25.1
- ANDROID: Al vincular una carpeta de Google Drive (SAF), la sincronización se habilita automáticamente si ya existe una clave guardada o te pide la clave en ese momento para activarla en un solo paso (también tras restaurar durante la configuración inicial).
- ANDROID: Corregidos cierres inesperados al sincronizar entre dispositivos o al abrir Ajustes en un segundo teléfono, protegiendo la reprogramación de alarmas y recordatorios, las comprobaciones de permisos y biometría, y evitando transferir claves locales incompatibles mediante el respaldo del sistema.
- ANDROID: Mejorada la estabilidad al leer y escribir archivos en carpetas SAF/Drive en distintos dispositivos y proveedores.

## v1.25.0
- ANDROID: Nueva paleta de colores «Morado y Lila» basada en tonos morado, lila, negro, gris oscuro y blanco (en modo claro y oscuro), establecida como la paleta por defecto de la aplicación, las preferencias iniciales y el widget.

## v1.24.0
- ANDROID: Rediseñadas las tarjetas de eventos en Agenda (vistas Diaria, Semanal y Mensual) con el mismo formato compacto, en columnas y expandible al tocar que se usa en Inicio, aprovechando mejor el espacio y siguiendo la disposición elegida en Inicio.
- ANDROID: La búsqueda en Agenda ahora inicia contraída en un botón de lupa y se expande automáticamente al pulsarlo con foco listo para escribir, unificando el mismo comportamiento con Notas (incluyendo cierre con el botón Atrás).

## v1.23.0
- ANDROID: Nueva suite original de 20 sonidos de 8 bits generados en la app (10 cortos para notificaciones y 10 más largos en bucle para alarmas), con vista previa por estilos desde Ajustes y filtros en el selector de tonos.
- ANDROID: Ahora puedes importar audios propios desde tu dispositivo (MP3, WAV, OGG, M4A, AAC o FLAC) usando el selector del sistema sin permisos de almacenamiento, con opciones para previsualizarlos, renombrarlos y eliminarlos en la pestaña «Mis audios».
- ANDROID: Nuevo ícono oficial de la aplicación con maletín de predicación coral/crema, smartphone al frente y sombrero ámbar sobre fondo verde bosque.

## v1.22.1
- ANDROID: Eliminada la pestaña de Reloj mundial de la pantalla de Reloj para mantener una experiencia más enfocada en Alarmas, Rutinas, Temporizador y Cronómetro.

## v1.22.0
- ANDROID: Nueva pantalla dedicada de Reloj accesible desde Inicio («Alarmas de reloj») y la barra superior, con 5 pestañas integradas: Alarmas, Rutinas, Temporizador, Cronómetro y Reloj mundial.
- ANDROID: Nuevas rutinas rápidas de preparación con lista de verificación vinculables directamente a alarmas nuevas o existentes, además de un comparador horario mundial con ajuste rápido de hora.
- ANDROID: Nuevo temporizador de cuenta regresiva con funcionamiento en segundo plano, extensión rápida (+1 min) y selección personalizada de tono y vibración, junto con cronómetro unificado con vueltas parciales, avisos periódicos y respuesta configurable de sonido/vibración.

## v1.21.0
- ANDROID: Selector personalizado de tono del sistema (incluyendo modo silencioso) y vista previa instantánea tanto en alarmas de reloj como en recordatorios de eventos.
- ANDROID: Nuevos patrones de vibración configurables (Estándar, Suave, Doble pulso, Creciente, Intenso o Sin vibración) con prueba táctil inmediata, reproducción real en segundo plano y respaldo en sincronización.

## v1.20.0
- ANDROID: Nuevo selector de disposición en Inicio para alternar entre modo Automático, Lista (1 columna), 2 columnas y 3 columnas (disponible en pantallas grandes), adaptándose automáticamente al ancho disponible.
- ANDROID: Rediseñadas las tarjetas de Actividad de hoy, Actividad registrada, Horarios de predicación y Alarmas de reloj en Inicio con vista compacta desplegable al tocarlas para reducir el ruido visual y aprovechar mejor cada columna.

## v1.19.3
- ANDROID: Mejorada la fluidez general de la interfaz al desplazar listas y pantallas principales.
- ANDROID: Optimizada la carga y visualización de fotos en las notas para consumir menos memoria y responder más rápido.
- ANDROID: Aligerado el arranque de la aplicación al diferir las tareas en segundo plano para mostrar la pantalla inicial sin demoras.

## v1.19.2
- ANDROID: Suavizado el modo oscuro en todas las paletas y fondos de notas hacia tonos carbón y pizarra equilibrados, evitando negros casi puros.

## v1.19.1
- ANDROID: Suavizados los fondos, tarjetas y tonos claros de notas en todas las paletas del modo claro para eliminar blancos quemantes y mejorar la comodidad visual.

## v1.19.0
- ANDROID: El perfil y las metas de precursor en Ajustes ahora se muestran en modo de solo lectura cuando ya fueron configurados, permitiendo editarlos en cualquier momento con un toque.
- ANDROID: Optimizada la pantalla de Ajustes con selectores compactos en panel inferior para la paleta de colores y la escala de la interfaz, además de secciones desplegables para seguridad, sincronización, respaldos y confiabilidad de alarmas.

## v1.18.1
- ANDROID: Corregida la sincronización entre dispositivos para evitar conflictos masivos falsos tras restaurar respaldos o migrar datos, y eliminada la duplicación automática de eventos al resolver conflictos.
- ANDROID: El diálogo de conflictos ahora selecciona por defecto la versión más reciente, agrupa los eventos de una misma serie recurrente para resolverlos en un toque y limpia copias duplicadas en Drive.

## v1.18.0
- ANDROID: Optimizadas las pantallas de estadísticas, bloqueo y alarmas, así como la gestión de copias de seguridad y actualizaciones, para ofrecer una experiencia más ágil y estable.

## v1.17.0
- ANDROID: Añadida sincronización rápida con Google Drive desde cualquier pantalla mediante el gesto de deslizar hacia abajo (pull to refresh) y un botón directo en la barra superior cuando la sincronización automática está activada en Ajustes.
- ANDROID: Separada la configuración de «Bloqueo de la aplicación» de la clave de cifrado de Drive y copias de seguridad para evitar confusiones.
- ANDROID: Añadidas nuevas opciones de protección de acceso con contraseña alfanumérica y con el bloqueo de pantalla del sistema (huella, rostro, patrón o PIN del teléfono), además de poder usar biometría como respaldo del PIN o contraseña.

## v1.16.0
- ANDROID: Separados claramente los eventos programados en el calendario de los registros de predicación realizada: «Horarios de predicación» ahora muestra únicamente eventos previstos en el calendario (sin contabilizar horas) y la pantalla de Inicio incorpora la sección independiente «Actividad registrada» para consultar, editar o eliminar las jornadas que sí suman a tus metas, informes y estadísticas.
- ANDROID: Desde cualquier evento de «Mi Predicación» (en Inicio o Agenda) ahora puedes pulsar «+ Registrar horas» para abrir el formulario de registro precargado con sus datos y contabilizar la actividad efectuada sin mezclarla con el horario del calendario.

## v1.15.0
- ANDROID: Añadido paso de respaldo y sincronización en el asistente de inicio para vincular Google Drive o cargar una copia cifrada (.mbenc) desde la primera configuración; al restaurar o sincronizar, muestra directamente la pantalla independiente de permisos del dispositivo antes de entrar a la aplicación.

## v1.14.0
- ANDROID: Añadida confirmación de salida al crear o editar eventos y notas, con la opción «Guardar borrador» para retomar la edición más tarde desde Inicio, Agenda o Notas.
- ANDROID: En los eventos de «Mi Predicación», el título permanece fijo y ahora se habilita el selector unificado de «Faceta de predicación» (incluyendo la opción «Personalizado»), compartido también al registrar horas.
- ANDROID: Al marcar como completado un evento de «Mi Predicación», ahora se pregunta si deseas registrar su duración como actividad y se abre el formulario precargado con la duración, faceta, fecha, notas y cursos editables.

## v1.13.0
- ANDROID: Todos los campos de texto de la aplicación inician automáticamente con mayúscula.
- ANDROID: La categoría «Predicación» ahora se muestra como «Mi Predicación», y la sección de horarios de predicación muestra únicamente los eventos de esta categoría usando el mismo formulario del calendario.
- ANDROID: Añadidas confirmaciones antes de eliminar eventos, alarmas, notas, tomos, libros o copias de seguridad, junto con la opción «Deshacer» tras cada eliminación.
- ANDROID: Corregido el borrado de eventos en el calendario para garantizar que solo se elimine el elemento o serie seleccionada sin afectar otros registros.

## v1.12.1
- ANDROID: Actualizado el ícono de la aplicación con un nuevo diseño de paraguas de fondo y teléfono al frente.

## v1.12.0
- ANDROID: Calendario de Agenda renovado con soporte completo para eventos de todo el día, eventos de varios días, duración personalizada, selector visual de hora y fecha, ubicación y paleta de colores por evento.
- ANDROID: Repetición configurable de eventos (diaria, lunes a viernes, semanal por días, mensual y anual) con edición o eliminación selectiva de solo el evento elegido, este y los siguientes, o toda la serie.
- ANDROID: Buscador rápido por título, lugar o notas en Agenda, resaltado del día actual con acceso directo «Hoy» e indicadores de color por evento en las vistas diaria, semanal y mensual.

## v1.11.0
- ANDROID: Al registrar horas de predicación ahora los campos inician en blanco, permite editar la fecha desde el inicio (con el día actual por defecto) y ofrece sugerencias de facetas de predicación junto con historial de descripciones guardadas anteriormente.
- ANDROID: El registro y la contabilización de horas se limitan exclusivamente a la predicación, dejando reuniones, estudio personal y adoración en familia únicamente como eventos de agenda con recordatorios y alarmas.

## v1.10.0
- ANDROID: Módulo de notas renovado con organización jerárquica en Tomos y Libros personalizados, soporte para etiquetas con búsqueda y filtrado, y 25 fuentes tipográficas de distintos estilos.
- ANDROID: Visualización en modo solo lectura con cambio entre Lista y Cuadrícula, colores de fondo por nota, menú de acciones rápidas (fijar, copiar, duplicar, color, seleccionar, archivar, editar y eliminar) y barra de acciones por lote.
- ANDROID: Nuevos espacios de Archivo (restablecible a su libro/tomo de origen) y Papelera (con restauración y borrado automático tras 30 días), además de buscador compacto expandible.

## v1.9.0
- ANDROID: Flujo automático de actualización por GitHub completamente dentro de la app (descarga con barra de progreso, verificación de firma digital e instalación directa sin navegador).

## v1.8.0
- ANDROID: Sincronización multi-dispositivo en Drive (SAF) con detección de conflictos en 3 vías, verificación previa a la escritura, fusión de copias duplicadas y sincronización cifrada de fotos y audios de notas.
- ANDROID: Respaldo cifrado manual y automático programable (frecuencia y horario configurables) con historial de copias generadas y restauración segura (reemplazar o fusionar) con copia preventiva.
- ANDROID: Publicación de releases en GitHub con nombre de APK en formato `MiPrecursor-vx.y.z.apk`.

## v1.7.1
- ANDROID: Renovadas las 6 paletas de colores Material 3 (modo claro y oscuro) con combinaciones más vivas, expresivas y contrastadas.
- ANDROID: Mejorados los colores de acento por categoría de actividad, el degradado principal de Inicio y las vistas previas de paletas en Ajustes y asistente inicial.

## v1.7.0
- ANDROID: Soporte completo para tabletas y pantallas grandes con diseño en múltiples columnas en Inicio, Agenda, Notas, Informes, Estadísticas y Ajustes.
- ANDROID: Barra de navegación lateral automática en pantallas anchas, pantalla de bienvenida y desbloqueo por PIN adaptados en dos columnas.
- ANDROID: Hojas modales y editores optimizados en ancho y columnas para aprovechar mejor el espacio horizontal en tabletas.

## v1.6.0
- ANDROID: Búsqueda rápida y automática de nuevas versiones al abrir la aplicación desde el repositorio oficial fijo.
- ANDROID: Visualización del changelog detallado directamente en pantalla al detectar una actualización, sin depender de enlaces externos.
- ANDROID: Flujo de GitHub Releases mejorado para publicar automáticamente las notas detalladas de cada versión.

## v1.5.0
- ANDROID: Blindados los recordatorios y las alarmas de reloj con programación exacta, servicio dedicado en primer plano, controles desde la notificación y reprogramación automática tras reinicios, actualizaciones o cambios de hora.
- ANDROID: Mejorado el cronómetro para que siga contando con precisión en segundo plano y muestre controles activos en la barra de notificaciones.
- ANDROID: Agregado redimensionamiento táctil dentro de la pantalla para el cronómetro, la calculadora y la nota rápida flotantes.

## v1.4.0
- ANDROID: Agregado asistente de inicio animado para presentar la aplicación, personalizar metas y apariencia, y revisar o conceder todos los permisos en un solo paso.
- ANDROID: Habilitada la navegación por deslizamiento lateral (swipe) entre las pantallas principales y subpestañas de Informes y Estadísticas.
- ANDROID: Añadido botón flotante Material 3 para volver al inicio en las listas de la aplicación.

## v1.3.0
- ANDROID: Agregado registro y edición de informes de meses anteriores con ingreso directo de horas, cursos y observaciones.
- ANDROID: Incorporada la definición y el cálculo completo del año de servicio de 12 meses (septiembre a agosto del año siguiente) en Informes, Estadísticas y Ajustes.

## v1.2.0
- ANDROID: Agregado widget de pantalla de inicio en formato 4×1 con el resumen mensual de horas registradas, horas faltantes para la meta y días restantes del mes.

## v1.1.1
- ANDROID: Renombrada la aplicación a Mi Precursor y actualizado el paquete de la app a `com.chxrlyglez.miprecursor`.

## v1.1.0
- ANDROID: Habilitada la compilación Release optimizada con R8/ProGuard y flujo automático de GitHub Releases para generar APK y AAB firmados.
- ANDROID: Nueva sección en Ajustes para verificar y abrir actualizaciones disponibles directamente desde GitHub.
- ANDROID: Añadidas alarmas de reloj, sección de notas enriquecidas con fuentes, fotos y audios, y herramientas flotantes en la barra superior.

## v1.0.0
- ANDROID: Lanzamiento inicial de Mi Bitácora con agenda espiritual, horarios personalizados, informes mensuales, estadísticas y respaldo cifrado en Drive (SAF) con PIN.
