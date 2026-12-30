# What's new in LGA FileManager S3

## v1.09 (2026-12-30)

- **New:** el panel de Wasabi ahora puede actualizarse solo también en proyectos de Client, cuando otra persona sube o borra algo y el proyecto tiene los avisos prendidos.

## v1.08 (2026-12-29)

- **Fixed:** bajar la última versión de un clip desde Hiero ahora la encuentra aunque unos renders del shot lleven el código del vendor en el nombre y otros no.
- **Fixed:** con FileManager S3 anclado en la barra de tareas no se veía el progreso de las transferencias; ahora aparece el porcentaje sobre el ícono, y también se ven la pausa y los errores. (Windows only)

## v1.07 (2026-12-29)

- **Improved:** subir archivos pesados es varias veces más rápido, si tu conexión a internet lo permite. (Windows only)
- **Improved:** subir carpetas llenas de archivos muy chicos es casi el doble de rápido.
- **Improved:** el tiempo estimado de QUEUE se acerca antes al real al empezar una tanda, sobre todo con una conexión lenta.
- **Fixed:** si otra persona subía un archivo con el mismo nombre justo mientras vos lo subías, el tuyo lo pisaba, y si cancelabas lo borraba; ahora se conserva, el resto de la carpeta sube igual y, si son distintos, un aviso te dice cuál es. Con `Retry` en QUEUE elegís si reemplazarlo.
- **Fixed:** si las transferencias se cortaban porque falló el motor interno de la app, sólo quedaban en rojo en QUEUE; ahora un aviso te dice cuántas no terminaron, y con `Retry` las volvés a pedir.

## v1.06 (2026-12-28)

- **New:** el ícono de la barra de tareas muestra el progreso de las transferencias con una barra de color; al pasar el mouse ves cuánto falta y podés pausar. (Windows only)
- **New:** cuando las transferencias terminan con la ventana atrás, el ícono queda con un tilde, o con un «!» si algo falló, y si tardaron más de un minuto sale además un aviso; se apaga en Settings, con `Notify when transfers finish`. (Windows only)
- **New:** el ícono del Dock muestra una barra con el avance de las transferencias, amarilla en pausa y roja si algo falló. (macOS only)
- **New:** Media Tools puede pedirle a FileManager S3 que baje los shots que faltan y suba los comps de otros vendors, todos de una vez, desde el tab `VENDOR COMPS` que llega con Media Tools 1.03.
- **Improved:** el tiempo estimado de QUEUE ahora muestra horas y ya no salta cuando se mezclan archivos livianos y pesados.
- **Improved:** la ventana sigue respondiendo durante una tanda larga de transferencias, también con el proyecto abierto en una pestaña.
- **Improved:** bajar muchas carpetas llenas de archivos muy chicos es varias veces más rápido.
- **Improved:** un archivo de Wasabi cuyo nombre Windows no puede guardar, como uno que termina en espacio o en punto, ya no se baja encima de otro: se saltea, el resto baja igual y un aviso te dice cuáles fueron. (Windows only)
- **Improved:** mandar una transferencia (bajar, subir, mover, borrar o un Retry desde QUEUE) ya no congela la ventana: podés seguir trabajando mientras sale, también si mandás varias seguidas.
- **Fixed:** si la ventana quedaba fuera de la pantalla, la app andaba pero no se la veía; ahora vuelve sola a su lugar. (Windows only)
- **Fixed:** si un archivo de una descarga quedaba trabado, los que ya habían terminado seguían figurando sin terminar en QUEUE; ahora aparecen terminados enseguida.
- **Fixed:** borrar, renombrar, mover, bajar o subir un archivo o una carpeta con un espacio al principio o al final del nombre, o con « - Tama» adentro (como `Toma - Tamara.mov`), podía actuar sobre otro de nombre parecido. Ahora cada operación usa el nombre exacto, y si hay dos parecidos se ven los dos.
- **Fixed:** Cancel en QUEUE ahora también cancela las transferencias que recién mandaste y todavía se están preparando, y las que pidió otro programa al abrir la app; antes no hacía nada y seguían igual.
- **Fixed:** si cerrás FileManager S3 con una transferencia recién pedida, que todavía se está preparando, ahora también pregunta antes; antes se cerraba y la transferencia se perdía sin aviso.
- **Fixed:** arrastrar archivos o carpetas del panel Wasabi al Explorador o al escritorio vuelve a bajarlos: la descarga empieza al soltar, se ve en QUEUE, y los archivos aparecen en la carpeta cuando terminan de bajar. (Windows only)
- **Fixed:** si mandás varias transferencias seguidas, QUEUE las muestra y las baja en el orden en que las pediste.
- **Fixed:** si otro programa le pedía una descarga o una subida con FileManager S3 cerrado, la app se abría pero esa transferencia podía fallar con un aviso de que los servicios todavía estaban arrancando; ahora espera y la hace.
- **Fixed:** si la app se quedaba quieta unos segundos, por ejemplo con la computadora muy cargada, una carpeta que se estaba listando o una transferencia que recién se preparaba podía fallar con «Backend S3 reiniciado»; ahora sigue.

