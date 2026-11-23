
# Recommended installation
It is good practice to use virtual environments in order to keep the configuration and dependencies of each project separate.

We recommend using Conda (or a similar tool such as UV), which handles the creating and managing of virtual environments for you.

## Conda Guide
### Install
- Download anaconda: https://www.anaconda.com/download  
- Install anaconda by following the instructions
- Open a terminal on linux or use the anaconda powershell prompt on windows  
- Execute the following commands:  

```
conda create -n RCL_RL python=3.10 pip
conda activate RCL_RL
pip install -r requirements.txt
```

Alternatively you can open the Anaconda Navigator, create an environment called RCL_RL with python 3.10 and install the packages listed in requirements.txt one by one.

### Usage

- Open the Anaconda Navigator, select the newly created RCL_RL environment and launch jupyter-notebook

OR

- Open a terminal on linux or the anaconda powershell prompt on windows  
- Type in the following instructions:  

```
conda activate RCL_RL
jupyter-notebook
```
- Load the assignments
