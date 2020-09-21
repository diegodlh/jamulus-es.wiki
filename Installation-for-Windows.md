# Instalación en Windows
( [en](https://github.com/corrados/jamulus/wiki/Installation-for-Windows) | es )

[Inicio](Home) \> [Uso de Jamulus](Getting-Started) \> Instalación en Windows

1. Descarga e instala un driver ASIO. Se recomienda usar una tarjeta de audio con driver ASIO nativo. Si no lo tiene, instala [este driver ASIO gratuito](http://www.asio4all.org) **antes de** instalar Jamulus.

2. **Después** [descarga y ejecuta el instalador para Windows de Jamulus](https://sourceforge.net/projects/llcon/files/).

3. Si te aparece un mensaje de advertencia, haz clic en "Más info" y "Ejecutar de todos modos" para instalar Jamulus.

4. Una vez hecho, mira cómo configurar ASIO4All (consulta abajo) si es lo que vas a utilizar, y la [Configuración de Hardware](Hardware-Setup).

## Configurar ASIO4All
*ASIO4All no se recomienda si tu interfaz de audio tiene su propio driver ASIO, puesto que este último podría proporcionar mejor latencia.*

Primero **cierra todas las aplicaciones** (sobre todo aquellos que podrían acceder a tu tarjeta de sonido) para minimizar conflictos. Ahora asegúrate de que solo **están activadas** las **entradas/salidas correctas** en su panel de control.
Puede que tengas que experimentar un poco para encontrar las correctas porque cada ordenador es diferente. Haz esto estando conectado a un servidor para escuchar tu voz o instrumento y comprueba que todo está bien configurado.

1. Abre la ventana de Configuración de Jamulus
1. Ve a _"ASIO Settings"_
1. Activa _advanced view_ en ASIO4All (haz clic en el icono de la herramienta abajo a la derecha
1. Abre las entradas de tu tarjeta de audio haciendo clic en el _icono de plus_ al lado del nombre de la tarjeta
1. Ahora activa/desactiva las entradas/salidas correctas

Muchas tarjetas internas se denominan Realtek High Definition Audio, Conexant o similar.
A menudo los auriculares y los altavoces están etiquetados como 'output' y los micrófonos como 'input'.

Si nada funciona, intenta reiniciar Jamulus y/o tu PC. 
Las entradas/salidas activadas muestran un botón iluminado y un botón de 'play'. Si ves una cruz roja o un símbolo amarillo, quizá tengas que cerrar otras aplicaciones. Se puede eoncontrar más información sobre cómo configurar ASIO4All en el manual de ASIO4All. Normalmente se encuentra en tu escritorio o en la carpeta donde se instala el archivo binario de ASIO4All (normalmente `C:\Archivos de Programa (x86)\ASIO4ALL v2\`).

***

## ¿Todo instalado?
Jamulus ha sido instalado y ahora puede utilizarse. Si no has configurado tu equipo de audio, consulta la [Configuración de Hardware](Hardware-Setup).

Para información detallada sobre la utilización de Jamulus, por favor consulta el [manual de ayuda](https://github.com/corrados/jamulus/blob/master/src/res/homepage/ES/manual-es.md).
