# Graphics Processing Unit (GPU)

https://en.wikipedia.org/wiki/Graphics_processing_unit

Where CPUs have a low number of very fast, flexible cores, GPUs have a large number of slower, far less flexible cores.

If we compare the processing abilities of 'normal' processors (CPUs) and GPUs to pipes, an _n_-core CPU is _n_ fat, flexible pipes and a GPU is a large number (hundreds or thousands) of thinner, less flexible pipes. The throughput for each CPU pipe is bigger than for each GPU pipe, but the total throughput of the GPU is much larger.

Using a GPU has constraints, though:
* The GPU's throughput can only be applied to problems which can be processed in parallel: if an output depends on a previous result, parallel pipes cannot be used;
* GPUs have their own, dedicated memory, and communication bandwidth between CPU and GPU is limited. For actual graphics cards (as opposed to specialized compute GPUs used for machine learning and crypto mining) this is not a problem, since the output is the computer monitor.

While ShadyArrays takes care of optimizing your multidimensional array computation for the first constraint, dealing with the second constraint lies with the user. The crucial take-away is:

**Keep your processing data on the GPU, i.e. in NDArrays.**

**The bottleneck lies in transferring data from CPU to GPU, so when you must load data from GPU to CPU, do it as rarely and with as small sets as possible.**