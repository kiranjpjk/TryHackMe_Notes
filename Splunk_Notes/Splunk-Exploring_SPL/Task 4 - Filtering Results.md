Your network may generate thousands of logs every minute, all of which are ingested into your SIEM solution. Searching for anomalies without filters can quickly become overwhelming. Splunk’s Search Processing Language (SPL) enables analysts to apply filters using search commands to narrow down search results and focus only on the most relevant events.

In Splunk, commands are linked together using a pipe symbol `|`. Each pipe passes the output of one command into the next, allowing you to refine your results step by step. Let’s look at some useful commands that help filter and organize search results.

## Useful Filtering Commands

**Fields**

The [fields (opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/fields)command is used to include or exclude specific fields from your search results. To exclude a field, use a minus sign `-` before the field name. The plus sign `+` can be used to include a field explicitly, but it isn’t required. By default, `fields` includes any fields listed after the command. Let’s try it out in our Splunk instance by highlighting the following fields. This makes it easy to see how useful the `fields` command can be when working with logs that contain hundreds of available fields.

```c
index=windowslogs | fields host User SourceIp
```

![A screenshot of a Splunk query using the fields command to highlight the host, User, and SourceIp fields. The query and selected fields are highlighted.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761983835185.svg)

**Dedup**

The [dedup(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/dedup) command removes duplicate values from your search results. For example, if our logs contain seven distinct IP addresses in the `SourceIp` field, the results will return seven events, one for each unique IP. The command is useful for subsearches and for cleaning identical events (e.g., Microsoft 365 often sends 50 events for a single activity).

```c
index=windowslogs
| fields EventID User Image Hostname SourceIp
| dedup SourceIp
```

![A screenshot of a Splunk query using the fields and dedup commands to search for the listed fields. The query and total event count are both highlighted.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761984385617.svg)

**Rename**

The [rename(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/rename) command allows you to change the name of a field in your search results. This can help improve the readability of your search results, especially if the original fields are too long or not suitable for showing them in the screenshots in formal SOC reports.

```c
index = windowslogs
| fields EventID User Image Hostname SourceIp
| rename User as Employee
```

The command is also useful to flatten JSON or XML subfields. For example, for a JSON log entry like `{"request": {"path": "/admin", "ip": "10.0.0.2"}}`, Splunk will create two fields: `request.path` and `request.ip`. If you don't want to type the prefix every time, consider removing it like in the example below:

```c
index=jsondata
| rename request.* as * // request.path -> path; request.ip -> ip
```

![A screenshot of a Splunk query using the fields and rename command to rename the User field to Employee. The query, selected fields, and newly renamed field values are highlighted.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761984383616.svg)

**Regex**

The [regex(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/regex) command allows you to filter search results using regular expressions, which match specific text patterns in field values. This is useful when you need to find events that follow a specific format rather than an exact keyword. Splunk regular expressions are PCRE (Perl Compatible Regular Expressions) and use the PCRE C library.

```c
index = windowslogs | regex Image = "\.exe$"
```

The query above applies a regular expression to the `Image` field, returning only events where the field value ends with `.exe`. The `$` symbol specifies that the match must occur at the end of the string. That was the simplest example, but regex is irreplaceable for complex searches, especially on custom or poorly-parsed data sources.

![A screenshot of a Splunk query using the regex command to search for field values ending in .exe in the Image field. The query, Image field, and field values are highlighted.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761984387091.svg)