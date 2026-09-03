Splunk can ingest any data. According to the Splunk documentation, when data is added to Splunk, the data is processed and transformed into a series of individual events. The data sources can be event logs, website logs, firewall logs, etc. The data sources are grouped into categories.

 Below is a chart listing from the Splunk documentation detailing each data source category.

![Data sources supported by Splunk](https://assets.tryhackme.com/additional/splunk-overview/splunk-data-sources.png)

In this task, we're going to focus on **VPN logs**. We're presented with the following screen when we click on the `Add Data` link on the Splunk home screen.

![Data sources Option](https://assets.tryhackme.com/additional/splunk-overview/splunk-add-data.png)

We will use the `Upload` Option to upload the data from our local machine.

## Practical

Download the log file `VPN_logs` from the `Download Task Files` button below and upload it to the Splunk instance we started in Task #2. If you are using the AttackBox, the log file is available in the `/root/Rooms/SplunkBasic/` directory.

Download Task Files

To upload the data successfully, you must follow five steps, which are explained below:

1. **Select Source:** Choose the Log file and the data source.
2. **Select Source Type:** Select what type of logs are being ingested, e.g, JSON, syslog.
3. **Input Settings:** Select the index where these logs will be dumped and the HOSTNAME to be associated with the logs.
4. **Review:** Review all the configurations.
5. **Done:** Complete the upload. Your data will be uploaded successfully and ready to be analyzed.

![Data Ingestion Example](https://cdn-images.tryhackme.com/user-uploads/5e8dd9a4a45e18443162feab/room-content/c36a6f1c70007602251f331aee914d5c.gif)

## Import settings

The downloaded `VPN_logs` file is newline-delimited JSON. Use the Splunk upload wizard so Splunk treats each line as one event.

1. Open **Add Data** and choose **Upload**.
2. Select the downloaded `VPN_logs` file.
3. Keep the JSON source type detected by Splunk.
4. On **Input Settings**, create or select the index `VPN_Logs`.
5. After the upload completes, open **Search & Reporting** and set the time picker to **All time**.

If the field names do not appear in search results, add `| spath` after the base search. That tells Splunk to parse the JSON fields from each event.

## Useful checks

Use these searches to check your import before answering the questions:

```splunk
index=VPN_Logs
| stats count
```

```splunk
index=VPN_Logs
| spath
| search UserName="Maleena"
| stats count
```

```splunk
index=VPN_Logs
| spath
| search Source_ip="107.14.182.38"
| stats values(UserName) as UserName count
```

```splunk
index=VPN_Logs
| spath
| search Source_Country!="France"
| stats count
```

```splunk
index=VPN_Logs
| spath
| search Source_ip="107.3.206.58"
| stats count
```