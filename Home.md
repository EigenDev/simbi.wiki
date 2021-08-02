Welcome to the simbi wiki!

Notes on running on GREENE/HUDSON NYU cluster:
```bash
singularity exec --overlay /scratch/work/public/singularity/hudson/images/cuda11.1.74-ubuntu20.4.2.sqf:ro --overlay overlay-15GB-500K.ext3 --nv --bind /share/apps/cuda/11.1.74:/usr/local/cuda /scratch/work/public/singularity/hudson/images/rocm4.2-ubuntu20.04.sif /bin/bash
```
