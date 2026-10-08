From a SOC analyst’s point of view, we would often encounter logs either custom log sources, where not all fields are extracted by the SIEM automatically, or we are required to extract custom fields to improve the analysis. In that case, we need a way to extract custom fields from the logs. To demonstrate this with an example, let’s go back to our vpn_logs case. The output we are getting in Splunk is, as shown below:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*Nt8fSbcRhKKZxgvE.png)

It’s clear that none of the fields are extracted automatically, and we can not perform any analysis on these events until fields like **username**, **server**, and **action** are extracted.

## Extracting Username

Let’s first go through the process of extracting the usernames and putting them under the field as **Username**, and then we can follow the same steps to extract other fields as well.

## Creating Regex Pattern

Our first task would be to create a regex pattern to capture the username values we are trying to capture. Sample event logs look like this:

```
User: John Doe, Server: Server C, Action: CONNECT  
User: John Doe, Server: Server A, Action: DISCONNECT  
User: Emily Davis, Server: Server E, Action: CONNECT  
User: Emily Davis, Server: Server D, Action: DISCONNECT  
User: Michael Brown, Server: Server A, Action: CONNECT  
User: Alice Smith, Server: Server C, Action: CONNECT  
User: Emily Davis, Server: Server C, Action: DISCONNECT  
User: John Doe, Server: Server C, Action: CONNECT  
User: Michael Brown, Server: Server A, Action: DISCONNECT  
User: John Doe, Server: Server D, Action: DISCONNECT
```

By creating a regex pattern as: `User:\s([\w\s]+)` and creating a capturing group, we have successfully captured all the usernames that we want to extract.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*zuQc8HXTLg4Bx88Q.png)

Creating and Updating `transforms.conf`

Now, let’s create a `transforms.conf` in the default folder of the DataApp directory, and put the following configurations in it as it is.

```
[vpn_custom_fields]  
REGEX = User:\s([\w\s]+)  
FORMAT = Username::$1  
WRITE_META = true
```

The `transforms.conf` would look like this:

![](https://miro.medium.com/v2/resize:fit:699/0*eDHhXaqVgCvHQtPv.png)

**Explanation:** We have created a custom identifier `vpn_custom_fields`, used the regex pattern to pull the usernames from the logs, mentioned the field name as Username, and asked to capture the first group by referring to it as `$1`. Save the configuration and move to the next step.

Updating `props.conf`

We need to update the props.conf to mention the recent updates we did in transforms.conf. Here, we are appending the configuration for sourcetype **vpn_logs** with the line `TRANSFORM-vpn = vpn_custom_fields`, as shown below:

![](https://miro.medium.com/v2/resize:fit:761/0*K5FkwHSYfbt5I9ZP.png)

Creating and Updating `fields.conf`

The next step would be to create fields.conf and mention the field we are going to extract from the logs, which is `Username`. `INDEXED = true` means we are telling Splunk to extract this field at the indexed time.

```
[Username]  
INDEXED = true
```

Fields.conf file would look like this:

![](https://miro.medium.com/v2/resize:fit:493/0*s85qxW1T2eEfXdRD.png)

## Restart Splunk

That’s all we need in order to extract the custom fields. Now, restart the Splunk instance so that the changes we have made are committed. Go to the Splunk instance and use the search query `index=main sourcetype=vpn_logs`

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*TVN580_GPNVim61g.gif)

This is it. With some changes to the configuration files, we were able to extract a custom field from the logs.

Let’s use the same process and extract the remaining two fields as well.

Creating Regex Pattern

This regex pattern `User:\s([\w\s]+),.+(Server.+),.+:\s(\w+)` captures all the three fields and places them into the groups, as shown below:

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*lOSdBr3Jrp1-TUHh.png)

Updating transforms.conf

Now that we have captured the fields that we want to extract, let’s update the transforms.conf file, as shown below:

![](https://miro.medium.com/v2/resize:fit:823/0*bMyzqbqwnJ3v4-n0.png)

In the configuration file, we have updated the **REGEX** pattern and the **FORMAT**, where we have specified different fields separating with a space.

Updating fields.conf

Now it’s time to update the fields.conf with the field names that we want Splunk to extract at index time.

![](https://miro.medium.com/v2/resize:fit:819/0*PX_RjHQ4hae859vn.png)

Restart Splunk

As we have updated the configuration, we will need to restart Splunk for the changes to work. After restarting, go to the Splunk instance and use the search query `index=main sourcetype=vpn_logs` to check the impact of the changes we made earlier.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/0*8HCXHq0jykWvDCX4.gif)