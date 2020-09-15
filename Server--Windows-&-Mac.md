# Servidor en Windows y Mac
( [en](https://github.com/corrados/jamulus/wiki/Server--Windows-&-Mac) | es )

[Inicio](Home) \> [Ejecutar un Servidor](Running-a-Server) \> Cómo empezar

**_Por favor asegúrate de haber leído la [descripción de servidores](Running-a-Server)_**

* **Usuarios de Windows** - Arranca el servidor utilizando la entrada de "Jamulus server" en el menú de inicio de Windows.

* **Usuarios de Macintosh** - Haz doble cilc en el icono de "Jamulus server" en Aplicaciones (suponiendo que has depositado los archivos allí siguiendo [estas instrucciones](Installation-for-Macintosh)).

* **Usuarios de Linux** - Consulta las [instrucciones para el servidor con interfaz gráfica](Server---Linux).

<img width="627" alt="server-setup" src="https://user-images.githubusercontent.com/4561747/87871031-19ed7280-c9a5-11ea-9104-6234a227ed62.png">

### Configuración de servidor público

1. Al activar "Mi Servidor es Público" deberías ver un mensaje de confirmación de que tu servidor se ha registrado correctamente.

1. Escribe el nombre, la ciudad y el país para que otros usuarios puedan identificarte con facilidad.

1. Especifica un género musical si quieres. Esto hará que tu servidor aparezca en la lista relevante para los clientes (ver más [detalles sobre los Servidores Centrales](Central-Servers)).

1. La ventana del Mensaje de Bienvenida aparece a todos los usuarios cuando se conectan al servidor (para ellos se abrirá la ventana automáticamente)

### Configuración de servidor privado

Si no quieres activar "Mi Servidor es Público", estarás ejecutando un servidor privado y debes [leer estas instrucciones](Running-a-Private-Server).

**Si quieres ejecutar un cliente en la misma máquina** tienes que conectar el cliente a `127.0.0.1` para un rendimiento óptimo. (Similarmente, si quieres conectar un cliente en otra máquina de tu red local, utiliza la dirección IP de red local del servidor).

### Grabación

Primero activa la grabación por parte del servidor estableciendo el Directorio de Grabación en la pestaña de Opciones. La grabación comienza cuando la primera persona se conecta al servidor y se detiene cuando la última persona se marcha. Utiliza el botón de "Nueva Grabación" para crear un nuevo sub-directorio en el cual se guardarán las grabaciones. Nota: las grabaciones son por pistas en el formato `.lof` de [Audacity](https://www.audacityteam.org/) y `.rpp` de [REAPER](https://en.wikipedia.org/wiki/REAPER). Abre los archivos respectivos para escucharlos en estas aplicaciones.


### Otras opciones

<img width="625" alt="server-options" src="https://user-images.githubusercontent.com/4561747/87871034-1e199000-c9a5-11ea-8df2-7f71e90d41fb.png">

Si muestras una [licencia Creative Commons](https://creativecommons.org/licenses/by-nc-sa/4.0/), los usuarios no podrán conectarse al servidor hasta que lo acepten.

**Usuarios de Windows** - Si quieres que el servidor arranque automáticamente al iniciar el sistema, activa la casilla correspondiente.

(Deja el campo de "Dirección Personalizada Servidor Central" vacío a menos que necesites listar tu servidor en un [servidor central privado](Choosing-a-Server-Type#central))





***

Ver también [Opciones de Línea de Comandos](Command-Line-Options) para ver otros parámetros que se pueden establecer.


