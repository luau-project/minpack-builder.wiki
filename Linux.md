# Usage on Linux

For this tutorial, we are going to use Debian 12 stable in a terminal-only fashion, compiling the library with GFortran provided the by package manager.

## Table of Contents

* [Requirements](#requirements)
* [Build and Install minpack](#build-and-install-minpack)

## Requirements

1. Have the skills needed to translate the commands contained here for non-Debian distributions, if it applies;
2. Terminal opened;
3. Internet connection;
4. Tools:
   * gfortran;
   * git;
   * make;
   * cmake (>= 3.17).
> [!TIP]
> 
> Install them all at once running the following command in the terminal:
> ```bash
> sudo apt install -f -y gfortran git make cmake
> ```

5. Check that everything went fine. You should have all these tools installed, and the following commands should suceed:
    ```bash
    gfortran --version
    git --version
    make --version
    cmake --version
    ```
    The result on terminal should be more or less like this:

    ![Screenshot from 2024-05-03 15-06-07](https://github.com/luau-project/minpack-builder/assets/18295115/701c8d97-a2d6-4f6b-a464-0dc8c6ae2328)

## Build and Install minpack

1. Change directory to ```/tmp``` and create a working directory named ```working_dir```
    ```bash
    cd /tmp
    mkdir working_dir
    cd working_dir
    ```
2. Set shell variables for the build and install directory
    ```bash
    BUILD_DIR=$PWD/build
    INSTALL_DIR=$PWD/local-install
    ```
> [!NOTE]
> 
> We are going for a local installation at ```/tmp/local-install```, building the package at ```/tmp/build```.

3. Clone minpack-builder by running ```git clone https://github.com/luau-project/minpack-builder```

    ![Screenshot from 2024-05-03 15-34-52](https://github.com/luau-project/minpack-builder/assets/18295115/0a24bfac-b4df-48cb-932b-8ff1cfe01bfe)

4. By default, minpack-builder downloads (optional param ```USE_DOWNLOAD=ON```) minpack source code to the same directory of minpack-builder (optional param ```DOWNLOAD_DIR```)

    ```
    ```