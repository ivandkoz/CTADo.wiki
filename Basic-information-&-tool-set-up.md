**Welcome to the differential-computing-TADs wiki!**



CTADo aimed at providing a accurate, user-friendly approach to differential analysis of boundaries ofinteracting domains between two Hi-C datasets.

Identification four types of boundary changes based on the given TAD boundaries: 
* intensity change
* TADs merged
* TADs split
* TADs shift 

To get the tool CTADO.py clone the git repository:

```
git clone git@github.com:ivandkoz/differential-computing-TADs.git && cd differential-computing-TADs
```

**тут место для использования requirments.txt, мб исправить**
To install the conda environment:
```
conda env create --name stado -f requirments.txt
conda activate stado
```

In this environment, all the need of STADo (Python3 version 11) have been installed. 

CTADO script can be called it from the directory where `CTADO.py` is located. 
