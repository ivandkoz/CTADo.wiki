For example usage of STADo we donwloaded data:
1. [4DNFIL6BHWZL](https://data.4dnucleome.org/files-processed/4DNFIL6BHWZL/)
2. [4DNFIHXCPUAP](https://data.4dnucleome.org/files-processed/4DNFIHXCPUAP/)

As long as the files are too big to be uploaded to GitHub, you will need to download them separately. To follow the example code, save the data in folder `data/`.

**Note:**

* CTADo supports input Hi-C data in .cool and .mcool format.
* You have to chose resolution, window, flank and get binsize yourself. For this example we provided them: `resolution = 100000`, `window = 400000`, `binsize = 100000`, `flank = 200000`
 

# Normalization & Downsampling the data

```
cooler info data/4DNFIL6BHWZL.mcool::resolutions/100000
cooler info data/4DNFIHXCPUAP.mcool::resolutions/100000
```
Based on information in "sum" column, select the lowest one - 103022826. 

Then perform downsampling:

```
cooltools random-sample data/4DNFIL6BHWZL_rs.mcool::resolutions/100000 data/4DNFIL6BHWZL_rs.mcool-c 103022826
cooltools random-sample data/4DNFIHXCPUAP_rs.mcool::resolutions/100000 data/4DNFIHXCPUAP_rs.mcool -c 103022826
```

And balancing the data:
```
cooler balance data/4DNFIL6BHWZL_rs.mcool::resolutions/100000
cooler balance data/4DNFIHXCPUAP_rs.mcool::resolutions/100000
```

Next step is to create cooler insulation table:

```

```


