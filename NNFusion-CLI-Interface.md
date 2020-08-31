# NNFusion CLI Interface
## How to add a new flag

	1. Include the object into your cmake command: 
		target_link_library(your_object gflags)
	2. Include the head file "gflags/gfglas.h":
		This is included in "nnfusion_common.h", so mostly you don't have to include this mannually.
	3. DEFINE_bool(NAME, DEFUALT_VAL,"DESCRIPTION");
		Use this macro to defene a flag, this flag can be assigned value in CLI command. 
		Here are other functions can be used:
			DEFINE_int32/int64/uint64/double/string …;
	4. DECLARE_bool(NAME);
		If the flag is defined in other cpp file, you can use this to declare an exsited flag.
	5. Bool flag = FLAGS_NAME;  Remember the affix of "FLAGS_"

## How to name a new flag

(Reference: GCC Options), not forced to follow
|Categories	|affix|	Example|
|-|-|-|
|Warning	|-W|	
|Optimization	|-f	|-fkernel_tunning
|Debugging	|-g||	
|Machine-dependent	|-m||	
|Other	|…|	As your will|


## CLI Flags
### Kernels
|Name|Default|Message|
|-|-|-|
|-frocm_fixed_kernels|True|Enable Fixed kernel in ROCm codegen.|
|-frocm_candidate_kernels|True|Enable some candidate kernels in ROCm.|

### Engine
|Name|Default|Message|
|-|-|-|
|-fdefault_device|CUDA|Choose defualt device from [CUDA, CPU, ROCm] in the codegen.|

### Utility
|Name|Default|Message|
|-|-|-|
|-min_log_level|0|Logging level: 0 = DEBUG; 1 = INFO; 2 = WARNING; 3 = ERROR; 4 = FATAL.|

### Pass
|Name|Default|Message|
|-|-|-|
|-fcodegen_debug |False| Add debug functions in Codegen-ed project.|
|-fcodegen_timing|False| Add timing functions in Codegen-ed project.
|-fadd_allreduce|False|Add Allreduce operater after ApplyGradient operator.
|-fkernel_fusion_level|2|0: no fuse; 1: fuse element kernels; 2: fuse elem+broadcast+reshape; 3: split independent groups|
|-ffold_reshape_op|True|Folding Reshape operators.
|-fconst_folding_backend|""|Choose which backend will be used in Constantfolding pass. Disable when not set.
|-ftranspose_vecdot|False|Enable vectdot transpose.
|-fkernel_selection|True|Select kernel before codegen.
|-fkernel_tunning|False|Tunning and choose best kernel when do kernel selection.
|-frt_const_folding|False|Add runtime constant folding.
|-fmem_trace|False|Record and dump memory trace
|-fmem_log_path|"memory.log"|The file path of memory log.
|-fmulti_stream|False|Enable multi-stream.





