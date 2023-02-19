You can setup QT creator for QT/QML development with Pinephone.

Create Kit for pinephone with path to your directories under buildroot directory as follows: 

**Sysroot**

    [buildroot_path]/output/host/aarch64-buildroot-linux-gnu/sysroot

**C compiler**

    [buildroot_path]/output/host/usr/bin/aarch64-buildroot-linux-gnu-cc

**C++ Compiler**

    [buildroot_path]/output/host/usr/bin/aarch64-buildroot-linux-gnu-c++

**qmake**

    [buildroot_path]/output/host/bin/qmake

## Debug

Enable QT Creator application debug out with following environment variables. 
Set them in Build & Run -> Run -> Environment.

    QT_ASSUME_STDERR_HAS_CONSOLE=1

Optionally:

    QML_TRACE_IMPORTS=1
    QT_DEBUG_PLUGINS=1
    QT_LOGGING_RULES="*.debug=true; qt.*.debug=false"

Your distribution might require adjusting _qtlogging.ini_

    [Rules]
    *.debug=true