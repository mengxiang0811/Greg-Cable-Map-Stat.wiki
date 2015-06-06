# Welcome to the Greg's Cable Map Statistical wiki!

This wiki is about how to run the statistical code in [Greg's Cable Map](http://www.cablemap.info). This map is an attempt to consolidate all the available information about the undersea communications infrastructure.

#How it works

### Data Structures

There are two core entities in the source code (Written in Javascript): the **cables** array and the **landings** array.

1. **cables** array

      Each element in the array describes a concrete cable, the information includes the cable's name, capacity, distance, service year, coordinations, landing stations, etc. Notice that, *there are some cables without the capacity information, so their capacity value is "0". Also, a cable may pass more than one landing stations in a country*.

2. **landings** array

      Each element in the array describes a landing station, the information includes the station's name, the country it belongs to, coordinations, connected cables, etc. Notice that, *there are some landing stations without any cables passing them*.

### Computing the dataset

To compute the statistical results on the dataset, we refer to the **ShowAllCountries()** function. The basic idea is illustrated as follows.

1. Iterate all the cables.
2. For each cable, iterate all the landing stations that it passes.
3. For each landing station, find the country it belongs to, and add its corresponding cable's capacity to that country. Notice that, since a cable may pass more than one landing stations in a country, we only count such cables **once** for such countries.

If you need to calculate more metrics, please refer to the source code.

# Running it step by step
### Step 1

Open the [cablemap.info_modify.htm] (https://github.com/mengxiang0811/Greg-Cable-Map-Stat/blob/master/cablemap.info_modify.htm) file, which is the modified version of the original [webpage] (http://www.cablemap.info).

[[images/step1.png]]

### Step 2

From the main menu, we can see that there are four entries, click the "**Country Bandwidth**", and obtain the statistical results.

![](/mengxiang0811/Greg-Cable-Map-Stat/wiki/images/step2.png)

### Step 3

**Copy** the results to a plain text file (e.g., stat.txt).

[[images/step3.png]]

### Step 4

Create a new excel file, and **import** data from the text file (i.e., stat.txt).

[[images/step4.png]]

### Step 5

Click the "**Next>**" button, and keep other options as default.

[[images/step5.png]]

### Step 6

Check the **Comma** box in the Delimiters section.

[[images/step6.png]]

### Step 7

Click **Finish** button.

[[images/step7.png]]

### Step 8

Finally, you can see the results in an excel file, which are also shown in the "cablemap_stat.xlsx"

![](/mengxiang0811/Greg-Cable-Map-Stat/wiki/images/step8.png)