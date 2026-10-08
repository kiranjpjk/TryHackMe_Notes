We have explored the importance and usage of various configuration files and the purpose-based stanzas within those configuration files. We will be using them extensively in the coming tasks. For now, let’s create a simple Splunk app using the following steps and generate our first sample event using inputs.conf file.

### Start Splunk

Splunk is installed in the `/opt/splunk` directory. Go to this directory and run the following command `bin/splunk start` to start the Splunk instance with root privileges. Use the following credentials to log in to the Splunk Interface:

**Username:** `splunk`

**Password:** `splunk123`

Once it is done, open `MACHINE_IP:8000` in the browser.

About Splunk Apps  
Splunk apps are pre-packaged software modules or extensions that enhance the functionality of the Splunk platform. The purpose of Splunk apps is to provide specific sets of features, visualizations, and configurations tailored to meet the needs of various use cases and industries.

### Create a simple App

Once the Splunk Instance is loaded, click on the Manage App tab as highlighted below:

![](https://miro.medium.com/v2/resize:fit:456/0*7Q95QIFxCz4s24yH.png)

It will take us to the page that contains all the available apps in Splunk. To create a new app, Click on the `Create App` tab as shown below:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*Kexj3qHG8aI40U9E.png)

Next, fill in the details about the new app that we want to create. The new app will be placed in the `/opt/splunk/etc/apps` directory as highlighted below:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*BFw6qiqRseWg6Lxm.png)

Great. A new Splunk app has been created successfully and it can be shown on the Apps page. Click on the `Launch App` to see if there is any activity logged yet.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*CfyV3EpzTRo4Bm3s.png)

As it is evident, no activity has been logged yet. Follow the next steps to generate sample logs.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*M2snU6qIfzwv-4NT.png)

Understand the App directory

Go to the app directory `/opt/splunk/etc/apps` , where we can locate our newly created app `DataApp`, as shown below:

```
root@tryhackme:/opt/splunk/etc/apps# ls   
DataApp                        splunk-dashboard-studio  
SplunkForwarder                splunk_archiver  
SplunkLightForwarder           splunk_assist  
alert_logevent                 splunk_essentials_9_0  
alert_webhook                  splunk_gdi  
appsbrowser                    splunk_httpinput  
introspection_generator_addon  splunk_instrumentation  
journald_input                 splunk_internal_metrics  
launcher                       splunk_metrics_workspace  
learned                        splunk_monitoring_console  
legacy                         splunk_rapid_diag  
python_upgrade_readiness_app   splunk_secure_gateway  
sample_app                     user-prefs  
search
```

Content within the App directory

```
root@tryhackme:/opt/splunk/etc/apps# ls  DataApp  
bin  default  local  metadata
```

## Splunk App directory

Some of the key directories and files that are present in the app directory are explained briefly below:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*K0WOdKwzYBABScypJJEipg.png)

## Create a Python script to generate sample logs

As we learned that the `**bin**` directory contains the scripts required by the app, let's go to the `bin` directory and create a simple Python script using the command `nano samplelogs.py`, copy the following line in the file, and save.

```
print("This is a sample log...")
```

Let’s use python3 to run the file as shown below and see what output we get:

root@tryhackme:/opt/splunk/etc/apps/DataApp/bin# python3 samplelogs.py   
This is a sample log...

It seems, the script is ready. Note down the full path of the script file, that is `/opt/splunk/etc/apps/DataApp/bin/samplelogs.py`, which we will need later.

## Creating Inputs.conf

In the default directory, we will create all necessary configuration files like inputs.conf, transform.conf, etc. For now, let’s create an inputs.conf using the command `nano inputs.conf` add the following content into the file and save.

```
[script:///opt/splunk/etc/apps/DataApp/bin/samplelogs.py]  
index = main  
source = test_log  
sourcetype = testing  
interval = 5
```

The above configuration picks the output from the script samplelogs.py and sends it to Splunk with the index `main` every 5 seconds.

Restart Splunk using the command `/opt/splunk/bin/splunk restart`.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*-gEVrNe3KKSJm0Lo.gif)

Summary

So far, we have created a simple Splunk app, used the bin directory to create a simple Python script, and then created inputs.conf file to pick the output of the script and throw the output into Splunk in the `main` index every 5 seconds. In the coming tasks, we will work on the scripts that will generate some events that will have visible parsing issues and then we will work with different configuration files to fix those parsing issues.