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