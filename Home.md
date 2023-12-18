## Overview

The SACNAS-2023-project repository is designed to calibrate PAR data using a satellite model and depth integrated model for the Gradients 4 cruise and all cruises SeaFlow has participated in. The current scripts and notebooks can be run independently for specific processing that are described below:
* [Sensor Calibration](https://github.com/kpc02/SACNAS-2023-project/wiki/Sensor-Calibration)
* [Calculating Sun Angle](https://github.com/kpc02/SACNAS-2023-project/wiki/Calculating-Sun-Angle)
* [Depth Integrated Model](https://github.com/kpc02/SACNAS-2023-project/wiki/Depth-Integrated-Model)

To open the jupyter notebooks, it is recommended to use another virtual environment with jupyter and nb_conda_kernels installed, then choose the SACNAS_env.yml environment.

#### Instructions to create a jupyter environment:
``` 
conda env create -n jupyter jupyter
conda activate jupyter
conda install nb_conda_kernels
```