* ==**Parsing**== Parsing is the process of breaking down a sequence of text, code, or data into smaller, understandable parts based on a set of grammar rules.
	* Parsing in Splunk is the second stage of the data pipeline where incoming data streams are broken down, timestamped, and structured into individual, searchable events.

* ==**Ingesting logs**== means collecting, processing, and moving raw log data from various computer, server, or application sources into a central storage or analysis platform.
	* Ingesting logs in Splunk means collecting, processing, and indexing raw data files so you can search, monitor, and analyze them.

* ==**Event breaking**== is the process of splitting a continuous raw data stream or multi-line text file into distinct, individual log events using specific boundary rules or regular expressions.

*  ==**Multi-line events**== occur when a single log entry, transaction, or record spans multiple lines of text instead of fitting on a single line. This often happens with stack traces, multi-line error messages, or JSON objects formatted across multiple lines.

* ==**Data masking in Splunk**== hides sensitive information like credit card numbers or IDs by replacing real values with fictional or obscured characters. You can mask data at either **index time** (before data is written to disk) or **search time** (when viewing search results).

* ==**Extracting custom fields**== in Splunk means **isolating specific pieces of data from raw, unstructured log text and turning them into named, searchable fields**.  While Splunk automatically captures default metadata (like `host`, `source`, `sourcetype`, and `timestamp`) and parses basic `key=value` pairs, much of your log data arrives as a long string of unstructured text. Custom field extraction acts as a filter or rule that tells Splunk: _"Look at this specific pattern in the log, grab the text there, and call it 'User_ID' or 'Response_Time'."

* ==**Field extraction**== in Splunk is the process of turning raw, unstructured event text into searchable key-value pairs. Splunk extracts default metadata fields like `host`, `source`, `sourcetype`, and `_time` automatically during data ingestion. For custom fields, you can extract data at either index time or search time.