This page contains instructions on how to build SSF with CMake and your native build system.

## Operating system support

* **Windows** 7/8/8.1 64 bits
* **Linux** 64 bits (Ubuntu and CentOs tested)
* **Mac OSX** 

## Requirements

The following code libraries are required for the compilation and usage of the SSF. Instructions for downloading and setup requirements, according to you operating system, can be found in follows pages: [windows](setup-windows-requirements), [linux](setup-linux-requirements) and [mac](setup-mac-requirements).

* CMake 2.8.11 or higher;

* A compiler with c++11 support:
    * **Windows:** MSVC11 (VS 2012), MSVC12 (VS 2013), MSVC14 (VS 2015) - _Not tested_;
    * **Linux** GCC 4.7 or higher, Clang 3.4 or higher;
    * **Mac** Clang 3.4 or higher;

* Boost libraries 1.47 or higher;

* OpenCV libraries 2.4 or higher;
