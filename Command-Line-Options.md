# Opciones de Línea de Comandos
( [en](https://github.com/corrados/jamulus/wiki/Command-Line-Options) | es )

[Inicio](Home) \> Configurar Jamulus

MIentras que las funciones más comunes de Jamulus pueden configurarse usando la interfaz gráfica, Jamulus también puede ser controlado utilizando estas opciones en la línea de comandos. Exactamente cómo se hace dependerá de tu sistema operativo.

Por ejemplo, en Windows, para activar la grabación con la opción `-R`: haz clic derecho en el acceso directo de Jamulus y elige "Propiedades" > Destino. Añade los argumentos necesarios a Jamulus.exe:

`"C:\Program Files (x86)\Jamulus\Jamulus.exe" -s -R "C:\ruta\a\tus\Grabaciones"`

Para Macintosh, arranca una ventana de Terminal y ejecuta Jamulus con las opciones deseadas como sigue:

`/Applications/Jamulus.app/Contents/MacOS/Jamulus -s -R "/ruta/a/tus/grabaciones"`

***

Puedes ver todas las opciones posibles soportadas por tu versión arrancando Jamulus con la opción `-h`.


| Corto | Nombre largo | `[...]` significa parámetro opcional | |
|-------|--------------|--------------------------------------|-|
|    -a |--servername     | Nombre del servidor, requsito para estado HTML (no confundir con "[nombre]" en `-o`) | (solo servidor) |
|    -c |--connect        | Conectar con una dirección de servidor al arrancar, formato `dirección[:puerto]` | (solo cliente) |
|    -d |--discononquit   | Desconectar todos los clientes al salir | (solo servidor) |
|    -e |--centralserver  | Hace que el servidor sea público. |  (solo servidor) [Ver nota](Choosing-a-Server-Type#público). |
|    -f |--listfilter     | Lista blanca con IPs para registrarse en la lista de servidores de este servidor. | (solo servidor central) [Ver nota](Choosing-a-Server-Type#central). |
|    -F |--fastupdate     | Utiliza modo 64 muestras. Requiere un procesador potente para evitar cortes, y más ancho de banda si los clientes también se conectan con la opcion de "Activar Buffers Pequeños". | (Solo servidor) |
|    -g |--pingservers    | Envía ping a los servidores de la lista para mantener abierto el puerto NAT | (solo servidor central) (y [ver esta nota](Running-a-Private-Server#nota-para-frikis) para ver por qué)  |
| -h,-? |--help           | Este texto de ayuda | (cliente y servidor) |
|    -i |--inifile        | Nombre de archivo de inicialización | (cliente y servidor) |
|    -j |--nojackconnect  | Deshabilitar conexiones automáticas de Jack | (solo cliente) |
|    -l |--log            | Habilitar registro, establece nombre del archivo | (solo servidor) |
|    -L |--licence        | Muestra una licencia CC que cada nueva conexión debe aceptar | (solo servidor) |
|    -m |--htmlstatus     | Habilita un archivo de estado HTML, establece un nombre de archivo | (solo servidor) |
|    -M |--mutestream     | Arranca Jamulus en estado muteado | (solo cliente) |
|    -n |--nogui          | Deshabilitar interfaz gráfica  | (cliente y servidor) |
|    -o |--serverinfo     | Detalles de localización del servidor en el formato (ver también [QLocale](https://doc.qt.io/qt-5/qlocale.html#Country-enum)): <br/>`[nombre];[ciudad];[[país como ID de QLocale]]; ...` <br/>`[dirección servidor1];[nombre servidor1];[ciudad servidor1];[país servidor1 como ID QLocale]; ...` <br/> `[dirección servidor2]; ...` | (primero para cualquier servidor; adicionales solo para el servidor central - [ver nota](Choosing-a-Server-Type#central).) |
|    -p |--port           | Número del puerto UDP local. Por defecto es 22124 | (solo servidor) |
|    -R |--recording      | Incluye una ruta editable donde se deben guardar los archivos (entrecomillado si es apropiado). <br/>La grabación se detiene cuando se detiene el servidor (se marcha la última persona). <br/>Si el servidor recibe una señal `SIGUSR1` durante una grabación, comenzará una grabación nueva. <br/>Si el servidor recibe una señal `SIGUSR2` conmutará la grabación entre encendida/apagada. <br/>Hay controles de GUI equivalentes. | (solo servidor) Ver descripción en [Configuración del Servidor](Server--Windows-&-Mac#grabación). |
|       |--norecord       | Arranca la grabadora con la grabación desactivada (3.5.11+) | (solo servidor) |
|    -s |--server         | Arrancar en modo servidor | (solo servidor) [Ver nota](Choosing-a-Server-Type) |
|    -t |--notranslation  | Deshabilitar traducciones | (cliente y servidor) |
|    -T |--multithreading | Habilitar multithreading | (solo servidor) |
|    -u |--numchannels    | Número máximo de canales. Por defecto son 10, el máximo son 50 | (solo servidor) |
|    -w |--welcomemessage | Mensaje de bienvenida al conectarse. Soporta el formateo HTML y CSS (en línea). También acepta un archivo de texto externo para mensajes más complejos: Por ej.: `./Jamulus -s -n -w /ruta/a/mensajeBienvenidaJamulus.txt` | (solo servidor) |
|    -z |--startminimized | Arranca minimizado | (solo servidor) |
|       |--ctrlmidich     | Canal para recibir mensajes de controlador MIDI | (solo cliente), ver [Consejos y Trucos](Tips,-Tricks-&-More#usar-la-opción---ctrlmidich-para-utilizar-un-controlador-midi) |
|       |--clientname     | Título de ventana y nombre de cliente en Jack | (solo cliente) |