## v1.05 (2026-12-28)

- **Fixed:** si se cortaba un componente interno en medio de una descarga o una subida, la fila podía quedar abierta para siempre aunque el archivo hubiera llegado; ahora sigue y termina sola, y si no se puede queda como FAILED, con su Retry.
- **Fixed:** si la computadora estaba muy cargada al pedir una transferencia, la app podía decir que había fallado cuando en realidad seguía, o dejar esperando a todas las siguientes; ahora se fija antes de avisar.
- **Fixed:** si cancelabas una descarga o una subida apenas la pedías, las siguientes podían quedar esperando turno hasta reiniciar la app; ahora siguen de largo.
- **Fixed:** con la Mac muy exigida por otros programas, la app podía quedarse congelada hasta un minuto al abrirse o al cerrarse. (macOS only)

## v1.04 (2026-12-23)

- **Fixed:** al subir una carpeta con otras adentro, los archivos grandes podían quedarse unos 30 segundos esperando; ahora suben de corrido.
- **Fixed:** si cancelabas una subida justo cuando un archivo estaba por reintentarse, ese archivo se subía igual; ahora al cancelar se corta en el momento.
- **Fixed:** en QUEUE, con la limpieza automática prendida, un archivo que fallaba justo al terminar desaparecía de la lista; ahora queda como FAILED, con su Retry.
- **Fixed:** si un archivo de una subida quedaba trabado esperando la red, los que ya habían terminado seguían figurando sin terminar en QUEUE; ahora aparecen terminados enseguida.

## v1.03 (2026-12-23)

- **Improved:** FileManager S3 funciona con la nueva ShotSync, que es una sola app para Studio y Client: encuentra tus proyectos de Client sin configurar nada, y sigue andando si todavía tenés la versión anterior.
- **Improved:** si actualizás ShotSync con FileManager S3 abierto, los estados y los colores de los shots de Client siguen a la vista. (Windows only)
- **Improved:** los avisos y Settings dicen de qué app son las credenciales y el disco de Client: ShotSync o PipeSync Client.

## v1.02 (2026-12-22)

- **New:** FileManager S3 funciona también con ShotSync: si la tenés instalada, usa sus credenciales de Wasabi, su disco de trabajo y sus proyectos, y muestra los estados y los colores de los shots, sin configurar nada.
- **New:** si en la misma computadora tenés ShotSync Client y PipeSync Client, cada proyecto usa las credenciales, el bucket y el disco de la app que lo maneja, y podés transferir de los dos a la vez; si no se puede saber de cuál es un proyecto, la app te lo dice y no sube ni baja nada.
- **New:** con ShotSync Client el disco de trabajo es N: mientras no elijas otro en Settings, y si ese disco no está, la app te pide que lo elijas. (Windows only)
- **New:** el panel local se actualiza solo: si otro programa crea, modifica, renombra o borra archivos en la carpeta que tenés abierta, lo ves al momento, sin tocar Refresh y sin perder lo que tenías seleccionado.
- **Improved:** al abrir, la app ofrece Studio, Client o los dos según qué credenciales de Wasabi hay en la computadora: si están solo las de Client abre directo en Client, y si están las dos abrís una pestaña Client con Ctrl+Shift+T (Cmd+Shift+T en Mac).
- **Improved:** el panel de Wasabi se pone al día solo con lo que suben o borran otras personas en la carpeta que tenés abierta, sin tocar Refresh y sin perder lo que tenías seleccionado.
- **Improved:** el aviso de Wasabi sin configurar o con credenciales rechazadas ahora muestra qué carpeta falló, y si lo que falta son las credenciales de Client lo dice.
- **Improved:** con la app quieta se usa menos procesador: las pestañas que no están a la vista ya no consultan Wasabi, y los indicadores de velocidad de QUEUE y los controles internos de las transferencias trabajan solo mientras hay algo subiendo o bajando.
- **Fixed:** si volvías a la carpeta de arriba, o entrabas a otra, antes de que terminara de cargar la anterior, la lista podía quedar mostrando la carpeta vieja con la ruta de la nueva; ahora la lista siempre es la de la ruta que ves arriba.
- **Fixed:** subir, bajar o borrar en Wasabi dentro de una carpeta con `#`, `?` o `%` en el nombre ya no apunta a otra carpeta.
- **Fixed:** al subir o bajar con la carpeta abierta, cada archivo en cola aparece con su nombre y al terminar queda en la lista; antes podía salir una línea sin nombre, y el archivo recién llegado desaparecer hasta tocar Refresh.
- **Fixed:** la cantidad de archivos y el tamaño que se ven abajo de cada panel se actualizan cuando llega o se borra un archivo.
- **Fixed:** las subidas y las bajadas que mandás desde Nuke y Nuke Studio llegan siempre: si la app estaba ocupada o recién abriendo, alguna se perdía sin avisar.
- **Fixed:** si borrabas frames de una secuencia y quedaban menos de cuatro, los que seguían en el disco ya no desaparecen de la lista.
- **Fixed:** la primera pestaña usa las credenciales de Client; antes abría con las de Studio y avisaba que Wasabi no estaba configurado. Si te quedó guardada así, se corrige sola. (Client only)
- **Fixed:** en los avisos de error de Wasabi, una ruta larga ya no sale cortada. (Windows only)
- **Fixed:** si el motor de transferencias se cierra en medio de una subida o una descarga, esa transferencia ahora figura como fallida con su motivo y las siguientes arrancan normalmente; antes quedaba trabada y había que reiniciar la app.
- **Fixed:** cuando falla una subida, una copia o un renombrado en Wasabi, el aviso vuelve a mostrar el motivo real del error.

