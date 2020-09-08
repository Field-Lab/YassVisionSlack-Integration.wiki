## Hierarchy of output 

The output files will be relocated from local disk to the server at the end of each run, to the appropriate `Experiment-date-piece` directory. The subdirectories and files will be organized in a hierarchy with Vision-only sorted & analyzed files stored a directory level above Yass sorted  Vision analyzed files.  

### Yass files 
The files generated from yass+vision analysis will be stored inside the `Yass` directory under `Experiment-date-piece` directory. 
Within the Yass directory, there will be individual subdirectories such as `data000`, `data001`, and a log file. The individual subdirectories will contain the necessary files **.ei, .globals, .movie, .neurons, .params, .sta** (for white noise data), or **.ei, .globals, .neurons, .params** (for non-white noise data), that you can use to load into Matlab. The subdirectories `data000`, `data001`, will also contain an `input` and an `output` directory, containing files associated with Yass sorting such as binary data, geometry of array, neural nets. You can ignore these files for most part. 

### Vision-only files (not necessary to generate but you can if you want to compare Yass vs Vision results)
These files, generated from Vision-only analysis (for ex. from `vision-auto-sta` on the raw data), will reside in the corresponding data directories `data000`, `data001`, .... This can be used to compare results from Vision-only analysis and Yass+Vision analysis. 

### Log file 
The log file will contain all terminal outputs as well as your input command that initiated yass run. The file name describes the experiment date, and date and time of the analysis. For ex. 

![Log](https://github.com/Field-Lab/YassVisionSlack-Integration/blob/master/images/log_file.png)


### Example hierarchy:

* 2050-01-01-0
   * data000    (Vision sorted+analyzed analyzed files)
   * data001    (Vision sorted+analyzed analyzed files)
   * .
   * .
   * Yass 
        * data000 (Yass sorted + Vision analyzed files)
          * .ei
          * .sta
          * .params
          * .globals
          * .
          * .
          * input  (Yass metadata)
          * output  (Yass metadata)
        * data001 (Yass sorted + Vision analyzed files)
          * .ei
          * .params
          * .globals
          * .
          * .
          * input  (Yass metadata)
          * output  (Yass metadata)
        * log_file
