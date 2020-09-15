# Compilación
( [en](https://github.com/corrados/jamulus/wiki/Compiling) | es )

[Inicio](Home) \> Compilación (para frikis y usuarios de Linux)


# Linux

Por favor consulta la [página de instalación del cliente](Installation-for-Linux) o estas instrucciones si deseas [compilar un servidor 'headless'](Server---Linux#ejecutar-un-servidor-headless)

# MacOS

## Requisitos

1. Instala XCode
1. Instala QT como sigue

```sh
brew install qt5
brew link qt5 --force
```

## Compila el proyecto

### Genera el archivo de Proyecto XCode
```sh
qmake -spec macx-xcode Jamulus.pro
```

### Genera los objetivos y la configuración en la consola
```sh
xcodebuild -list -project Jamulus.xcodeproj
```
esto llevará a
```
    Targets:
        Jamulus
        Qt Preprocess

    Build Configurations:
        Debug
        Release

    If no build configuration is specified and -scheme is not passed then "Release" is used.

    Schemes:
        Jamulus
```

### Compila el proyecto

```sh
xcodebuild build
```

Generará el archivo y lo hará disponible en ./Release/Jamulus.app


# Windows

Software necesario: QT, un compilador como Visual Studio, archivos de desarrollo de ASIO

- copia los archivos de desarrollo de [ASIO](https://www.steinberg.net/de/company/developer.html) al directorio jamulus/windows para que, por ejemplo, se cree el directorio jamulus/windows/ASIOSDK2/common
- abre Jamulus.pro en Qt Creator, compílalo y ejecútalo


# Notas Generales

### El indicador de compilación "headless"

Compilar con el indicador headless significa que puedes evitar instalar algunas de las dependencias bajo las siguientes circunstancias:

1. Si tienes pensado ejecutar Jamulus en Gentoo Linux, los únicos paquetes que deberías necesitar para la operación headless son qtcore, qtnetwork, y qtxml (tanto para compilar como para ejecutar el servidor).

2. Si estás ejecutando Jamulus en Ubuntu/Debian, necesitarás todas las dependencias para compilar el archivo binario, pero para ejecutar el servidor headless resultante solo deberías necesitar libqt5core5a, libqt5network5 y libqt5xml5. Esto puede ser útil para ejecutar el binario en otra máquina (un Raspberry Pi, por ejemplo).

3. Ten en cuenta que si quieres compilar un cliente con GUI en una máquina y ejecutarlo en otro (por ej. un Raspberry Pi) solo necesitas las dependencias listadas para un [servidor "headless"](Server---Linux#ejecutar-un-servidor-headless), solo que _con_ las librerías de audio de Jack.