## v1.01

- **New:** Priority Download y Priority Upload: con click derecho, con Ctrl+Shift+← / Ctrl+Shift+→, o con Shift+click en las flechas de Download y Upload, lo que elegiste pasa adelante de todo lo que ya estaba en la cola y arranca apenas se libera lugar.
- **Improved:** Al subir un shot o una carpeta, los cachés y los intermedios de PlateWorker (cache, las corridas a medio terminar y lo que se dio de baja en cada workflow o proyecto) quedan afuera, así que la subida ya no carga cientos de GB que nadie usa. Para subir alguna de esas carpetas igual, elegila y subila.
- **Fixed:** Descargar o subir solo input y publish, y quedarse con las últimas versiones, ahora incluye también el review y el publish de las tasks 3D y DMP (`2_review` y `3_publish`), que antes quedaban afuera.
- **Fixed:** Borrar una secuencia de frames (local o en Wasabi) a veces no hacía nada, sobre todo después de abrir otras carpetas. Ahora se borra siempre, y si en la misma carpeta hay dos secuencias que solo cambian en el punto o el guion bajo antes del número de frame, se borra solo la que elegiste.

## v1.002

- **New:** Con click derecho sobre un archivo o una carpeta aparece Copy as Path, que copia su ruta como texto, o su dirección s3:// si está en Wasabi (también con Ctrl+Shift+C, o Cmd+Shift+C en Mac).
- **Improved:** Si la conexión falla al buscar o bajar una actualización, la app espera y vuelve a probar sola hasta tres veces.
- **Improved:** Ya no se puede bajar, subir, mover, copiar o borrar un archivo que otra transferencia está usando: la app te avisa cuál es y qué lo está usando, en vez de largar las dos a la vez. Lo demás de esa misma carpeta se sigue encolando, así que podés ir subiendo archivos de a uno mientras sube el resto.
- **Fixed:** El primer tooltip que aparece al abrir la app ya no queda encima del puntero tapando el botón: sale debajo, como los demás. (macOS only)
- **Fixed:** En QUEUE, un path largo ya no se escribe encima de las columnas Size y Progress: si no entra, se abrevia por el medio y deja a la vista el shot y el número de cuadro, y al pasar el mouse ves el path completo.
- **Fixed:** Cancelar una subida o una descarga en QUEUE ahora la frena de verdad, y una subida ya no borra de Wasabi los archivos que ya estaban aunque la hayas lanzado con Overwrite existing.
- **Fixed:** La pausa de QUEUE ahora frena también las descargas de archivos chicos, que antes seguían bajando aunque la cola dijera Paused.

## v1.001

- **Fixed:** en QUEUE, el ETA ya no aparece cortado mientras se calcula: muestra --:-- hasta tener velocidad, y Stalled si la transferencia se frena.

## v1.000

