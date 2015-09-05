## Download Requirements

* **CMake:** [Donwload it here](http://www.cmake.org/)

* **Visual Studio:** You can download a free version of Visual Studio Express (For instance, [VS 2013](https://www.visualstudio.com/en-us/products/visual-studio-express-vs.aspx)).

* **Boost Libraries:** To simplify our life, Thomas Kent (TOM) offers in its [personal site](http://boost.teeks99.com/) the latests versions of boost libraries compiled for VS 2010, 2012 and 2013. So, you can [download](http://boost.teeks99.com/) the correct version according to your build system.  
After download, extract the boost libraries to a local directory. For Instance, `C:/local/boost_1_58_0`.  
Also, the Boost libraries can be builded from source code ([Informations](http://www.boost.org/doc/libs/1_58_0/more/getting_started/windows.html)).

* **OpenCV:** Its build binaries is [available to download](http://opencv.org/downloads.html) (VS 2012 and VS2013). Similar to boost, choose a build you want to download and unpack the self-extracting archive to a local directory. For Instance, `C:/local/opencv`.

## Setup Requirements

#### Enviroment Variables

First we have to set environment variables to make our work easier. This will hold the build directory of our Boost and OpenCV library that will be searched by CMake.  If you do not set the environment variables, you must specify the directories manually.  
Start up a command window (requires admin rights) and enter:

```
setx -m BOOST_ROOT C:\local\boost_1_58_0  
setx -m BOOST_INCLUDEDIR %BOOST_ROOT%  
setx -m BOOST_LIBRARYDIR %BOOST_ROOT%\lib64-msvc-12.0
setx -m setx -m OPENCV_DIR C:\local\opencv\build\x64\vc12
```
> For this example we are considering that you have extracted Boost and OpenCV to `C:\local\boost_1_58_0` and `C:\local\opencv` local directories, respectively.

> There is an easy tool for edit environment variables: [Rapid Environment Editor](http://www.rapidee.com/en/about), which claims full support for all major OS versions, including 64-bit.

#### Edit System Path

Now you need to add the bin folders path to the systems path. That is because you will use the Boost and OpenCV library in the form of _“Dynamic-link libraries”_ (also known as DLL). Inside these are stored all the algorithms and information the libraries contains. The operating system will load them only on demand, during runtime. However, to do this he needs to know where they are. The systems PATH contains a list of folders where DLL's can be found. Add the libraries path to this and the OS will know where to look if he ever needs the Boost and OpenCV binaries. Otherwise, you will need to copy the used DLL's right beside the applications executable file (exe) for the OS to find it, which is highly unpleasant if you work on many projects.  

1. Select Computer from the Start menu;
2. Choose System Properties from the context menu;
3. Click Advanced system settings > Advanced tab;
4. Click on Environment Variables, under System Variables, find PATH, and click on it.
5. In the Edit windows, modify PATH by adding the location of the class to the value for PATH. In order to add an entry to your path, you need to precede the folder name with a semi-colon. So, you have to add the following to the end of the Variable value field: `;%BOOST_LIBRARYDIR%;%OPENCV_DIR%\bin`;
6. Restart the computer for the changes to take effect.

> Here you can also use the [Rapid Environment Editor](http://www.rapidee.com/en/about).

***

#### References
* https://java.com/en/download/help/path.xml
* http://docs.opencv.org/doc/tutorials/introduction/windows_install/windows_install.html