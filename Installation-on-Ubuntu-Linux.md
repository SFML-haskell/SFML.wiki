Detailed instructions on building SFML on Ubuntu can be found [here][0]. We nevertheless replicate them here for completeness.

### Pre-installation

Run the almighty apt-get command to get SFML's dependencies rolling:

```
sudo apt-get install libpthread-stubs0-dev libgl1-mesa-dev libx11-dev libxrandr-dev libfreetype6-dev libglew1.5-dev libjpeg8-dev libsndfile1-dev libopenal-dev
```

### Building SFML

```
git clone https://github.com/LaurentGomila/SFML.git
cd SFML
cmake .
make
```

Now place the include files libraries where the C compiler can find them. One can go about this in several different ways, including:

a. System-wide installation

```
sudo make install
```

b. Copy the include files to some directory such as $HOME/include, and set the C_INCLUDE_PATH and CPLUS_INCLUDE_PATH env variables appropriately. Then

b1. Copy the libraries to some directory such as $HOME/lib, and set the LD_LIBRARY_PATH and LIBRARY_PATH env variables appropriately.

b2. Add the path to the library files to /etc/ld.so.conf and then run

```
sudo ldconfig
```

### Building CSFML

```
git clone https://github.com/LaurentGomila/CSFML.git
cd CSFML
mkdir cmake
cp -r /path/to/SFML/cmake/Modules cmake
cmake . -DSFML_INCLUDE_DIR=/path/to/SFML/include -DSFML_ROOT=/path/to/SFML
make
```

Now copy the CSFML libraries where the C compiler can find them as you did for the SFML ones.

### Building HSSFML

Clone the git repository

```
git clone https://github.com/jeannekamikaze/SFML.git HSSFML
cd HSSFML
```

and then run

```
cabal install
```

or

```
cabal install --extra-lib-dirs=/path/to/CSFML/lib --extra-include-dirs=/path/to/CSFML/lib
```

if you managed to compile CSFML without configuring any paths.

### Building HSSFML Demos

Inside the HSSFML directory, simply run

```
cd demos
cabal configure
cabal build
```

[0]: http://sfmlcoder.wordpress.com/2011/08/16/building-sfml-2-0-with-make-for-gcc/