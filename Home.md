Welcome to the simbi wiki!

Notes on running on GREENE/HUDSON NYU cluster:
For mounting and running on NVIDIA GPUs with PySIMBI\n
First need to export hip to cuda runtime\n
```bash
export HIP_PLATFORM=nvidia; export HIP_RUNTIME=cuda; export HIP_COMPILER=nvcc;
```
Now bind rocm container to cuda/conda overlays
```bash
singularity exec --overlay /scratch/work/public/singularity/hudson/images/cuda11.1.74-ubuntu20.4.2.sqf:ro --overlay ../overlay/overlay-15GB-500K.ext3 --nv --bind /share/apps/cuda/11.1.74:/usr/local/cuda /scratch/work/public/singularity/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
```