- **Improved:** Download first, middle & last frames también aparece con Compare activo, y cada frame baja a su carpeta del shot sin tener que entrar a ella.
- **Improved:** el botón Download del Media Manager de Nuke pregunta si saltear o pisar los archivos que ya tenés en disco, en vez de pisarlos.
- **Improved:** el tab ACTIVITY ahora se llama QUEUE: es el mismo de siempre, con las subidas y descargas a Wasabi.
- **Fixed:** Con Compare activo, mover, renombrar, cortar y pegar o copiar en el panel de Wasabi ya muestra el resultado al terminar, y Refresh ya no vuelve a mostrar las carpetas como estaban antes.
- **Fixed:** Mover o renombrar una carpeta en Wasabi ya no aparece como fallido en QUEUE cuando en realidad se movió completa.
- **Fixed:** El texto de Download first, middle & last frames en el click derecho ya no se ve cortado como «middle _last».
- **Fixed:** Download clip de Nuke Studio ya no vuelve a bajar los clips que ya tenés en disco: los saltea sin preguntar, y ya no falla con los que están abiertos en Nuke Studio.

## v0.919

- **New:** Nuke Studio can upload the project you just saved straight to Wasabi, asking first only if that file is already there.
- **New:** Ctrl+Alt+click a folder (Cmd+Option+click on Mac), or right-click it and choose Expand all subfolders, to open it together with all its subfolders.
- **New:** In the Wasabi panel you can copy files and folders and paste them into another Wasabi folder without downloading them: right-click Copy (Ctrl+C), then Paste in each destination. Files that already exist there are never overwritten.
- **Improved:** Renaming or moving many individual files in Wasabi, like the frames of a sequence, is now many times faster.
- **Fixed:** Quitting no longer leaves the app frozen when a Wasabi listing is still arriving.
- **Fixed:** Opening the app no longer sometimes shows "The listing failed" on the Wasabi tabs. (Windows only)
- **Fixed:** Renaming individual files in Wasabi no longer waits up to fifteen minutes on a stalled connection before continuing with the remaining files.
- **Fixed:** A Wasabi move or rename that can't be done, for example because the destination already has an item with that name, now shows as failed in Activity instead of done.
- **Fixed:** Cutting items in Wasabi, opening another folder and pasting now moves the items you cut, not other items with the same name.

## v0.918

- **New:** Task information distinguishes the responsible artists from Viewers who retain access. Role changes refresh task information even when the assigned names stay the same.
- **New:** Tabs take the color of their project, toned down to fit the tab bar, and favorites without a color of their own show it too. (Studio only)
- **New:** Right-click a tab to jump to any active project straight from the menu, without saving it as a favorite first. (Studio only)
- **New:** Right-click a tab and choose Reset tab color to remove a color you set by hand.
- **Improved:** The installer is much smaller (about 51 MB instead of 188 MB), so updates download faster, and FileManager S3 takes about 700 MB less disk space. (Windows only)
- **Improved:** Renaming or moving a folder in the Wasabi panel retries by itself when the connection drops halfway, instead of leaving part of the files behind.
- **Fixed:** Downloads started from the command line appear in Activity immediately and finish correctly there even if a transfer notification is missed.

## v0.917

- **New:** Right-click a sequence in the Wasabi panel and choose Download first, middle & last frames to check it without downloading the whole thing.
- **New:** An arrow between the two path bars opens the Local folder on the Wasabi side; hold Shift and it flips to open the Wasabi folder on the Local side.
- **New:** The update window now shows what's new before you install, the app shows it once after an update you didn't see, and Help has a What's New button with the full history.
- **Improved:** The app now checks for updates every few hours while it stays open, not only at startup. Remind me later waits one day instead of a week, and closing the update window won't ask again until you restart the app.
- **Improved:** The right-click menu now has Upload on the Local panel and Download on the Wasabi panel.
- **Improved:** Shot and task folders and the shot info card now show the Review Netflix and SL Approved statuses with their own label and color. (Client only)
- **Improved:** Calculate size shows the name of the folder it is measuring, lists the loose files and sequences in your selection, and stacks several results instead of piling them on top of each other.
- **Improved:** A failed auto-update now leaves an update log, and the error message tells you where to find it.
- **Improved:** In the update window, Update now is highlighted as the main action instead of looking disabled.

## v0.916

- **Improved:** The "Transfer services unavailable" notice is now a single window with an expandable Details, and a repeating error shows a counter instead of stacking windows.
- **Improved:** Error messages no longer send you to support or to the log files: they point to Details instead.
- **Improved:** The download overwrite warning now shows only the number of files (or the file name), and folders that simply merge no longer trigger it.
- **Improved:** The title of the selected tab is now pure white when the tab has a background color.
- **Fixed:** If the transfer services stop while the app is open, they now restart on their own instead of leaving uploads and downloads dead until you restart the app.
- **Fixed:** Permanent delete and Paste's Replace no longer follow junctions and delete the files on the other side. (Windows only)
- **Fixed:** Downloaded update installers are now deleted after use instead of piling up on disk.
- **Fixed:** Uninstalling now removes the leftover cache, logs and the app folder itself. (Windows only)
