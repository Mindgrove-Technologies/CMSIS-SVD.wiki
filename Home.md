# Welcome to the CMSIS-SVD Parser wiki!

## Installation

1. Clone this repository, and install using the following command.
```bash
cd CMSIS-SVD
git submodule update --init --recursive
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Debug ..
cmake --build .. --config Debug -j$(nproc)
```

2. Now, move the executable to the bin directory.
```bash
sudo mv ./tools/svdconv/SVDConv/linux-amd64/Debug/svdconv /usr/bin/.
```
## Usage

1. Pass the below command from the `secure-iot-soc` repository to check for errors in the SVD file.
```bash
svdconv Secure_IoT.svd --generate=header --fields=struct --strict -v -o svd_out/ --create-folder
```