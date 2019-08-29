# What you need to make this work

In my case, I have used a Docker Container running on an IBM Power System. But, this phase can run on anything that can run NodeJS and Python. One obvious question is why I am not running this all on the IBM Cloud, and the answer to that is that I have chosen to run some Python scripts, and those scripts do make use of libraries, like Beautiful Soup. To be able to be able to take control and install those libraries, I need some kind of instance I can work with, rather than the Node-RED service from the IBM Cloud.

What I did was start with Anaconda, as I found that a great way to be able to keep the inter dependencies in line and keep things simple. Then, add the Beautiful Soup library and NodeJS. Lastly, install Node-RED.

To do this, here is my suggestion:
* Install Anaconda by following the steps [here](https://docs.anaconda.com/anaconda/install/).
* Install Beautiful Soup by following the steps [here](https://anaconda.org/anaconda/beautifulsoup4).
* Install NodeJS by following the steps [here](https://anaconda.org/conda-forge/nodejs).
* Install Node-RED by following the steps [here](https://nodered.org/docs/getting-started/local). 

I have included the two Python scripts I have used, one [to find the Sales Manual](https://github.com/DSpurway/DIS-IBM-Power-Hybrid-Cloud/blob/master/Sales_Manual_Finder.py) and the other [to read it](https://github.com/DSpurway/DIS-IBM-Power-Hybrid-Cloud/blob/master/Sales_Manual_Product_Lifecycle_Extractor.py). The default location for the scripts would be in the anaconda3/scripts directory, but you will specify the path in Node-RED, so you can put them where you like.

You can then fire up Node-RED and move towards importing my flow. Click on these points to get to importing:
![](https://user-images.githubusercontent.com/53935437/62792564-783c8080-bac7-11e9-948f-053ff78f87d4.jpg)
then follow this process to upload this [flow](https://github.com/DSpurway/DIS-IBM-Power-Hybrid-Cloud/blob/master/Find%20Life%20Cycle%20Dates%20for%20IBM%20Power%20Systems%20Flow.json):
![](https://user-images.githubusercontent.com/53935437/62792892-27795780-bac8-11e9-86b7-d25513a47c36.jpg)

Working from a default installation of Node-RED, you will be missing some node types at this point. So, follow this process to install those additional node types:
![](https://user-images.githubusercontent.com/53935437/62793290-209f1480-bac9-11e9-8047-f5712579b686.jpg)
then search for this Watson node and install like this:
![](https://user-images.githubusercontent.com/53935437/62793678-0a458880-baca-11e9-9185-83bdcf4ca0cb.jpg)
and then follow the same steps to install the right Python node:
![](https://user-images.githubusercontent.com/53935437/62793889-93f55600-baca-11e9-8acc-2b0d691d89c1.jpg)
You can see that there are a number of possible nodes to use, but the "pythonshell", while it has not been updated recently, has worked for me.

That should have your Node-RED just about ready to go, but we need the Watson Assistant available to be able to link to it. So, next, follow this link to take you to [Preparing IBM Cloud and Watson Assistant](https://github.com/DSpurway/DIS-IBM-Power-Hybrid-Cloud/wiki/Preparing-IBM-Cloud-and-Watson-Assistant).