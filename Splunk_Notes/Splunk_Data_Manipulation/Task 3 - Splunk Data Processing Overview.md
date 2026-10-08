Splunk is a powerful data analytics platform used for searching, monitoring, and analyzing large amounts of machine-generated data. Data parsing in Splunk involves extracting relevant fields and transforming the data into a structured format for efficient analysis. Here’s a step-by-step guide on how data is parsed in Splunk, including the use of `props.conf`:

**Step 1: Understand the Data Format**

First, you need to understand the data format you want to parse. Splunk supports various data formats, such as CSV, JSON, XML, syslog, and more. Determine the format of your data source and the relevant fields you want to extract.

**Step 2: Identify the Sourcetype**

In Splunk, the sourcetype represents the format of the data being indexed. It helps Splunk apply the appropriate parsing rules. If your data source does not have a pre-defined sourcetype, you can create a custom one in Splunk.

**Step 3: Configure** `**props.conf**`

The `props.conf` file defines data parsing settings for specific sourcetypes or data sources. It resides in the `$SPLUNK_HOME/etc/system/local` directory. Here’s an example of how you can configure `props.conf`:

```
[source::/path/to/your/data]   
sourcetype = your_sourcetype
```

In this example, `/path/to/your/data` is the path to your data source, and `your_sourcetype` is the name of the sourcetype you want to assign to that data.

**Step 4: Define Field Extractions**

You can define regular expressions or use pre-built extraction techniques to parse fields from the data. Here’s an example of defining field extractions in `props.conf`:

```
[your_sourcetype]   
EXTRACT-fieldname1 = regular_expression1   
EXTRACT-fieldname2 = regular_expression2
```

Replace `your_sourcetype` with the actual sourcetype name you defined. `fieldname1` and `fieldname2` represent the names of the fields you want to extract, while `regular_expression1` and `regular_expression2` are the regular expressions used to match and extract the desired values.

**Step 5: Save and Restart Splunk**

After making changes to `props.conf`, save the file, and restart Splunk to apply the new configurations. You can do this using the Splunk web interface or by using the command line.

**Step 6: Verify and Search the Data**

Once Splunk restarts, you can search and verify that the data is being parsed correctly. You can use the extracted fields to filter and analyze the data effectively.