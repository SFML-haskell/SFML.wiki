The following instructions describe how to build HSSFML on Windows.

To be explicit I'll be using my own paths in the instructions; you should replace these with your own. These are the following:

* ***C:\Program Files (x86)\Microsoft Visual Studio 11.0\Common7\IDE*** devenv.exe location
* ***C:\Users\jeanne\lib*** Where I'll be placing library files
* ***C:\Users\jeanne\sdk\CSFML*** CSFML repo clone
* ***C:\Users\jeanne\sdk\SFML*** SFML repo clone
* ***C:\Users\jeanne\sdk\HSSFML*** HSSFML repo clone

### Pre-installation

##### CMake

Install [cmake][0] and make sure that it is installed to your path.

##### Visual Studio

Install Visual Studio. I am personally running the 2012 Professional edition although other versions should work as well. If you don't have access to a paid version of Visual Studio then the [express edition][1] should do fine.

##### Paths

Add the location of **devenv.exe** (in my case, *C:\Program Files (x86)\Microsoft Visual Studio 11.0\Common7\IDE*) to the **PATH** env variable.

Add your equivalent of *C:\Users\jeanne\lib* to the **PATH** env variable. This is where we'll be placing all of the libraries so that the compiler can find them.

### Building SFML

**git clone** *https://github.com/LaurentGomila/SFML.git* into *C:\Users\jeanne\sdk\SFML*.

Open up a terminal and run

```
cmake-gui .
```

Hit **Configure**, Build for Visual Studio.

Set **BUILD_SHARED_LIBS** unchecked to build static libraries.

Hit **Configure**, then **Generate**, and close cmake-gui.

On the terminal, run

```
devenv SFML.sln /Build Release
```

Copy files in *C:\Users\jeanne\sdk\SFML\lib\Release* to *C:\Users\jeanne\lib*.

Copy DLLs in "C:\Users\jeanne\sdk\SFML\extlibs\bin\x86" to "C:\Users\jeanne\lib" (or extlibs\bin\x64 if you're building for 64-bit systems).

### Building CSFML

**git clone** *https://github.com/LaurentGomila/CSFML.git* into *C:\Users\jeanne\sdk\CSFML*.

Copy *C:\Users\jeanne\sdk\SFML\cmake\Modules* to *C:\Users\jeanne\sdk\CSFML\cmake* (create the *cmake* directory if necessary).

Open up a terminal and run

```
cmake-gui .
```

Hit **Configure**, Build for Visual Studio.

Hit **Generate** and close cmake-gui.

On the terminal, run

```
devenv CSFML.sln /Build Release
```

Copy files in *C:\Users\jeanne\sdk\SFML\lib\Release* to *C:\Users\jeanne\lib*.

### Building HSSFML

**git clone** *https://github.com/jeannekamikaze/SFML.git* into *C:\Users\jeanne\sdk\HSSFML*.

Run the following command using your own paths:

```
cabal install --extra-lib-dirs=C:\Users\jeanne\lib --extra-include-dirs=C:\Users\jeanne\sdk\CSFML\include
```

### Building HSSFML Demos

Inside the HSSFML directory, simply run

```
cd demos
cabal configure
cabal build
```

[0]: http://cmake.org
[1]: http://www.microsoft.com/visualstudio/eng/products/visual-studio-express-products