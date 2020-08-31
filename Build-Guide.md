This guide is tested under Ubuntu 16.04 & 18.04, with or without Nvidia/AMD GPU installed.

Clone the repo from VSO:

	git clone https://sysdnn.visualstudio.com/NNFusion/_git/NNFusion --branch wenxh/opensource --single-branch

## In native:

1. Dependencies:

    Install dependencies by use the script (need sudo):

    `./maint/script/install_dependency.sh`

2. Use cmake to config and build:

    `mkdir build && cd build && cmake .. && make -j6`
3. Use nnfusion CLI:

    Nnfusion CLI could be installed in system by make install, or use `./build/src/tools/nnfusion/nnfusion` instead.
4. Run test:

    Please see [End to end Test](https://github.com/microsoft/nnfusion/wiki/End-to-end-Test).

## In docker:

1. Install Docker:

    Make sure the docker is installed (latest is recommanded).
    The script `./maint/script/install_nvidia_docker` is to install nvidia_docker in system if possible.
2. Build container:

    Use `./maint/script/build_containers.sh` to build image for test/dev, this script will build the image only if you have the device installed on board.

    | Name |Based image  | Device |
    |--|--|--|
    | nnfusion/ubuntu:18.04 | ubuntu:18.04 |CPU  |
    | nnfusion/cuda:10.2-cudnn7-devel-ubuntu18.04 |Nvidia/cuda:10.2-cudnn7-devel-ubuntu18.04  |CUDA 10.2  |
    | nnfusion/rocm/dev-ubuntu-18.04:3.5  | rocm/dev-ubuntu-18.04:3.5 |ROCM 3.5  |

   You can build a container use the image above and work inside your container. An example script is here: 

   `./maint/script/open_docker_for_development.sh`

   This script will not install any dependency in your native system, and it will map your repo into "/nnfusion"

3. Run test:

    Use `./maint/script/test.sh` to test the branch you working on insider containers.

    The default test.sh is to test ROCM/CUDA with some naïve tests, please see here E2E Testing Tool.

    The test will build containers:

    |Containers name  | Working dir |
    |--|--|
    |nnfusion_base_dev  | /nnfusion |
    | nnfusion_cuda_dev | /nnfusion |
    | nnfusion_rocm | /nnfusion |

    And the E2E tests will be run inside the container corresponding to its device type.






