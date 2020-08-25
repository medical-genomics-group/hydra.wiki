# Install prerequisites

The software has some pre-requisites to be installed.

eigen (http://eigen.tuxfamily.org/index.php?title=Main_Page)
boost (https://www.boost.org/)
cmake (https://cmake.org/)

these can be easily installed in Linux:

sudo apt-get install libeigen3-dev libboost-all-dev cmake 

# Clone or download

Clone

git clone https://github.com/https://github.com/medical-genomics-group/hydra.git
or Download

wget https://github.com/https://github.com/medical-genomics-group/hydra/archive/master.zip
unzip master.zip
mv hydra-master hydra

# Compile

## Using cmake
You can compile by using CMake, create a directory (i.e build in the same directory as hydra):

cd build
cmake  -DCMAKE_BUILD_TYPE=Release ../hydra
make
You should obtain the executable hydra in src folder.

### Using make

There is a Makefile in ./src/, that can be invoked by
cd ./src
make

*For the moment hydra is only available in architectures AVX2 and AVX512*