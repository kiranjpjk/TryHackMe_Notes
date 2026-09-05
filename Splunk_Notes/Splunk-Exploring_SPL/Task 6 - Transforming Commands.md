[Transforming commands(opens in new tab)](https://help.splunk.com/en/splunk-cloud-platform/search/search-manual/10.0.2503/create-statistical-tables-and-chart-visualizations/about-transforming-commands-and-searches) allow you to change raw event data into useful summaries, statistics, and visualizations. Instead of viewing every individual log, they help analysts aggregate, count, and analyze patterns across many events. Searches that utilize transforming commands are referred to as transforming searches in Splunk.

## General Transformational Commands

|Command|Example|Explanation|
|---|---|---|
|top|`index=windowslogs \| top User limit=5`|Returns the ten most frequent values of the field specified. A numerical value can be included with `limit=` to reduce or expand the results|
|rare|`index=windowslogs \| rare User limit=5`|Returns the ten least frequent values of the field specified. A numerical value can be included with `limit=` to reduce or expand the results|

**Highlight**

You can use the [highlight(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/highlight) command to visually mark the chosen field values when viewing raw log data. In the example below, we can use the following query to highlight the terms specified. Remember to change the view format from `List` to `Raw` to view the results.

```c
index=windowslogs | highlight User EventID Image "Process accessed"
```

![A screenshot of a Splunk query using the highlight command to highlight fields and keywords.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986974380.svg)

**Stats**

The [stats(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/stats) command is a powerful tool in Splunk. It allows you to calculate statistics, such as counts, sums, and averages, of fields within your search results. This can be useful when summarizing large volumes of data to identify trends or anomalies. The table below covers some standard `stats` functions.

|Command Function|Example|Explanation|
|---|---|---|
|Average|`stats avg(ProcessCount)`|Calculates the average value of the chosen field|
|Max|`stats max(Price)`|Returns the maximum value of the chosen field|
|Min|`stats min(UserAge)`|Returns the minimum value of the chosen field|
|Sum|`stats sum(Cost)`|Returns the sum of the chosen field values|
|Count|`stats count by SourceIp`|Returns the number of occurrences of the chosen field|

You can try the `stats` command with the example below, which returns the total number of occurrences for each `EventID` and displays them in ascending order.

```c
index=windowslogs | stats count by EventID | sort EventID
```

![A screenshot of a Splunk query using the stats and sort commands.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986963935.svg)

**Chart**

The [chart(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/chart) command returns your search results in a table, which you can then use to create helpful visualizations. This command utilizes many of the same functions as `stats`. Let's give it a shot to visualize the `count` of events containing the `User` field with this query.

```c
index=windowslogs | chart count by User
```

![A screenshot of a Splunk query using the chart command.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986964932.svg)

**Timechart**

The [timechart(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/timechart) command is used to visualize how data changes over time. It is beneficial for spotting trends, peaks, and anomalies in your log data. In the example below, we use `timechart` to track process activity over time. The following query removes any NULL `Image` field values and creates a time-based area chart showing the top five most frequently occurring process images within 30-minute intervals.

```c
index=windowslogs Image!="" | timechart span=30m count by Image limit=5
```

![A screenshot of a Splunk query using the timechart command.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986963771.svg)

## Data Enrichment and Field Manipulation

**IP Location**

You can use the [iplocation(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/iplocation) command to enrich your search results with geographic information about IP addresses. It uses Splunk's built-in geolocation tables to add fields such as `City`, `Region`, and `Country`. Try it out with the query below.

```c
index=windowslogs | iplocation SourceIp | stats count by Country
```

![A screenshot of a Splunk query using the iplocation and stats command.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986993701.svg)

**Lookup**

Similarly, [lookup(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/lookup) is used to enrich events using external data sources. It matches a field in your search to a corresponding field in a `CSV` file or lookup table. In this example, a `CSV` was created that associates the `Hostname` field with an employee role signified by `UserRole`.

```c
index=windowslogs
| lookup user_roles Hostname OUTPUT UserRole
| stats count by Hostname UserRole
```

![A screenshot of a Splunk query using the lookup and stats commands.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986963613.svg)

**Eval**

The [eval(opens in new tab)](https://help.splunk.com/en/splunk-enterprise/spl-search-reference/9.0/search-commands/eval) command is one of the most versatile tools in Splunk. It allows you to create new fields, modify existing ones, and perform calculations directly within your searches. It can be used to make data more readable and prepare fields for use in visualizations. In the example below, we created a new field called `LogonTypeDesc` to give a more descriptive name to numeric `LogonType` values.

```c
index=windowslogs
| eval LogonTypeDesc = case(LogonType == 3, "Network Logon", LogonType == 5, "Service")
| stats count by LogonType LogonTypeDesc
```

The query assigns:

- Network Logon when `LogonType` is 3
- Service when `LogonType` is 5

![A screenshot of a Splunk query using the eval and stats commands.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761986963855.svg)