Until now, we have been using Splunk for broad searches mainly. However, we often need to run specific searches from time to time. For example, a certain organization might want to run a search every 8 hours when a new shift of SOC analysts arrives or is leaving. For this purpose, creating a report that will run at a specific time is efficient. Reports will then run the searches and save the results for viewing when the analysts for the incoming shift arrive.

Reports can also help reduce the load on the Splunk search head. For example, if multiple searches need to be run at the start of every shift, running them simultaneously can increase the search head’s load and processing times. If searches are scheduled with 5 or 10-minute intervals, they will accomplish two tasks.

1. The searches will run automatically without any user interaction.
2. The searches will not run simultaneously, reducing the possibility of errors or inefficiency.

Continuing from the previous task, move to the Reports tab to look at already saved reports in Splunk. We will see the following interface.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*_dadxk0khc4B3_7U.png)

Here, we see a list of reports already saved in Splunk. If we want to view the saved results of a report, we can click on the report’s name. However, if we want to run a new search using the same query as the one in a report, we can use the ‘Open in Search’ option. The ‘Edit’ option allows us to edit the reports. The ‘Next Scheduled Time’ tab shows when the report will run again. We can also see the report’s owner and its associated permissions. Please note that we have selected ‘All’ reports to be shown in the view above. There are options for viewing only the logged-in user’s reports, as well as for viewing the reports added by the App.

To create a new report, we can run a search and use the Save As option to save the search as a report.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*4GDg5dYIRWvz-Ss8.png)

Once we click the option to Save As Report, we see the following window.

![](https://miro.medium.com/v2/resize:fit:853/0*u1OzyqWsr-s07GVb.png)

Filling in the required data and clicking the ‘Save’ option here will save the search as a report.

Let’s practice the same in the attached Splunk instance. We ran a search in the previous task. To create a report on a search, we will first have to understand the data. On the left tab, we will see some fields Splunk has identified that might interest us. Let’s click on hosts to see the number of hosts sending logs to our Splunk instance.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*sbsMNb4U8Dra_ZR8.png)

So, we have 3 hosts; network-server, web-server, and vpn_server. They are all sending different numbers of events. If we are to determine the number of times each VPN user logged in during our given time window (which is ‘all time’ for this room), we will run the following query.

`host=vpn_server | stats count by Username`

This is what we get when we run this query in our instance.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*aXvddnTFJ-JVbzU8.png)

In a SOC environment, we might want to track users who logged in during a certain time window. This requirement might be repetitive. SOC analysts can create a report for this requirement that will run every few hours for ease of use. Let’s practice that based on what we learned in this task. First, we click ‘Save As’ and select ‘Report’.

![](https://miro.medium.com/v2/resize:fit:409/0*FczrEL5KlUrcEfvD.png)

We fill in the required information.

![](https://miro.medium.com/v2/resize:fit:854/0*OV62zBpadvtJGSVA.png)

Here, we can see the Content for this report will be a ‘Statistics Table’ because we used ‘stats count’ in our query. The ‘Time Range Picker’ has been set to ‘Yes’. This means running the report will give us a time-range picker option. When we click ‘Save’, we get the following prompt, telling us the report has been created.

![](https://miro.medium.com/v2/resize:fit:854/0*CaFEH5Msou3-0jUD.png)

We can click the ‘View’ option to view our report. This is how it will look.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*E4vDXqjSqW6lnbvM.png)

On the reports tab, we can see our report now.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*z5T3-QNUyV3xHhX9.png)

We see the owner of the report is ‘admin’, the logged-in user. The ‘Sharing’ is set to Private. This means that this report can only be accessed by admin. We can use the ‘Edit’ option to change the permissions and set it to be used by other users.

_Create a report from the network-server logs host that lists the ports used in network connections and their count. What is the highest number of times any port is used in network connections?_

Use query **index=* host=network-server**

**_5_**

_While creating reports, which option do we need to enable to get to choose the time range of the report?_

**_Time Range Picker_**