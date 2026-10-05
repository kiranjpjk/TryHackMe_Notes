## Packet Filtering

In the previous room ([Wireshark: The Basics](https://tryhackme.com/room/wiresharkthebasics)), we covered packet filtering and how to filter packets without using queries. In this room, we will use queries to filter packets. As mentioned earlier, there are two types of filters in Wireshark. While both use similar syntax, they are used for different purposes. Let's remember the difference between these two categories.

|   |   |
|---|---|
|**Capture Filters**|This type of filter is used to save only a specific part of the traffic. It is set before capturing traffic and not changeable during the capture.|
|**Display Filters**|This type of filter is used to investigate packets by reducing the number of visible packets, and it is changeable during the capture.|

**Note:** You cannot use the display filter expressions for capturing traffic and vice versa.

The typical use case is capturing everything and filtering the packets according to the event of interest. Only experienced professionals use capture filters and sniff traffic. This is why Wireshark supports more protocol types in display filters. Please ensure you thoroughly learn how to use capture filters before using them in a live environment. Remember, you cannot capture the event of interest if your capture filter is not matching the specific traffic pattern you are looking for.

## Capture Filter Syntax

These filters use byte offsets hex values and masks with boolean operators, and it is not easy to understand/predict the filter's purpose at first glance. The base syntax is explained below:

- **Scope:** host, net, port and portrange.
- **Direction:** src, dst, src or dst, src and dst,
- **Protocol:** ether, wlan, ip, ip6, arp, rarp, tcp and udp.
- **Sample filter to capture port 80 traffic:** `tcp port 80`

You can read more on capture filter syntax from [here(opens in new tab)](https://www.wireshark.org/docs/man-pages/pcap-filter.html) and [here(opens in new tab)](https://gitlab.com/wireshark/wireshark/-/wikis/CaptureFilters#useful-filters). A quick reference is available under the **"Capture --> Capture Filters"** menu.

![Wireshark - capture filters](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/50a3e8a1cce46524f6de3ea14efd99e2.png)

## Display Filter Syntax

This is Wireshark's most powerful feature. It supports 3000 protocols and allows conducting packet-level searches under the protocol breakdown. The official "[Display Filter Reference(opens in new tab)](https://www.wireshark.org/docs/dfref/)" provides all supported protocols breakdown for filtering.

- **Sample filter to capture port 80 traffic:** `tcp.port == 80`

Wireshark has a built-in option (Display Filter Expression) that stores all supported protocol structures to help analysts create display filters. We will cover the "Display Filter Expression" menu later. Now let's understand the fundamentals of the display filter operations. A quick reference is available under the **"Analyse --> Display Filters"** menu.

![Wireshark - display filters](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/aa2ca30ccfff2d7eba16d031f0ab1f38.png)

## Comparison Operators

You can create display filters by using different comparison operators to find the event of interest. The primary operators are shown in the table below.

|   |   |   |   |
|---|---|---|---|
|**English**|**C-Like**|**Description**|**Example**|
|eq|==|Equal|`ip.src == 10.10.10.100`|
|ne|!=|Not equal|`ip.src != 10.10.10.100`|
|gt|>|Greater than|`ip.ttl > 250`|
|lt|<|Less Than|`ip.ttl < 10`|
|ge|>=|Greater than or equal to|`ip.ttl >= 0xFA`|
|le|<=|Less than or equal to|`ip.ttl <= 0xA`|

**Note:** Wireshark supports decimal and hexadecimal values in filtering. You can use any format you want according to the search you will conduct.

## Logical Expressions

Wireshark supports boolean syntax. You can create display filters by using logical operators as well.

|   |   |   |   |
|---|---|---|---|
|**English**|**C-Like**|**Description**|**Example**|
|and|&&|Logical AND|`(ip.src == 10.10.10.100) AND (ip.src == 10.10.10.111)`|
|or|\||Logical OR|`(ip.src == 10.10.10.100) OR (ip.src == 10.10.10.111)`|
|not|!|Logical NOT|`!(ip.src == 10.10.10.222)`<br><br>**Note:** Usage of `!=value` is deprecated; using it could provide inconsistent results. Using the `!(value)` style is suggested for more consistent results.|

## Packet Filter Toolbar

The filter toolbar is where you create and apply your display filters. It is a smart toolbar that helps you create valid display filters with ease. Before starting to filter packets, here are a few tips:

- Packet filters are defined in lowercase.
- Packet filters have an autocomplete feature to break down protocol details, and each detail is represented by a "dot".
- Packet filters have a three-colour representation explained below.

|   |   |
|---|---|
|**Green**|Valid filter|
|**Red**|Invalid filter|
|**Yellow**|Warning filter. This filter works, but it is unreliable, and it is suggested to change it with a valid filter.|

![Wireshark - filter colours](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/98be05db82a2b7a2fd449c2155512f87.png)

Filter toolbar features are shown below.

![Wireshark - toolbar features](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/b929ceb69199b99071fa95ce11d8ca44.png)  

We've covered lots of principles and syntax. Let's put these into practice and start filtering packets in the next task.