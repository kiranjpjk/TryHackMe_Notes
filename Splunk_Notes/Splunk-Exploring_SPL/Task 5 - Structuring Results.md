The Search Processing Language (SPL) provides further commands that help organize and structure your search results. When working with log data, raw search results can be overwhelming, and some events may contain fields that may not be relevant to your investigation. SPL commands enable you to filter, order, and format these results, allowing you to focus on the most important information. 

## Table Command

The [table(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/table) command allows you to select only the fields you are interested in viewing and displays them in a clean, readable format. This is especially useful when building timelines, investigating specific hosts or users, or comparing multiple fields. This query will create a table out of named fields and organize them by timestamp. Use the `table` command to answer the first question.

```c
index=windowslogs | table _time EventID Hostname SourceName
```

![A screenshot of a Splunk query using the table command to build a time table. The query and output table are highlighted.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761985298536.svg)

## Useful Structuring Commands

Other commands can be used alone or combined with `table` to hone in on the data you're really interested in. Let's look at some examples in the table below.

|Command|Example|Explanation|
|---|---|---|
|`head`|`index=windowslogs \| head 20`|Returns the first (newest) 20 events. Useful to speed up the search if you don't need complete results|
|`tail`|`index=windowslogs \| tail 20`|Returns the last (oldest) 10 events. Useful to speed up the search if you don't need complete results|
|`sort`|`index=windowslogs \| sort User`|This will sort the logs in alphabetical order based on the field `User`|
|`reverse`|`index=windowslogs \| reverse`|This command reverses the order of events (descending order)|

## Timelining With Table

The `table` command can be used to create timelines that help analysts visualize how events unfolded. By organizing key fields, we can reconstruct the sequence of actions that occurred on a system. For example, we can list all actions happening on the `Salena.Adam` host in a chronological order, and then exclude system noise or add additional columns, if required.

```c
index = windowslogs Hostname = Salena.Adam
| table _time Hostname EventID Category
| reverse
```

![A screenshot of a Splunk query using the table and reverse commands to correlate logon events between Sysmon and Windows Security events. The query and output table are highlighted.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761985100862.svg)

## Subsearches

Imagine you are reviewing Sysmon process creation events and want to understand their logon context: did a process originate from a remote session (**LogonType 3/10**) or a service (**LogonType 5**)? Sysmon doesn't log the **LogonType** field, so you need to correlate across two data sources: Sysmon ID **1** for the process creation, and Security ID **4624** for the logon context. The **LogonId** field, present in both, is your link between them:

1. You get the **Image,** **User**, **LogonId** from the original Sysmon event (EventID=1)
2. Using **LogonId** field, you find the corresponding Logon event (EventID=4624)
3. You get the **LogonType** and **IpAddress** from the corresponding Logon event

With Splunk [subsearches(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/get-started/search-tutorial/10.2/part-4-searching-the-tutorial-data/use-a-subsearch) and `join` keyword, you can correlate across multiple data sources within one search, and, for our example, build a unified tablecontaining both process and logon details:

![](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1774300953756.png)

```c
index=windowslogs EventID=1
| join LogonId
    [ search index=windowslogs EventID=4624
    | rename TargetLogonId as LogonId
    | fields LogonId LogonType IpAddress]
| table _time Image User LogonType IpAddress
```

Let's unwrap the query above step by step:

|   |   |
|---|---|
|The subsearch within `[ ... ]` is executed|- It starts from a simple search (note the **search** command at the beginning)<br>- It renames the field from **TargetLogonId** to **LogonId** to match Sysmon naming<br>- Splunk saves (**LogonId**, **LogonType**, **IpAddress**) tuples in a temporary lookup|
|The main search is executed|- It finds all Sysmon events matching the EventID=1 query<br>- Within each Sysmon event, it looks for the **LogonId** field<br>- If Sysmon **LogonId** matches some of the subsearch results,  <br>    Splunk adds the **LogonType** and **IpAddress** to the main result|

Overall, Splunk subsearches are extremely powerful, but also don't perform very well on large data sets. Most of subsearch queries can be replaced with a more-performant stats and eval command, that you will learn in the following task. Still, if you ever need need to enrich data source **A** with fields from data source **B**, try using **subsearch** + **join** combination!