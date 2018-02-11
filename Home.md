# Analysis of Road Traffic Fine Management Process using Prom Lite

# Introduction

- This is a short analysis exploratory analysis of the event log of a Road Traffic Fine Management Process using Prom Lite.  

- The data consist of an event log, recording the processing of road traffic fines. 

- The task of this analysis is to deduct all the related information from the data in the event log.

# Data Acquisition

- The data is already in a proper format and ready to use in Prom Lite. 

- There is no need to prepare the data before the analysis. 

# Dataset

- First, we have to import our data into Prom Lite by simply using the import function.

- The data which we have imported is in CSV format, so first we have to convert that CSV format to XES format. 

- Pom Lite supports importing data files which adhere to the XES standard. 

- We can simply use a plugin (Convert CSV to XES) which converts CSV to XES. After converting we will get XES event log summary.

# Data Exploration

### Event log visualization

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/Figure_1.png "Description goes here")

- In the above visualization, we can see that there are 150370 cases. These cases are the total number of fines which are processed.  

- There are total 561470 events, where 2 is the minimum and 20 is the maximum events processed per case. 

- We have 11 event classes in our dataset and there is only 1 type of event. 

- There are between 2 and 10 different event classes per case.

We can also go to the summary option on the left-hand side of the visualisation panel and check the summary of the dataset. 

### Summary of Event Log

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/summary.png)

In the above image, we can see that detailed summary of the dataset such as how many fines are created, how many payments are done, how many penalties are added and how many have appealed to judge etc. 

# Data Analysis using Visualisation

let's do some data analysis using some visualization in Prom Lite. let's see what we will find from visualizing the dataset.

Let's go step by step in the list of visualization in Prom Lite and see what we will find. So, the first in the list is "explore event log (trace variant) visualization". Below you can see the visualization. 

### Explore Event Log (trace variant) Visualization

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/Figure_3.png)





