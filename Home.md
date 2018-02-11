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

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/Fig_3.png)

The above visualization shows the first 9 traces and below we can see the description. The description shows the total number of traces, events, classes, attributes, variants and events per trace.  

# From the visualization we can see that:

- The data has been collected between 2000 and 2013, it means we have data of fourteen years.

- The first five traces covered about 90% of cases and none of them went to court. 

- We can also see that in the first nine traces about 44% of cases end with payment. 

- In the first nine traces, 53.79% cases end in non-payment. 

- 38,57% went for credit collection. 

- The question which comes in mind is what about the cases which are ended in non-payment, are these cases lost or still in progress. 

- We can see that from the visualization that the payments can also be done in instalments. 

- Penalties are also added for late payment and the important thing is after adding penalty 15% payments are quickly done.  

### Dotted Chart

Next visualization is a dotted chart in which the X-axis is Timestamp and Y-axis is event name and the colour represents the index. Below you can see that visualization. 

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/Fig_5.png)

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/Fig_4.png)

- The first thing we can notice is that the data is from 2000 to 2013.

- 
