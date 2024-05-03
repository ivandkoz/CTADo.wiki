**Welcome to the differential-computing-TADs wiki!**


## About CTADo
CTADo aimed at providing a accurate, user-friendly approach to differential analysis of boundaries ofinteracting domains between two Hi-C datasets.

Identification four types of boundary changes based on the given TAD boundaries: 
* intensity change
* TADs merged
* TADs split
* TADs shift 

## Cloning repository
To get the tool CTADO.py clone the git repository:

```
git clone git@github.com:ivandkoz/differential-computing-TADs.git && cd differential-computing-TADs
```

## Creating enviroment
To install the conda environment:
```
conda env create --name stado -f requirments.txt
conda activate stado
```

In this environment, all the need of STADo (Python version 11) have been installed. 

CTADO script can be called it from the directory where `CTADO.py` is located. 
