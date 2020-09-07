## Hierarchy of output directories

### Yass and Vision outputs

All output files from Yass and subsequent Vision runs will be located in a directory called **`Yass`** under the `Experiment-date-piece` (for ex. `2050-01-01-0`) directory. 

The **`Yass`** directory will contain all the relevant vision files: **.ei, .globals, .movie, .neurons, .params, .sta** (for white noise data) and **.ei, .globals, .neurons, .params** (for non-white noise data). 

Within the **`Yass`** directory, there will be an **`Input`** and an **`Output`** directory. These directories will contain files storing metadata associated with Yass runs, such as converted binary data, array geometry, and neural networks. 

If you want to run Vision sorting and compare results to Yass, you can direct the "Vision only" analyzed files to `Experiment-date-piece` directory. **So Vision only analyzed files will take precedence over Yass+Vision analyzed files.**

For ex. 

* 2050-01-01-0
   * data000  > Containing Vision-only analyzed files
   * data001  > Containing Vision-only analyzed files
   * Yass
        * data000 
             * .sta
             * .ei 
             * .params
             * .neurons
             * .
             * .
             * input  > (Containing Yass metadata)
             * output > (Containing Yass metadata)
        * data001 
             * .ei
             * .params 
             * .neurons
             * .
             * . 
             * input  > (Containing Yass metadata)
             * output  > (Containing Yass metadata)

### Log file 

The `Experiment-date-piece` directory will contain a log file storing all outputs from the terminal including the input syntax. 
The name of the file will annotate the Date of experiment, data sets analysis, and date and time of analysis. 
For ex. 

![Log](https://github.com/Field-Lab/YassVisionSlack-Integration/blob/master/images/log_file.png)

