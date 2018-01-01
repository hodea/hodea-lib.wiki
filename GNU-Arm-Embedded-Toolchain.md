# gcc-arm-none-eabi

## Host

We currently use the gcc-arm-none-eabi compiler toolchain on a x86_64 host
with Ubuntu 16.04.3 LTS.

## Where to get the compiler

The compiler toolchain can be downloaded from
[arm Developer](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)

## Newlib-nano, libstdc++ and exceptions

The test framework used within the
[hodea-lib-testing](https://github.com/hodea/hodea-lib-testing)
repository relies on exception handling. Unfortunately, libstdc++ built
along with newlib-nano have exception handling disabled. See also
[Exception handling and Newlib-nano](https://answers.launchpad.net/gcc-arm-embedded/+question/230716).

The problem reveals very lately. Code using throw and catch compiles, but
the exception is not processed at runtime.

The following code compiles, but the program will terminate without
executing the printf() statement in the catch block.

```cpp
int main(void)
{
    try {
        throw 1;
    }
    catch (...) {
        printf("caught");
    }
}
``` 
One solution is to use the standard newlib instead of newlib-nano. But
this blows up the footprint and is no option for  deeply embedded systems
with strongly limited resources.

We decided to recompile the compiler toolchain, with exceptions enabled for
libstdc++.

### Recompile toolchain with exceptions enabled for libstdc++

1. Download the source from
[arm Developer](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads)
2. Remove -fno-exceptions from Task III-5 (gcc-size-libstdcxx) within
   build-toolchain.sh
3. Follow the instructions in How-to-build-toolchain.pdf shipped with the
   source code to rebuild the toolchain.
   - Note: Take special on the install dependencies, otherwise the build
     will fail with strange error messages after compiling for hours.

### Note for Windows users

The build under Ubuntu uses mingw as cross compiler to build packages for
Windows. Thus, consider to install Ubuntu in a virtual machine if you need
to rebuild the toolchain for Windows. You may also consider to start with a
VirtualBox or VMWare Linux image from [OSBoxes](http://www.osboxes.org/)
for this purpose.
