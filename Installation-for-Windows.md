# Instalación en Windows
( [en](https://github.com/corrados/jamulus/wiki/Installation-for-Windows) | es )

[Inicio](Home) \> [Uso de Jamulus](Getting-Started) \> Instalación en Windows

1. Descarga e instala un driver ASIO. Se recomienda usar una tarjeta de audio con driver ASIO nativo, o instalar [este driver ASIO gratuito](http://www.asio4all.org) **antes de** instalar Jamulus.

2. **Después [descarga y ejecuta el instalador para Windows de Jamulus](https://sourceforge.net/projects/llcon/files/)** (o [compila Jamulus](Compiling) si quieres).

3. Si te aparece un mensaje de advertencia, haz clic en "Más info" y "Ejecutar de todos modos" para instalar Jamulus.

4. Una vez hecho, mira cómo configurar ASIO4All (consulta abajo) si es lo que vas a utilizar, y la [Configuración de Hardware](Hardware-Setup).

## Configurar ASIO4All
*ASIO4All no se recomienda si tu interfaz de audio tiene su propio driver ASIO, puesto que este último podría proporcionar mejor latencia.*

Primero cierra todas las aplicaciones (sobre todo aquellos que podrían acceder a tu tarjeta de sonido) para minimizar conflictos. Si estás utilizando el driver ASIO4ALL, asegúrate de que las entradas/salidas en su panel de control están activadas: abre la ventana de configuración de Jamulus, ve a "Configuración ASIO", activa advanced view (haz clic en el icono de la herramienta abajo a la derecha) y abre las entradas de la tarjeta de audio haciendo clic en el icono de plus al lado del nombre de la tarjeta. Ahora activa/desactiva las entradas/salidas correctas. Puede que tengas que experimentar un poco para encontrar las correctas porque cada ordenador es diferente. Haz esto estando conectado a un servidor para escuchar tu voz o instrumento. Si nada de esto funciona, prueba a reiniciar Jamulus o tu PC. Se puede consultar más información en el manual de ASIO4ALL que probablemente se encuentre en tu escritorio.

***

## ¿Todo instalado?

Consulta la [Configuración de Hardware](Hardware-Setup)
