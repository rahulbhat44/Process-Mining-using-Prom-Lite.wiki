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

### Event log visualization: Fig 1

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/Figure_1.png "Description goes here")

- In the above visualization, we can see that there are 150370 cases. These cases are the total number of fines which are processed.  

- There are total 561470 events, where 2 is the minimum and 20 is the maximum events processed per case. 

- We have 11 event classes in our dataset and there is only 1 type of event. 

- There are between 2 and 10 different event classes per case.

We can also go to the summary option on the left-hand side of the visualisation panel and check the summary of the dataset. 

### Summary of Event Log: Fig 2

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/summary.png)

In the above image, we can see that detailed summary of the dataset such as how many fines are created, how many payments are done, how many penalties are added and how many have appealed to judge etc. 

# Data Analysis using Visualisation

let's do some data analysis using some visualization in Prom Lite. let's see what we will find from visualizing the dataset.

Let's go step by step in the list of visualization in Prom Lite and see what we will find. So, the first in the list is "explore event log (trace variant) visualization". Below you can see the visualization. 

### Explore Event Log (trace variant) Visualization: Fig 3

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

### Dotted Chart - Color Attribute: Index in Trace: Fig 4

Next visualization is a dotted chart in which the X-axis is a timestamp and Y-axis is event name and the colour represents the index. Below you can see that visualization. 

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/Fig_5.png)

- The first thing we can notice is that the data is from 2000 to 2013.

- 11 event types are shown in the above visualization. These events typically are in a particular order, provisionally reordered and grouped these are:
a: create fine
b: send fine
c: insert fine notification
d: add penalty (optional, occurs for late payment?)
e: payment
= = = = =
f: send appeal to prefecture
g: insert date appeal to prefecture
h: receive results appeal to prefecture
i: notify results appeal to offender
j: appeal to judge
= = = =
k: send for credit collection
the events a, b and c almost always occur (their dotted lines are solid)
the lines a, b, c lines have constant colour. The colour represents the index of the event in the trace (is it the first, second, third, etc. event in the trace). So the a, b and c are processed in a fixed sequence (probably a->b->c)
The line for event e -payment- is solid, so most fines are paid in the end. The line for k "send for credit collection" only contain a few dots, this supports the idea of frequent payment.
The e line is multicoloured, so payment has not a fixed index (can occur as the fourth, the fifth, the sixth etc. step in the process).
probably e is the last step in most traces.
the d line for "add penalty" is solid also; that would mean that this occurs frequently.
Figure 2a was coloured by index position.
If we colour by event name we get figure 2b.
Here we can see which colour will represents which event in figure 2c.

![alt text](https://github.com/rahulbhat44/Process-Mining-using-Prom-Lite/blob/master/Images/Fig_4.png)



- 