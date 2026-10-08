Let’s play a scenario where You are John, who is working as a SOC Analyst at CyberT. You have been presented with a scenario where one of our clients needs to ingest some logs from a custom source.

Splunk needs to be properly configured to parse and transform the logs appropriately. Some of the issues being highlighted are:

- **Event Breaking:** Configure Splunk to break the events properly.
- **Multi-line Events:** Configure Splunk to configure multi-line events properly.
- **Masking:** Some logs contain sensitive data. To comply with the PCI DSS (Payment Card Industry Data Security Standard) standard, information like credit card numbers must be masked to avoid any violation.
- **Extracting custom fields:** In the weblogs, some fields are redundant and need to be removed.

Press enter or click to view image in full size

![](https://miro.medium.com/v2/resize:fit:875/1*nAvzo7Zn24ktgXf3EnIcHw.png)

**Note:** The scripts we will be working on are placed in the `~/Downloads/scripts` directory. We will need to run all the commands with a root user.

> **Question: How many Python scripts are present in the** `**~/Downloads/scripts**` **directory?**
> 
> **Answer: 3**

![](https://miro.medium.com/v2/resize:fit:701/1*D4JsqEz2gGKKO372d453fg.png)