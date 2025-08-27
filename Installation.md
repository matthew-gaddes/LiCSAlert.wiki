LiCSAlert was developed using Spyder and the IPython console on a Linux machine.  It should work on any platform with Python available, but the interactive figures were tailored for use with Spyder and may be buggy when used with different IDEs.  

It includes a .yml to create a compatible conda environment (including only the Spyder kernels, as it assumes stand-alone [version 6 onwards] Sypder)


```bash
conda env create -n licsalert -f LiCSAlert.yml
```

LiCSAlert_examples.py provides an example of how to use LiCSAlert.  

