# Instalación en Linux
( [en](https://github.com/corrados/jamulus/wiki/Installation-for-Linux) | es )

[Inicio](Home) \> [Uso de Jamulus](Getting-Started) \> Instalación en Linux

**Ahora mismo no tenemos paquetes oficiales disponibles para Jamulus, pero compilar las fuentes es bastante sencillo.**

## Obtén Jamulus

Abre una terminal (línea de comandos - `CTRL+ALT+t` en Ubuntu y distros relacionadas), y descarga y descomprime las fuentes para [la última versión desde aquí](https://github.com/corrados/jamulus/releases/latest).

Si quieres usar git (`sudo apt install git`), utiliza esto para obtener la última versión oficial:
~~~
R=`curl -s https://api.github.com/repos/corrados/jamulus/releases/latest | grep -oP '"tag_name": "\K(.*)(?=")'` && wget https://github.com/corrados/jamulus/archive/$R.tar.gz && tar -xvf $R.tar.gz
~~~

## Instala las dependencias

En distros basadas en **Ubuntu**  18.04+ y en Debian 9 o 10, utiliza esto:

Primero, `sudo apt-get update` (de lo contrario puedes obtener mensajes de "no encontrado")

`sudo apt-get install build-essential qt5-qmake qtdeclarative5-dev qt5-default qttools5-dev-tools libjack-jackd2-dev`

En **Debian** 11 (bullseye) o posteriores, y la versión de Raspberry Pi Raspbian Buster o posterior, utiliza:

`sudo apt-get install build-essential qt5-qmake qtdeclarative5-dev qt5-default qttools5-dev-tools libjack-jackd2-dev`

En **Fedora** utiliza:

`sudo dnf install qt5-qtdeclarative-devel jack-audio-connection-kit-dbus jack-audio-connection-kit-devel`

#### Opcional, pero recomendado

[QjackCtl](https://qjackctl.sourceforge.io) es una utilidad para ayudarte a configurar Jack (instalado como parte de las dependencias mencionadas arriba):

`sudo apt-get install qjackctl`

También puedes plantearte usar un [kernel low-latency](https://help.ubuntu.com/community/UbuntuStudio/RealTimeKernel) (por ej. para Ubuntu 18.04: `sudo apt-get install linux-lowlatency-hwe-18.04`).

## Compílalo

Ahora `cd` a la carpeta de las fuentes de Jamulus que has descargado (con `git` o tras [descargar el archivo .zip](https://github.com/corrados/jamulus/releases/latest)):

```shell
cd jamulus
```
y compila las fuentes con los siguientes comandos (el último `make` puede tardar varios minutos):

~~~
qmake Jamulus.pro
make clean
make
sudo make install
~~~

## Ahora configura tu tarjeta de sonido para que funcione con Jamulus

Los clientes de Jamulus necesitan [Jack](https://jackaudio.org/) para funcionar, pero hay que configurarlo primero. El método recomendado es utilizar QjackCtl. La configuración exacta de Jack dependerá de lo que es capaz tu interfaz/tarjeta de audio.

Configura Jack para hacer lo siguiente:

1. Elige el **Interfaz** que quieres utilizar (puede haber varios en la lista)
2. Establece la **Frecuencia de Muestreo en 48000**
3. Establece los **Cuadros/Periodo en 128** y Periodos/Buffer en 2 para empezar
4. Reinicia Jack para que surta efecto la nueva configuración

**Para ejecutar Jamulus, escribe `Jamulus`** (con J mayúscula) **en la línea de comandos** (debería abrirse el cliente de Jamulus)

Jamulus se instala en `/usr/local/bin`. Ahora puedes eliminar la carpeta de las fuentes si quieres.

Si tienes problemas con cortes de sonido (en particular errores de XRUN mostrados por Jack/QJackctl) prueba con valores más altos (por ej. 256 cuadros o 3 periodos) en el paso 3 anterior, o más bajos (por ej. 64 cuadros) para un mejor rendimiento. Si no, ver la [página de resolución de problemas](Client-Troubleshooting).

Consulta también la [Configuración del Hardware](Hardware-Setup)

## Para actualizar tu instalación a una nueva versión

Descarga las nuevas fuentes como en [Obtén Jamulus](Installation-for-Linux#obtén-jamulus) y repite solamente las [instrucciones de compilación](Installation-for-Linux#compílalo) como si fuera una nueva instalación.

## Nota para frikis

* "make clean" es esencial para eliminar los archivos de Qt generados automáticamente, los cuales están presentes en el archivo .tar.gz y que quizá no concuerden con la versión de Qt que estás utilizando.

* Para utilizar una librería compartida de OPUS en lugar del que viene integrado usa qmake `"CONFIG+=opus_shared_lib" Jamulus.pro`.

* Para utilizar este archivo configura el software con `qmake "CONFIG+=noupcasename" Jamulus.pro` para asegurarte de que el nombre de destino de este software es jamulus en lugar de Jamulus.

* Usuarios de Raspberry Pi: quizá quieras compilar el cliente en otra máquina y ejecutar el archivo binario en el Raspberry Pi. En este caso, las únicas librerías que necesitas para ejecutarlo son aquellos necesarios para la compilación de un [servidor "headless"](Server---Linux#ejecutar-un-servidor-headless) pero _con_ las librerías de audio para Jack.

* A partir de la versión 3.5.3, Jamulus ya no es compatible con Qt4.








