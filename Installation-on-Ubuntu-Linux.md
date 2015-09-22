### Pre-installation

Run the almighty apt-get command to get SFML's dependencies rolling:

```
sudo apt-get install libpthread-stubs0-dev libgl1-mesa-dev libx11-dev libxrandr-dev libfreetype6-dev libglew1.5-dev libjpeg8-dev libsndfile1-dev libopenal-dev
```

### Download CSFML and SFML

- Download latest pre-compiled SFML from [http://www.sfml-dev.org/download/sfml/2.3.2/](http://www.sfml-dev.org/download/sfml/2.3.2/)
- Download latest pre-compiled CSFML from [http://www.sfml-dev.org/download/csfml/](http://www.sfml-dev.org/download/csfml/)

### Building HSSFML

```
git clone https://github.com/SFML-haskell/SFML.git
cd SFML
cabal install --extra-include-dirs=/path/to/CSFML/include --extra-lib-dirs=/path/to/CSFML-AND-SFML-libs
```

### Building HSSFML Demos

```
cd SFML/demos
cabal install
```
