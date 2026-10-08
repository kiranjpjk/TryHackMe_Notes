**Linux Lab**

- Install Splunk on the Ubuntu Server
- Install and integrate Universal Forwarder
- Collecting Logs from important logs sources/files like Syslog, auth.log, audited, etc

**Windows Lab**

- Install Splunk on Windows Machine
- Install and Integrate the Universal Forwarder
- Integrating and monitoring Coffely.THM’s weblogs
- Integrating Windows Event Logs

**Splunk Deployment Architecture**

## Architecture Components

### Forwarders

Are lightweight agents that are installed on endpoints or servers to collect and send data to your Splunk instance. They are essential in both small and large-scale environments where events are spread across multiple systems. Splunk’s universal forwarder forwards raw data, while the heavy forwarder can parse or filter data before sending it.

### Indexers

Are responsible for processing incoming data from Splunk forwarders. In a SOC environment, indexers make log data searchable and available for analysis. When data reaches an indexer, it is parsed, transformed, and stored in a structure called an index. This allows us to efficiently view and correlate events across different sources.

### **Search Head**

The search head in Splunk is what analysts interact with to run searches and investigate log data. It sends search requests to indexers and displays the results through dashboards, reports, and alerts. It also allows analysts to create visualizations and correlations that help identify trends or suspicious activity. Beyond being just a user interface, the search head is a core component of Splunk’s architecture. It performs search-time parsing, dynamically extracting fields, and transforming raw data into meaningful information during a search.

### **Deployment Server**

Managing a few forwarders is relatively simple, but managing hundreds or thousands of them manually becomes challenging. A Splunk [deployment server](https://help.splunk.com/en/splunk-enterprise/administer/update-your-deployment/9.3/deployment-server-and-forwarder-management/deployment-server-architecture) is an optional central management point for multiple Splunk instances. Imagine you have servers or hosts scattered across different offices throughout your country, and you need to forward events from all those locations to Splunk. The deployment server acts as the manager, allowing you to remotely configure, update, and manage forwarders without having to log in to each system individually.

In a SOC environment, this simplifies large-scale log collection, especially when dealing with hundreds of endpoints, ensuring all forwarders stay synchronized with the latest configurations, inputs, and outputs.

Press enter or click to view image in full size