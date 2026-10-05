## Protocol Filters

As mentioned in the previous task, Wireshark supports 3000 protocols and allows packet-level investigation by filtering the protocol fields. This task shows the creation and usage of filters against different protocol fields. 

## IP Filters

IP filters help analysts filter the traffic according to the IP level information from the packets (Network layer of the OSI model). This is one of the most commonly used filters in Wireshark. These filters filter network-level information like IP addresses, version, time to live, type of service, flags, and checksum values.

The common filters are shown in the given table.


| Filter                       | Description                                                                                                                                                 |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `ip`                         | Show all IP packets.                                                                                                                                        |
| `ip.addr == 10.10.10.111`    | Show all packets containing IP address 10.10.10.111.                                                                                                        |
| `ip.addr == 10.10.10.0/24`   | Show all packets containing IP addresses from 10.10.10.0/24 subnet.                                                                                         |
| `ip.src == 10.10.10.111`     | Show all packets originated from 10.10.10.111                                                                                                               |
| `ip.dst == 10.10.10.111`     | Show all packets sent to 10.10.10.111                                                                                                                       |
| ip.addr **vs** ip.src/ip.dst | **Note:** The ip.addr filters the traffic without considering the packet direction. The ip.src/ip.dst filters the packet depending on the packet direction. |

![Wireshark - ip filters](https://cdn-images.tryhackme.com/user-uploads/66c44fd9733427ea1181ad58/room-content/66c44fd9733427ea1181ad58-1761586610914.gif)

## TCP and UDP Filters

TCP filters help analysts filter the traffic according to protocol-level information from the packets (Transport layer of the OSI model). These filters filter transport protocol level information like source and destination ports, sequence number, acknowledgement number, windows size, timestamps, flags, length and protocol errors.

|   |   |   |   |
|---|---|---|---|
|Filter|Description|Filter|Expression|
|`tcp.port == 80`|Show all TCP packets with port 80|`udp.port == 53`|Show all UDP packets with port 53|
|`tcp.srcport == 1234`|Show all TCP packets originating from port 1234|`udp.srcport == 1234`|Show all UDP packets originating from port 1234|
|`tcp.dstport == 80`|Show all TCP packets sent to port 80|`udp.dstport == 5353`|Show all UDP packets sent to port 5353|

![Wireshark - tcp and udp filters](https://cdn-images.tryhackme.com/user-uploads/66c44fd9733427ea1181ad58/room-content/66c44fd9733427ea1181ad58-1761586612247.gif)

## Application Level Protocol Filters | HTTP and DNS

Application-level protocol filters help analysts filter the traffic according to application protocol level information from the packets (Application layer of the OSI model ). These filters filter application-specific information, like payload and linked data, depending on the protocol type.

|   |   |   |   |
|---|---|---|---|
|Filter|Description|Filter|Description|
|`http`|Show all HTTP packets|`dns`|Show all DNS packets|
|`http.response.code == 200`|Show all packets with HTTP response code "200"|`dns.flags.response == 0`|Show all DNS requests|
|`http.request.method == "GET"`|Show all HTTP GET requests|`dns.flags.response == 1`|Show all DNS responses|
|`http.request.method == "POST"`|Show all HTTP POST requests|`dns.qry.type == 1`|Show all DNS "A" records|

![Wireshark - http and dns filters](https://cdn-images.tryhackme.com/user-uploads/66c44fd9733427ea1181ad58/room-content/66c44fd9733427ea1181ad58-1761586610894.gif)

## Display Filter Expressions

As mentioned earlier, Wireshark has a built-in option (Display Filter Expression) that stores all supported protocol structures to help analysts create display filters. When an analyst can't recall the required filter for a specific protocol or is unsure about the assignable values for a filter, the Display Filter Expressions menu provides an easy-to-use display filter builder guide. It is available under the **"Analyse --> Display Filter Expression"** menu.

It is impossible to memorise all details of the display filters for each protocol. Each protocol can have different fields and can accept various types of values. The **"Display Filter Expressions"** menu shows all protocol fields, accepted value types (integer or string) and predefined values (if any). Note that it will take time and require practice to master creating filters and learning the protocol filter fields.

![Wireshark - display filter expressions](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/08c2f3592d0b286f784d14407206bee8.png)

Note: The [Wireshark: basics](https://tryhackme.com/room/wiresharkthebasics) introduced the "Colouring Rules" (Task-2). Now you know how to create display filters and filter the event of interest. You can use the **"View --> Coloring Rules"** menu to assign colours to highlight your display filter results.