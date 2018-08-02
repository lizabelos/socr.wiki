# Linux
## Install GCC/G++ Version 5

```
apt install gcc-5 g++-5
```

## Install Anaconda

```
wget https://repo.anaconda.com/archive/Anaconda3-5.2.0-Linux-x86_64.sh
sh Anaconda3-5.2.0-Linux-x86_64.sh
```

## (To use SOCR with NVIDIA GPU) Cuda Installation

[Download CUDA](https://developer.nvidia.com/cuda-downloads?target_os=Linux&target_arch=x86_64)

## Clone and install SOCR

```
git clone https://github.com/belosthomas/socr.git
cd socr
```

Use to install all the necessary requirements and to compile.

```
python3 setup.py install_requirements
python3 setup.py install_externals
python3 setup.py build_ext --inplace
```