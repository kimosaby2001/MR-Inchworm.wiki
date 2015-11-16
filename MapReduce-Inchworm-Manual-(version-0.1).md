
## 1. Installation
### 1.1 MapReduce-MPI C++ Library

The MapReduce-Inchworm is the implementation of Inchworm within MapReduce-MPI C++ Library (http://mapreduce.sandia.gov/). You must download and install the library on your system from http://www.sandia.gov/~sjplimp/download.html. Note that the instruction on the installation of MapReduce-M:PI C++ Library can be found on its website.
 
### 1.3 Getting the code

The recommended installation process for MapReduce-Inchworm is _git_ (_www.git.org_). After installing _git_, go into the directory of your choice and simply type:

**git clone https://github.com/kimosaby2001/MR-Inchworm**

This will create a directory, _MR-Inchworm/_

### 1.3 Compiling the code

Before compiling the MapReduce-Inchworm code, you have to modify one of Makefiles to locate the include directory and library file for MapReduce-MPI C++ library. The location of the Makefile is located at **MR_Inchworm/Makefile.mpicc**.

You must put your include directory and library file into the first two lines in the makefile as follows,

**INC_DIR = Your_INCLUDE_DIR/**

**MR_LIB = Your_MapReduceLIB_DIR/libmrmpi_XXXX.a**

After the modification of Makefile, enter the MapReduce-Inchworm directory and type:

**make**

## 2. Running MapReduce-Inchworm
