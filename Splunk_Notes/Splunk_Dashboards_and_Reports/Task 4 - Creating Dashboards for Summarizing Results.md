Splunk provides us with the ability to create dashboards and visualizations. These dashboards and visualizations provide a user with quick info about the data present in Splunk. Dashboards are often created to help give a brief overview of the most important bits of the data. They are often helpful in presenting data and statistics to the management, such as the number of incidents in a given time frame, or for SOC analysts to figure out where to focus, such as identifying spikes and drops in data sources, which might indicate a surge in, say, failed login attempts. The primary purpose of dashboards is to provide a quick visual overview of the available information.

To move forward, let’s create a dashboard in the attached VM. To start, move to the Dashboards tab. We will see the below screen.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*VMgQZfwDDiGSaxYg.png)

In this screen, we see an option to create dashboards labeled as 1 in the screenshot. Labeled as 2 is a list of available dashboards. Please note that we have selected ‘All’ dashboards here instead of ‘Yours’ or ‘This App’s’, which can show a different list of dashboards. Labeled as 3 is information about these dashboards, such as owner, permissions, etc. Here, we also find the option to Edit the dashboard’s different properties, or set it as the home dashboard. We can also view a dashboard by clicking on the name of the dashboard. However, we don’t have any dashboards yet. We can start by creating a dashboard. For that, let’s click the **Create Dashboard** option to see the following window.

![](https://miro.medium.com/v2/resize:fit:846/0*R-IZjSBaAwxeSgvN.png)

After filling in the relevant details, such as the name and permissions, we can choose one of the two options for dashboard creation through Classic Dashboards or Dashboard Studio.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:851/0*bztY1WmX2hbplmM8.png)

We can see that we have set the permissions to ‘Shared in App’. This will ensure that the dashboard is also visible to other users of Splunk. We will use the Classic Dashboard approach to create a dashboard for this room. Let’s do that and click ‘Create’. The Window tells us to ‘Click Add Panel to Start’. When we click the ‘Add Panel’ option, we get the following menu on the right side.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*DclZnbTMAFLK44bm.png)

We want to add the results from our report to the Dashboard. We can select the ‘New from Report’ option to do that.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*-zx7iTs077AaJbe8.png)

The ‘Add to Dashboard’ option will add these results to our dashboard. However, we were already seeing the results as a report. What benefit will a dashboard provide us? The answer to that lies in visualizations. We can select a visualization from the menu, as shown below.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*WMljfA5JoUO91hUZ.png)

Let’s select the column chart visualization and check out the results.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*SV5HwHj_EDx82YAs.png)

Doesn’t it look nice? We can see on a cursory glance that Emma logged in the least amount of times, and Sarah logged in the most. This is the kind of information that a dashboard is helpful for. Another way dashboards can help is by adding multiple reports to a single dashboard. The process for that will be similar, as we still see the Add Panel option above. However, we will keep this task to a single report. We can flip the switch to the Dark theme and click ‘Save’ to save the dashboard if we like it. This is how it will look when finished.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*24jJFynLC9zmJ3YB.png)

Now, we can go to the Dashboards menu to see our newly created dashboard.

_Create a dashboard from the web-server logs that show the status codes in a line chart. Which status code was observed for the least number of times?_

Use the query **host=web-server | stats count by status_code | sort -count**

**_400_**

_What is the name of the traditional Splunk dashboard builder?_

**_Classic_**