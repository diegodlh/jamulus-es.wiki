[Home](Home) \> Compiling (only for geeks)


# MacOS

## Requirements

1. Install XCode
1. Install QT as follow

```sh
brew install qt5
brew link qt5 --force
```

## Build project

### Generate XCode Project file
```sh
qmake -spec macx-xcode Jamulus.pro
```

### Print build targets and configuration in console
```sh
xcodebuild -list -project Jamulus.xcodeproj
```
will prompt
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

### Build the project

```sh
xcodebuild build
```

Will build the file and make it available in ./Release/Jamulus.app

# Linux

See hints 
* in the [INSTALL.md file](https://github.com/corrados/jamulus/blob/master/INSTALL.md#linux)
* in the [travis.yml file](https://github.com/corrados/jamulus/blob/master/.travis.yml#L4)

# Windows

See hints 
* in the [INSTALL.md file](https://github.com/corrados/jamulus/blob/master/INSTALL.md#windows)
* in the [travis.yml file](https://github.com/corrados/jamulus/blob/master/.travis.yml#L48)
