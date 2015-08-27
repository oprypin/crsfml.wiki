Linux
-----

[Build SFML and CSFML on Linux](http://blaxpirit.com/blog/12/build-sfml-and-csfml-on-linux.html)

If you don't want to install the libraries globally, you will need the following script `run.sh` to run your project.

```bash
#!/bin/bash

SFML_LIB=$(realpath "path/to/SFML/lib")
CSFML_LIB=$(realpath "path/to/CSFML/lib")

F=${1%.*}

LD_LIBRARY_PATH="$SFML_LIB:$CSFML_LIB" crystal build --link-flags "-L$SFML_LIB -L$CSFML_LIB" $F.cr &&
LD_LIBRARY_PATH="$SFML_LIB:$CSFML_LIB" ./$F
```

Use it like: `./run.sh program.cr`

Mac OSX
-------

The easiest way to install CSFML on Mac OSX is through [Homebrew](http://brew.sh/) package manager:

```bash
# make sure brew is up to date
brew update

# install CSFML
brew install csfml
```

If you don't want to use Homebrew, you can download the sources and compile by yourself, but you must have `wget` and `cmake` installed:

```bash
# installing SFML
wget -c http://www.sfml-dev.org/files/SFML-2.3-sources.zip
unzip SFML-2.3-sources.zip
cd SFML-2.3
cmake .
make install

# installing CSFML
wget -c https://github.com/SFML/CSFML/archive/2.3.tar.gz
tar -zxvf CSFML-2.3.tar.gz
cd CSFML-2.3
cmake . -DCMAKE_MODULE_PATH=/usr/share/SFML/cmake/Modules/
make install
```