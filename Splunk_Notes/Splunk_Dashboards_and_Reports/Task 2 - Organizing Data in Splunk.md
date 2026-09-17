Splunk does a great job of aggregating the security-related data of an organization’s assets in a single place. However, this data is huge, difficult to grasp, and make sense of. We will learn how to make sense of the data in this room.

When we open Splunk, this is the screen we might be greeted with after signing in.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*iXoBKm6ym3m8CbT1.png)

To move forward, go to the first tab on the left menu, **Search & Reporting**. Clicking that, we see the following interface.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*XdZbWuXxiMkE8uqf.png)

Now, we can see that we have an interface for the Search app. For starters, we can start a search with the search term `index=*` to see what data we have here. We have set the time window to 'all time' to see the data historically present here as well.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*Df2lbrraft_CgR77.png)

Looking at the above screenshot, we can feel overwhelmed. There are more than 35000 events present in this data. If we are to sift through this data manually, it will make our lives difficult instead of making them easier. Therefore, looking at raw data is often not a good idea when our goal is to get an overview of an organisation’s security posture. It also doesn’t give us much information about the threats and attacks launched against the organization. Now this is just a sample of data in Splunk that we have added for this room. In production, we should avoid running searches for ‘all time’ as they can add undue load on the Splunk search head and make other searches difficult and slow.

The above-mentioned problems are bound to appear when we deal with a lot of data. Splunk is a data analysis platform that provides solutions for these problems. In the coming tasks, we will see how to aggregate and visualize this data to find answers to our problems.

  

_Which search term will show us results from all indices in Splunk?_

**_index=*_**
