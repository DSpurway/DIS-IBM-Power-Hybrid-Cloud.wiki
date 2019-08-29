# Phase 1: Finding Life Cycle Dates for IBM Power Systems

So, to begin! A while ago, IBM released a video about using IBM Watson Assistant with IBM i to solve common password problems. You can see the video [here](https://www.youtube.com/watch?v=O6rJtQgmjDo). I also watched a demo about [IBM Watson Assistant](https://www.ibm.com/cloud/watson-assistant/) and [IBM Watson Discovery](https://www.ibm.com/cloud/watson-discovery) by Adam de Leeuw of the IBM team in IBM Hursley and the ease of use impressed me. 

That all led me to wanting to know more. I was able to head out to IBM Think in February 2019, and I had [a plan](https://www.linkedin.com/pulse/think-2019-casting-my-net-wider-david-spurway/?lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base_post_details%3BjLAbcd6JTnmYh9KKp7ww7g%3D%3D) to learn more about this area while I was there. Since then, I set to cracking on with this, firstly with the work done by Gary Wilson which you can see [here](https://github.com/garyrwilson/Watson-Assistant-Labs). Mandie Quartly and Ross Cruickshank have also been very helpful. More on Ross's work later.

I decided to get my tool to answer a question I get asked a lot. I was getting asked it a lot anyway, but the recent announcements discussed in my blog [Those older IBM Power Systems were great, but the time has come to move up to POWER9!](https://www.linkedin.com/pulse/those-older-ibm-power-systems-were-great-time-has-come-david-spurway/) mean I get asked when an older IBM Power Systems is going to stop being supported, or when we are going to stop selling a more current IBM Power System regularly. 

The way you answer that question is to find the web page called the "Sales Manual" for that particular IBM Power System, and read the dates from there. You can find the Sales Manuals by searching on the [IBM Offering Information](https://www-01.ibm.com/common/ssi/SearchResult.wss?request_locale=en) site, and it is a lot easier if you know the precise Machine Type and Model number to put into the search. 

The resulting Sales Manual looks like this:

![](https://user-images.githubusercontent.com/53935437/62787622-02cbb280-babd-11e9-9c97-698c26314c54.png)

Also, for some of IBM Power Systems server, several generations of the same server have the same name, so I need to work through to working with the right one. I use the IBM Watson Assistant dialog to do that.

I have named my Watson Assistant Robert, partly because my son is often called a mini version of me. You can see why here:

![](https://user-images.githubusercontent.com/53935437/62788164-4377fb80-babe-11e9-8613-c673dc7db8b3.jpg)

Right, let us move on to [Installing the local files and Node RED](https://github.com/DSpurway/DIS-IBM-Power-Hybrid-Cloud/wiki/Installing-the-local-files-and-Node-RED). Click that link for the next page on this wiki.
