## Model Preparation

NNFusion support model in pb format and ONNX format.

In case your model is not using the above format, please read the tutorial on **Model Transform**.

We will use frozen_inception3_infer_batch_1.pb for example.

## Build From Source Code

We will use docker to build NNFusion.

1. clone a copy of the repo:

   `git clone https://github.com/microsoft/nnfusion.git `

2. Install docker:

   Make sure docker is installed. We provide script to install **nvidia_docker** following below commands:

   `cd nnfusion`

   `./maint/script/install_nvidia_docker`

3. Build Container

   use `./maint/script/build_container.sh` to build docker image. 

   ##### We then use the example script `./maint/script/open_docker_for_development.sh` build a container using the imcd age.

   If error occurs when running the `open_docker_for_development.sh`, try yo use `sudo` execute the command. 

This script will not install any dependency in your native system, and it will map your repo into `/nnfusion`.

## Model Compilation

After we run the `./maint/script/open_docker_for_development.sh`，we are in the docker container.

The first thing to do is to put the model into the container. 

Our model is stored on host. In host we use `docker cp local_file_path  container_name:container_target_path` to transmit model.

We put frozen_inception3_infer_batch_1.pb in the same directory with NNFusion repo in container.

The default container name is `nnfusion_dev`.

In the container, we use cmake to  config and build.

`cd nnfusion/build && make -j`

Then we go back to the root folder, use `./nnfusion/build/sr/tools/nnfusion/nnfusion frozen_inception3_infer_batch_1.pb `

 A folder named `nnfusion_rt` is created under the ``nnfusion` directory after running the above command.

## Run Compiled Model

Running compiled model required CUDA environment.

`cd nnfusion/nnfusion_rt/codegen && cmake . && make -j`

`cd nnfusion/nnfusion_rt && ./main_test`

The output of NNFusion should be Tensors with value and model iteration times.