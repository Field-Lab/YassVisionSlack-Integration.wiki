## Tracking progress of submitted jobs

### Yass run
You can track progress of submitted jobs in the **`computers`** slack channel. 

Each job is defined by `Run` and `Step`. 
`Run` refers to the n'th data set of the total number of data sets on which Yass and Vision will run. 
`Step` refers to the n'th step of the 4 steps comprising each Run. 

For serial runs, 2/4 means 2nd of the 4 data sets is currently running. 
The calculations performed in each of the 4 steps for a particular run, will be piped both in terminal and in the slack channel. 
The status of a job can will be shown under the tab `Status`.  

![Running](https://github.com/Field-Lab/YassVisionSlack-Integration/blob/master/images/message3.png)

### Vision run
After completion of Yass sorting, relevant files will be relocated under the corresponding Experiment Date in server (read the section on [Output](https://github.com/Field-Lab/YassVisionSlack-Integration/wiki/Usage%3A-Output) for more details). These include **.ei **
Immediately following file relocation, the script will spawn a new terminal and start Vision analysis to generate the relevant Vision files. 
Initiation of Vision analysis will send a notification to the slack channel, for ex.

![Vision_init](https://github.com/Field-Lab/YassVisionSlack-Integration/blob/master/images/vision_init.png)

Termination of Vision analysis will send a notification the slack channel, for ex. 

![Vision_end](https://github.com/Field-Lab/YassVisionSlack-Integration/blob/master/images/vision_end.png)

The Vision files will be located in the respective directories in server. 


### Which machine?
You can identify the machine running the analysis by the icon of the App, and color of vertical line encapsulating the block field. 
For ex. 

![Message2](https://github.com/Field-Lab/YassVisionSlack-Integration/blob/master/images/message2.png)

 
### Time 

The time-stamp corresponding to completion of each analysis step will be sent to the slack channel as the footer of the notification message (see above). This can be used to estimate how much time it took to complete each step and the whole run. 
