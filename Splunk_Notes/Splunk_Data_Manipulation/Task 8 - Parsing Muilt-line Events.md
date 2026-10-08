As we know, different log sources have their own ways of generating logs. What if, a log source generates event logs that comprise of multi-lines? One such example is Windows Event logs. In order to understand how multi-line events can be handled in Splunk, we will use the event logs generated from the script `authentication_logs`. The sample event log is shown below:

```
[Authentication]:A login attempt was observed from the user Michael Brown and machine MAC_01  
at: Mon Jul 17 08:10:12 2023 which belongs to the Custom department. The login attempt looks suspicious.
```

As it is clearly shown, the event contains multiple lines. Let’s update the `inputs.conf` file to include this script and see if Splunk is able to break the event as intended.

Copy the `authentication_logs` script from the `~/Downloads/scripts` directory into the bin folder of the DataApp and add the following lines in inputs.conf, save the file, and restart Splunk:

```
[script:///opt/splunk/etc/apps/DataApp/bin/authentication_logs]  
interval = 5  
index = main  
sourcetype= auth_logs  
host = auth_server
```
### Search Head

Let’s look at the Splunk Search head to see how these logs are reflected.

**Search Query**: `index=main sourcetype = auth_logs`

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*h_eYMGjmzB2wJC92.png)

Identifying the problem

If we observe the events, we will see that Splunk is breaking the 2-line Event into 2 different events and is unable to determine the boundaries.

### Fixing the Event Boundary

In order to fix this issue, we can use different `stanzas` in the `props.conf` file. If we run the script a few times to observe the output, we can see that each event starts with the term `[Authentication]`, indicating the start of the event. We can use this as the regex pattern with the stanza `BREAK_ONLY_BEFORE` and see if it could fix this problem. Copy the following lines in `props.conf` file, save the file, and then restart Splunk to apply changes.

```
[auth_logs]  
SHOULD_LINEMERGE = true  
BREAK_ONLY_BEFORE = \[Authentication\]
```

### Search head

Go to Splunk Search head, and use the following search query.

**Search Query**: `index=main sourcetype = auth_logs`

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*Je9ej4DxSf-PQC-8.gif)

Great. See, now Splunk is able to break the event exactly how it was intended.