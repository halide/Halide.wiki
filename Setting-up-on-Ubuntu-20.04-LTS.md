This is a short guide to installing the necessary packages to fully build and package Halide on your local computer. These instructions have also been tested on the WSL Ubuntu 20.04 LTS app, available from the Microsoft Store.

These instructions also assume a fresh install.

## Necessary packages

First, update your system.

```console
dev@ubuntu:~$ sudo apt update
dev@ubuntu:~$ sudo apt upgrade
```

Then, install Halide's necessary build tools and dependencies.

```console
dev@ubuntu:~$ sudo apt install build-essential git ninja-build \
                               clang-tools lld llvm-dev libclang-dev \
                               libpng-dev libjpeg-dev libgl-dev \
                               python3-dev python3-numpy python3-scipy python3-imageio \
                               libopenblas-dev libeigen3-dev libatlas-base-dev
```

Next, you will need the [latest version of CMake](https://apt.kitware.com/):

```console
dev@ubuntu:~$ wget -O - https://apt.kitware.com/keys/kitware-archive-latest.asc 2>/dev/null |\
              gpg --dearmor - | sudo tee /etc/apt/trusted.gpg.d/kitware.gpg >/dev/null
dev@ubuntu:~$ sudo apt-add-repository 'deb https://apt.kitware.com/ubuntu/ focal main'
dev@ubuntu:~$ sudo apt install cmake kitware-archive-keyring
dev@ubuntu:~$ sudo rm /etc/apt/trusted.gpg.d/kitware.gpg
```

Alternatively, you can install CMake via the Snap store:

```console
dev@ubuntu:~$ snap install cmake
```

Be sure to also install the any GPU drivers for your system (either Nvidia or AMD).

## Get Halide & run the build

This is mostly copied from the README, so check there first if these instructions have gone stale.

```console
dev@ubuntu:~$ git clone https://github.com/halide/Halide.git
dev@ubuntu:~$ mkdir Halide-build
dev@ubuntu:~$ cd Halide-build
dev@ubuntu:~/Halide-build$ cmake -G Ninja -DCMAKE_BUILD_TYPE=Release ../Halide
dev@ubuntu:~/Halide-build$ cmake --build .
dev@ubuntu:~/Halide-build$ ctest -j $(nproc)
```