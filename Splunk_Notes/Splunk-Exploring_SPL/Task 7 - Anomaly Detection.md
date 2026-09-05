## Anomaly Detection

Sometimes you might investigate a data set with lots of different events (e.g., VPN logins) and will need to quickly identify **outliers**, the events that look suspicious compared to the others. For example, imagine a data set of 2,000 VPN logins with just four fields: time of the login, username, source IP, and source country. How would you identify logins from unexpected countries, if field statistics don't show any anomalies?

![](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1774320082276.png)

## Detecting Outliers by Country

For a US-based user, logging in from the US is expected, but for an EU-based user, it might be a sign of intrusion. To create aggregated statistics per user, start with the search below. The `eventstats` command is very similar to `stats`, but preserves raw events for further processing; and `where` command is like `search`, but a more powerful. The query may look complex, so you are encouraged to read the descriptions below. After you run the query, you'll see two potentially compromised users:

![](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1774320082246.png)

|Line / Command|Result|
|---|---|
|Line 2: Counts total logins by user|For kbrown user, **logins_by_user=200**|
|Line 3: Counts logins by user and source country|For kbrown and Austria, **logins_by_user_country=1**|
|Line 4: Evaluates frequency of logins per country|For kbrown and Austria, **country_freq=0.005**|
|Line 5: Includes only rare user-country pairs|Note: The sensitivity (0.1) is called the **threshold**|
|Line 6: Shows the outliers as a table|Only 2 outliers out of 2,000 login events!|

In summary, we have found two potentially compromised users: **kbrown**, and another one you'll need for the task. Both of them logged in from the anomalous countries only once, which is a strong signal of either VPN usage or a breach. Check out the query yourself and answer the first two questions from the task:

```c
index=vpnlogs
| eventstats count as logins_by_user by user 
| eventstats count as logins_by_user_country by user src_country 
| eval country_freq=logins_by_user_country/logins_by_user
| where country_freq < 0.1
| table _time user src_ip src_country country_freq
```

## Detecting Outliers by Hour

Following a similar approach, you can hunt for logins during anomalous hours. However, this task is a bit harder, since you need to account for different time zones and different habits of your employees. Some will log in strictly during working hours, while others may log in even at night. To account for this, let's calculate a few variables:

1. `typical_hour`: An average hour when the employee logs in, such as 13:30 UTC
2. `stdev_hour`: How predictable the login hour is, where 0 means the most predictable
    - `stdev_hour=2` means the employee is expected to log in at 13:30 UTC ± 2 hours
3. `zscore`: A number of standard deviations between the observed and typical login hour
    - `zscore=3` means the login hour was x3 anomalous for that specific user

**![](https://cdn-images.tryhackme.com/user-uploads/678ecc92c80aa206339f0f23/room-content/678ecc92c80aa206339f0f23-1774320082620.png)**

In summary, the query identifies anomalous login hours and detects two additional outliers, one of which is **jsmith**. You can see that the typical login hour for that user is around **13:30**, and the deviation for the user is low. However, the observed login was made at **18:30**, which is something worth investigating! Run the query below to find out the second outlier and answer the second question:

```c
index=vpnlogs
| eval hour=tonumber(strftime(_time, "%H")) + tonumber(strftime(_time, "%M"))/60
| eventstats avg(hour) as typical_hour stdev(hour) as stdev_hour by user
| eval zscore=abs(hour - typical_hour) / stdev_hour
| where zscore > 3
| eval hour=round(hour, 2), typical_hour=round(typical_hour, 2)
| eval stdev_hour=round(stdev_hour, 2), zscore=round(zscore, 2)
| table _time user src_ip src_country hour typical_hour stdev_hour zscore
| sort - hour_zscore
```

## ML and Impossible Travel

More advanced detections, such as the [Impossible Travel(opens in new tab)](https://lantern.splunk.com/Security_Use_Cases/Compliance/Running_common_GDPR_compliance_searches/Geographically_improbable_access_detected), are built upon the same basic commands you learned in this room. All you need is SPL knowledge, some math, and threat context, such as IP geolocation from the **iplocation** command or threat intelligence from **lookup** tables. Then, you even play with **fit** and **apply** Splunk commands, which leverage machine learning algorithms to train on your data and improve the detection of future outliers.