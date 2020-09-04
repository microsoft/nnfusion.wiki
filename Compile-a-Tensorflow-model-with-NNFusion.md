## Compile a Tensorflow model
Tested: WSL on Windows 10

### Build from source code
Please refer [Build Guide](https://github.com/microsoft/nnfusion/wiki/Build-Guide).

###  Download an example frozen_graph
We will use [Inception V3](https://microsoftapc-my.sharepoint.com/:u:/g/personal/wenxh_microsoft_com/EdO3tU3n02JCkNwUMFwBgSABTD0FJ-hYrTX8987844OEpg?e=DsXDVw) for example.

```python
!ls frozen_inception3_infer_batch_1.pb
```

### Compile model with NNFusion


```python
!./NNFusion/build/src/tools/nnfusion/nnfusion frozen_inception3_infer_batch_1.pb
!ls nnfusion_rt/cuda_codegen
```

In case you are using GPU by default we don't support(sm60 and sm61 by default), please add the right "gencode" into CUDA_NVCC_FLAGS inside nnfusin_rt/cuda_codegen/CMakeLists.txt, eg: "-gencode arch=compute_37,code=sm_37" for K80.

We compile source code default by CUDA10, which is located at "nnfusion_rt/cuda_codegen" within same folder of this notebook.

## Build and run compiled model
This *required* CUDA environment in native system.


```python
!cd nnfusion_rt/cuda_codegen && cmake . && make -j
!cd nnfusion_rt/cuda_codegen && ./main_test
```

Thre output that main_test gives should be Tensors with value:
"-0.000079 -0.000875 -0.000871 -0.000491 0.000316 -0.000246 0.000187 0.000502 -0.000710 -0.000311  .. (size = 1001, ends with -0.000542);"
