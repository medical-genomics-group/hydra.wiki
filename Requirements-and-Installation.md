This software is designed for high performance computing (HPC). For the moment the software is is only available in architectures **AVX2** and **AVX512** and is compatible with **gcc** and **intel** compilers with respectively **mvapich2** and **intel mpi** libraries, we are working to make it compatible with clang.


## Install prerequisites

In addition to the mpi library, the software has some pre-requisites to be installed:   

eigen (http://eigen.tuxfamily.org/index.php?title=Main_Page)   
boost (https://www.boost.org/)   

these can be easily installed in Linux:

```
sudo apt-get install libeigen3-dev libboost-all-dev 
```

Check modules available for your HPC cluster. 

## Clone or download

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


## Compile

You can compile by simply using make :

```
cd hydra/src
make
```

You should obtain the executable hydra in src folder. 

If there is an issue when compiling, look at the Makefile and make sure it suits your system requirements. 