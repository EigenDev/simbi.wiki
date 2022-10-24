Welcome to the simbi wiki!

Notes on running on GREENE/HUDSON NYU cluster:
For mounting and running on NVIDIA GPUs with PySIMBI\n
# CUDA
### Now bind rocm container to cuda/conda overlays
```bash
singularity exec --overlay /scratch/work/public/singularity/hudson/images/cuda11.1.74-ubuntu20.4.2.sqf:ro --overlay ../overlay/overlay-15GB-500K.ext3 --nv --bind /share/apps/cuda/11.1.74:/usr/local/cuda /scratch/work/public/singularity/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
```

### Export hip to cuda runtime\n
```bash
export HIP_PLATFORM=nvidia; export HIP_RUNTIME=cuda; export HIP_COMPILER=nvcc;
```

# ROCM
### Now bind rocm container to rocm/conda overlays
```bash
singularity exec --overlay ../overlay/overlay-15GB-500K.ext3 /scratch/work/public/singularity/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
```
### Export hip to rocm runtime\n
```bash
export HIP_PLATFORM=amd; export HIP_RUNTIME=rocm; export HIP_COMPILER=hipcc;
```

# Speeds (As of 10/24/2022)
```
### NVIDIA A100
2D SRHD -- 500 MZPS 
1D SRHD -- 1.5 - 1.9 GZPS

### NVIDIA V100
2D SRHD -- 300 MZPS
1D SRHD -- 1.1 - 1.4 GZPS

### NVIDIA 3060
2D SRHD -- 15 MZPS
1D SRHD -- 47 - 52 MZPS

### MI50
2D SRHD -- 60 MZPS
1D SRHD -- 300 MZPS
```

