In the previous tasks, we practiced creating reports and dashboards. We understood that when we need to run a search repetitively, we can use reports, and if we want to club a few reports together or make visualizations, we can use dashboards. However, reports and dashboards will only be viewed by users at set time intervals. Sometimes, we want to be alerted if a certain event happens, such as, if the amount of failed logins on a single account reaches a threshold, it indicates a brute force attempt, and we would like to know as soon as it happens. In this task, we will learn how to set up alerts. Unfortunately, we cannot practice setting up alerts on the attached instance because of licensing issues. However, we will explain how to set up an alert in this task.

First, we will run a search for our required search term. In the ‘Save As’ drop-down, we will see an option for saving as an alert. In the previous task, we identified that the user Sarah logged in the most during our time range. Therefore, let’s narrow down our search to all the login events of the user Sarah.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*m6TYUNxKRmBCLuNO.png)

When we click ‘Alert’ in the ‘Save As’ menu, we are asked to configure the alert’s parameters.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*pnGKv0VoE-EOTIS9.png)

We see the usual settings such as Title, Description and Permissions. In addition to that, we have some more options specific to alerts. The alert type we are setting up is scheduled. This means that Splunk will run this search as per the schedule, and if the trigger condition is satisfied, an alert will be raised. Depending on the license and configuration for your Splunk instance, you might get an option for scheduling Real-time alerts. Next, we have trigger conditions.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*DbqG3crfakY9VqJb.png)

Trigger conditions define the conditions when the alert will be raised. Here, let’s say we raise the alert when the login count of our user is more than 5. In that case, we will use the ‘Number of Results’ option and set the ‘is greater than’ option to 5. We can trigger 5 alerts for the 5 login times, or we can just trigger a single alert for exceeding this count. The ‘Throttle’ option lets us limit the alerts by not raising an alert in the specified time period if an alert is already triggered. This can help reduce alert fatigue, which can overwhelm analysts when there are too many alerts. The final option here is for Trigger Actions. This option allows us to define what automated steps Splunk must take when the alert is triggered. For example, we might want Splunk to send an email to the SOC email account in case of an alert.

![](https://miro.medium.com/v2/resize:fit:526/0*xCCWkcwig4_dduyz.png)

Below, we can see the configured alert. We have configured it to run every hour if Sarah logs in more than 5 times. The email will only be sent once every 60 minutes.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*lkCnmZprOjgHdGpp.png)

If the alert is triggered, Splunk will send an email to soc@tryhackme.com.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*2k78ebSiuPCkH_xN.png)

The email will be sent with the highest priority, and it will include the Subject and message mentioned above.

_What feature can we use to make Splunk take some actions on our behalf?_

**_trigger actions_**

_Which alert type will trigger the instant an event occurs?_

**_Real-time_**

_Which option, when enabled, will only send a single alert in the specified time even if the trigger conditions re-occur?_

**_Throttle_**