# Welcome to the Greg's Cable Map Statistical wiki!

This wiki is about how to run the statistical code in [Greg's Cable Map](http://www.cablemap.info). This map is an attempt to consolidate all the available information about the undersea communications infrastructure.

#How it works

### Data Structures

There are two core entities in the code: the **cables** array and the **landings** array.

1. **cables** array

      Each element in the array describes a concrete cable, the information includes the cable's name, capacity, distance, service year, coordinations, landing stations, etc. Notice that, *there are some cables without the capacity information, so their capacity value is "0". Also, a cable can pass multiple landing stations of a single country*.

2. **landings** array

      Each element in the array describes a landing station, the information includes the station's name, the country it belongs to, coordinations, passing cables, etc. Notice that, there are some cables without the capacity information, so their capacity value is "0".

# Running it step by step
### Step 1

Open the [cablemap.info_modify.htm] (https://github.com/mengxiang0811/Greg-Cable-Map-Stat/blob/master/cablemap.info_modify.htm) file, which is the modified version of the original [webpage] (http://www.cablemap.info).

[[images/step1.png]]

### Step 2

From the main menu, we can see that there are four entires, click the "**Country Bandwidth**", and obtain the statistical results.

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