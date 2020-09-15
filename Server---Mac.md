# Servidor en Mac
( [en](https://github.com/corrados/jamulus/wiki/Server---Mac) | es )

[Inicio](Home) \> [Ejecutar un Servidor](Running-a-Server) \> Instalación en Mac

# A partir de Jamulus 3.5.4 ESTA PÁGINA SE HA QUEDADO OBSOLETA.

## Para versiones actuales, por favor consulta [las instrucciones para el servidor aquí](Server--Windows-&-Mac).

Las siguientes instrucciones son para Jamulus <= 3.5.3

**_Por favor asegúrate de haber leído la [descripción de los servidores](Running-a-Server)_**

Tras instalar Jamulus, puedes ejecutarlo en el [modo de servidor](Choosing-a-Server-Type) que elijas, utilizando la [Terminal](https://www.macworld.co.uk/how-to/mac-software/how-use-terminal-on-mac-3608274/) para abrir Jamulus con la opción `-s` como sigue:

1. Primero, cierra Jamulus si está en marcha.

1. Empieza una sesión en la Terminal.

1. Necesitarás saber la ruta completa a la aplicación de Jamulus (ejemplo abajo) para que puedas ejecutar el comando siguiente. Tiene que ser todo en una única línea:

`/Applications/Jamulus.app/Contents/MacOS/Jamulus -s`

Pulsa Enter para arrancar el servidor. Se registra automáticamente en el servidor central oficial. Simplemente escribe el nombre, la ciudad y el país para que otros usuarios puedan identificarte con facilidad. **También lee esta [nota importante sobre los servidores centrales](Central-Servers).**

Puedes parar el servidor cerrando su ventana o pulsando CTRL+C en la Terminal.

**Si quieres ejecutar un cliente en la misma máquina**, PRIMERO arranca Jamulus como lo harías normalmente (estará en modo cliente). ENTONCES arranca tu servidor como se indica arriba. Ten en cuenta que en este caso deberás conectar el cliente a la dirección `127.0.0.1` para un mejor rendimiento.


***

Ver también [Opciones de Línea de Comandos](Command-Line-Options) para otros parámetros que se pueden establecer.
