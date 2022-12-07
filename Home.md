Welcome to the simbi wiki!

# Notes on running on GREENE/HUDSON NYU cluster:
For mounting and running on NVIDIA GPUs with PySIMBI<br>
## CUDA
### Bind ROCm container to cuda/conda overlays
```bash
singularity exec --overlay /scratch/work/public/singularity/hudson/images/cuda11.1.74-ubuntu20.4.2.sqf:ro --overlay ../overlay/overlay-15GB-500K.ext3 --nv --bind /share/apps/cuda/11.1.74:/usr/local/cuda /scratch/work/public/singularity/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
```

## ROCM
### Now bind ROCm container to rocm/conda overlays
```bash
singularity exec --overlay ../overlay/overlay-15GB-500K.ext3 /scratch/work/public/singularity/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
```

## Benchmarks
### RK2 Speeds --- As of 10/24/2022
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

### RK2 Speeds -- (accounting for adaptive_dt + new AtomicMin function) --- As of 12/07/2022
```
### NVIDIA A100
2D SRHD (thermal_bomb w/ zpd=2048) -- 362 MZPS 
1D SRHD (mignone_bodo and marti_muller) -- 1.2 GZPS 

### NVIDIA V100
2D SRHD -- TBA
1D SRHD -- TBA

### NVIDIA 2070
2D SRHD -- 17 MZPS
1D SRHD -- 59 MZPS

### MI50
2D SRHD -- 50 MZPS
1D SRHD -- 364 MZPS
```
