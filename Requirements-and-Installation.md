For the moment the software is is only available in architectures **AVX2** and **AVX512** and is compatible with **gcc** and **intel** compilers, we are working to make it compatible with clang.


### 1. Install prerequisites

The software has some pre-requisites to be installed.   

eigen (http://eigen.tuxfamily.org/index.php?title=Main_Page)   
boost (https://www.boost.org/)   

these can be easily installed in Linux:

```
sudo apt-get install libeigen3-dev libboost-all-dev 

```


### 2. Clone or download

Clone

```
git clone https://github.com/medical-genomics-group/hydra
```

or Download

```
wget https://github.com/medical-genomics-group/hydra/archive/master.zip
unzip master.zip
mv hydra-master hydra
```


### 3. Compile

There is a Makefile that can be invoked by :

```
cd hydra/src
make
```

You should obtain the executable hydra in src folder.