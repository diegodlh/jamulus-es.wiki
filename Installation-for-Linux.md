# Instalación en Linux
( [en](https://github.com/corrados/jamulus/wiki/Installation-for-Linux) | es )

[Inicio](Home) \> [Uso de Jamulus](Getting-Started) \> Instalación en Linux

**Ahora mismo no tenemos paquetes oficiales disponibles para Jamulus, pero compilar las fuentes es bastante sencillo. También puedes echar un vistazo al issue [#223](https://github.com/corrados/jamulus/issues/223) para ver si tu distribución ofrece paquetes**

## Script de instalación
Los siguientes comandos de descarga e instalación están agregados en un script de instalación (ver la sección ["Bash Script para Descargar y Compilar"](Installation-for-Linux#bash-script-para-descargar-y-compilar). Realiza los siguientes pasos uno a uno si quieres adaptar el script de instalación a una distribución de Linux nueva. Si todo va bien añade o adapta la lista de comandos al script de abajo y crea un "pull request" para actualizar el script de instalación de este repositorio.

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

## Bash Script para Descargar y Compilar
Un bash script combina todos los comandos de arriba en un script y en lugar de copiar y pegar los comandos en la terminal y ejecutarlos uno por uno, simplemente tienes que ejecutar un script, por ejemplo `install4ubuntu.sh`. Como quizá hayas notado, los comandos de instalación difieren para las diferentes distribuciones de Linux. El siguiente ejemplo ha sido probado en Linux Mint y combina todos los comandos de arriba en un único script para Ubuntu/Linux Mint. Para incorporar los diferentes comandos para distribuciones distintas de Linux, hay variables que definen la distribución y la versión para la cual hay que ejecutar el script. El ejemplo se centra en Ubuntu con la versión 18.04 como ejemplo. Así que el nombre sugerido para el script sería `install4ubuntu18_4.sh`. Los comandos del script son genéricos para que la instalación pueda ser modificada para funcionar con otras distribuciones de Linux.

### Instalación dependiente de la Distribución de Linux
El siguiente script puede ejecutar diferentes comandos de instalación dependiendo de la distribución de Linux. 
La variable `DISTRO` define qué comandos son ejecutados. Establece la variable dependiendo de la distribusión de Linux que estés utilizando.
* `DISTRO="Ubuntu` para Ubuntu o Linux Mint
* `DISTRO="Debian` para Debian o Raspian Linux
* `DISTRO="Fedora` para Fedora Linux
Además, si la instalación depende de la versión, entonces la variable `LINVERSION` se introduce pero actualmente no se usa. En la declaración `if` de Ubuntu hay un ejemplo de cómo se pueden ejecutar comandos de instalación dependientes de la versión.
```bash
if [ "$LINVERSION"  = "18.4" ]
then
    echo "Perform Installation Specifics for $DISTRO Version $DISTRO" 
fi  
```
La variable `LINVERSION` no se utiliza en el script siguiente pero es solo una demostración de cómo utilizar comandos de instalación dependientes de la versión.

### Adaptación del Script de Instalación
Si quieres crear un script de instalación para Debian, simplemente copia el script `install4ubuntu18_4.sh` a `install4debian10_6.sh` y modifica las variables de distribución a
```bash
#!/bin/sh
# set DISTRO either to "Ubuntu", "Debian" or "Fedora"
DISTRO="Debian"
LINVERSION="10.6"
```
Tras esto prueba la instalación en Debian y modifica los comandos para que el script de instalación funcione en Debian. Por favor comparte scripts de instalación funcionales en esta Wiki. El gestor de este repositorio puede añadir una carpeta `/install_scripts` para scripts de instalación funcionales. Crea un "pull request" para nuevos scripts de instalación o crea un "issue" con la petición, para pedir que se añada un script de instalación documentado y testado a este repositorio.

### El Script de Instalación
Copia el siguiente script de instalación a un archivo y guárdalo con el nombre `install4ubuntu18_4.sh`. Tras guardar el archivo por ejemplo en tu directorio de `Descargas`, cambia a ese directorio y ejecuta el siguiente script con `sh install4ubuntu18_4.sh`.
```bash
#!/bin/sh
# configura DISTRO como "Ubuntu", "Debian" o "Fedora"
DISTRO="Ubuntu"
LINVERSION="18.04"

# Obtén el nombre de la versión de Jamulus con "curl" y "grep"  
R=`curl -s https://api.github.com/repos/corrados/jamulus/releases/latest | grep -oP '"tag_name": "\K(.*)(?=")'` 
echo "Script de instalación de Jamulus para $DISTRO $LINVERSION"
echo "Release: $R"
INSTALLJAMULUS="no"
while true; do
    read -p "Desea instalar Jamulus en $DISTRO $LINVERSION? (y/n) " yn
    case $yn in
        [Yy]* ) 
           echo "Comienza la instalación $DISTRO $LINVERSION"
           echo "(1) Fetch Release $R from GitHub"
           wget https://github.com/corrados/jamulus/archive/$R.tar.gz 
           echo "(2) Extract Source Code for Jamulus Release $R from GitHub"
           tar -xvf $R.tar.gz
           echo "(3) Delete ${R}.tar.gz from GitHub"
           rm $R.tar.gz
           echo "(4) Update Repository"
           sudo apt-get update
           INSTALLJAMULUS="yes" 
           break;;
        [Nn]* ) 
           echo "Instalación de Jamulus cancelada en $DISTRO $LINVERSION"
           exit;;
        * ) echo "Por favor responda sí o no.";;
    esac
done

# echo "Check Variable: $INSTALLJAMULUS"
	
if [ "$INSTALLJAMULUS" = "yes" ]; then     
	echo "(5) Install Build Essentials for $DISTRO"
	
	if [ "$DISTRO"  = "Ubuntu" ]
	then  
		      echo "Instalación para $DISTRO" 
		      sudo apt-get install cmake qmake gcc g++ 
		      sudo apt-get install build-essential qt5-qmake qtdeclarative5-dev qt5-default qttools5-dev-tools libjack-jackd2-dev 
		      sudo apt-get install qjackctl
                      if [ "$LINVERSION"  = "18.4" ]
                      then
                          echo "Perform Installation Specifics for $DISTRO Version $DISTRO" 
                      fi  
	
  	elif [ "$DISTRO" = "Debian" ]
	then    
			  sudo apt-get install build-essential qtdeclarative5-dev qt5-default qttools5-dev-tools libjack-jackd2-dev 
			  sudo apt-get install qjackctl
	elif [ "$DISTRO" = "Fedora" ]
	then    
			  sudo dnf install qt5-qtdeclarative-devel jack-audio-connection-kit-dbus jack-audio-connection-kit-devel 
			  sudo dnf install qjackctl
	fi
           
	echo "(6) Compile Jamulus $R"
	echo "Change to Directory jamulus-$R" 
	cd "jamulus-$R"
	# ls
	qmake Jamulus.pro
	make clean
        make
        sudo make install
        echo "Compilation COMPLETA"
        cd ..
        echo "(6) Elimina los Archivos Fuente tras la Inatalación"
        rm -R "jamulus-$R"
           
else

	echo "Instalación cancelada""

fi

```  

## Ahora configura tu tarjeta de sonido para que funcione con Jamulus

### Configura Jack con QJackCtl
Los clientes de Jamulus necesitan [Jack](https://jackaudio.org/) para funcionar, pero hay que configurarlo primero. El método recomendado es utilizar `QjackCtl`.
* Abre la **terminal** por ej. con Crtl-Alt-T y 
* execute the command `qjackctl`. Verás la aplicación **Jack Audio Connection Kit**
* Comprueba o adapta la **configuración** en `QjackCtl` (ver configuración abajo) 
* Arranca Jack pulsando el botón de **Start**. 
(Puedes `Parar` Jack tras cerrar Jamulus)

** Configuración para Jack Audio Connection Kit**
La configuración exacta de Jack dependerá de lo que es capaz tu interfaz/tarjeta de audio.

Configura Jack en `qjackctl` en Configuración y haz lo siguiente:

1. Elige el **Interfaz** que quieres utilizar (puede haber varios en la lista)
2. Establece la **Frecuencia de Muestreo en 48000**
3. Establece los **Cuadros/Periodo en 128** y Periodos/Buffer en 2 para empezar
4. Reinicia Jack para que surta efecto la nueva configuración

### Arranca Jamulus
* Abre la terminal por ej. con Crtl-Alt-T y 
* ejecuta el comando `Jamulus` para iniciar el Cliente de Jamulus

**Comentario:** Para ejecutar Jamulus, escribe `Jamulus` (con J mayúscula) en la línea de comandos. Debería abrirse el cliente de Jamulus.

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



## Posibles mejoras para el script de instalación de Jamulus
El script puede preguntar al principio qué distribución de Linux es aplicable.
Esto se puede comprobar con el comando `lsb_release`

Con el comando `lsb_release` la terminal nos da información sobre la distribución de Linux.
Con un comando `grep` con expresión regular, la variable `DISTRO` y `LINVERSION`.
Por ejemplo, en sistemas basados en Ubuntu se nos devuelve la siguiente información:
```bash
$ lsb_release -a
No LSB modules are available.
Distributor ID: Ubuntu
Description:    Ubuntu 11.04
Release:        11.04
Codename:       natty
```

El reto es que el comando `lsb_release` debe estar disponible en el sistema de Linux. En sistemas basados en CentOS/Fedora, el comando `lsb_release` solo está disponible si están instalados los paquetes `lsb`. Por lo que la detección automatizada de la versión de Linux puede no funcionar.

Así que leer `DISTRO` y `LINVERION` con el comando `read` podría ser una mejora para la instalación dependiente de la distribución en lugar de una configuración automatizada con `lsb_release`.