## Advanced Filtering

So far, you have learned the basics of packet filtering operations. Now it is time to focus on specific packet details for the event of interest. Besides the operators and expressions covered in the previous room, Wireshark has advanced operators and functions. These advanced filtering options help the analyst conduct an in-depth analysis of an event of interest.  
  

## Filter: "contains"

| Filter          | **contains**                                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| **Type**        | Comparison Operator                                                                                                                          |
| **Description** | Search a value inside packets. It is case-sensitive and provides similar functionality to the "Find" option by focusing on a specific field. |
| **Example**     | Find all "Apache" servers.                                                                                                                   |
| **Workflow**    | List all HTTP packets where packets' "server" field contains the "Apache" keyword.                                                           |
| **Usage**       | `http.server contains "Apache"`                                                                                                              |

![Wireshark - contains operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/fb733f3af660c22a26d44e4087dc38a3.png)

## Filter: "matches"


| Filter      | **matches**                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------------- |
| Type        | Comparison Operator                                                                                           |
| Description | Search a pattern of a regular expression. It is case insensitive, and complex queries have a margin of error. |
| **Example** | Find all .php and .html pages.                                                                                |
| Workflow    | List all  HTTP packets where packets' "host" fields match keywords ".php" or ".html".                         |
| **Usage**   | `http.host matches "\.(php\|html)"`                                                                           |

![Wireshark - matches operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/c7c03c7306f9965b97423f8431a944cb.png)

## Filter: "in"


| Filter      | **in**                                                                         |
| ----------- | ------------------------------------------------------------------------------ |
| Type        | Set Membership                                                                 |
| Description | Search a value or field inside of a specific scope/range.                      |
| Example     | Find all packets that use ports 80, 443 or 8080.                               |
| Workflow    | List all TCP packets where packets' "port" fields have values 80, 443 or 8080. |
| Usage       | `tcp.port in {80 443 8080}`                                                    |

![Wireshark - in operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/db1cac52cf9ff629c21d104834cb689e.png)

## Filter: "upper"


| Filter      | **upper**                                                                                                   |
| ----------- | ----------------------------------------------------------------------------------------------------------- |
| Type        | Function                                                                                                    |
| Description | Convert a string value to uppercase.                                                                        |
| Example     | Find all "APACHE" servers.                                                                                  |
| Workflow    | Convert all  HTTP packets' "server" fields to uppercase and list packets that contain the "APACHE" keyword. |
| Usage       | `upper(http.server) contains "APACHE"`                                                                      |

![Wireshark - upper operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/289b8e6c53ab1adfd894874b7053de75.png)

## Filter: "lower"


| Filter      | **lower**                                                                                                        |
| ----------- | ---------------------------------------------------------------------------------------------------------------- |
| Type        | Function                                                                                                         |
| Description | Convert a string value to lowercase.                                                                             |
| Example     | Find all "apache" servers.                                                                                       |
| Workflow    | Convert all  HTTP packets' "server" fields info to lowercase and list packets that contain the "apache" keyword. |
| **Usage**   | `lower(http.server) contains "apache"`                                                                           |

![Wireshark - lower operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/6cb5da0c3d4b10a3f29f15a193b9ab92.png)

## Filter: "string"


| Filter      | **string**                                                                               |
| ----------- | ---------------------------------------------------------------------------------------- |
| Type        | Function                                                                                 |
| Description | Convert a non-string value to a string.                                                  |
| Example     | Find all frames with odd numbers.                                                        |
| Workflow    | Convert all "frame number" fields to string values, and list frames end with odd values. |
| Usage       | `string(frame.number) matches "[13579]$"`                                                |

![Wireshark - string operator](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/2f67a74f70e2f1a9acdbeee9bddd31d4.png)

## Bookmarks and Filtering Buttons

We've covered different types of filtering options, operators and functions. It is time to create filters and save them as bookmarks and buttons for later usage. As mentioned in the previous task, the filter toolbar has a filter bookmark section to save user-created filters, which helps analysts re-use favourite/complex filters with a couple of clicks. Similar to bookmarks, you can create filter buttons ready to apply with a single click. 

Creating and using bookmarks:

![Wireshark - bookmarks and filtering buttons](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/197e4e319adb4b8a70d7a4ca419bd52f.png)

Creating and using display filter buttons:

![Wireshark - creating a filter button](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/95212f1e231477a046950011715208ab.png)

## Profiles

Wireshark is a multifunctional tool that helps analysts to accomplish in-depth packet analysis. As we covered during the room, multiple preferences need to be configured to analyse a specific event of interest. It is cumbersome to re-change the configuration for each investigation case, which requires a different set of colouring rules and filtering buttons. This is where Wireshark profiles come into play. You can create multiple profiles for different investigation cases and use them accordingly. You can use the **"Edit --> Configuration Profiles"**menu or the**"lower right bottom of the status bar --> Profile"**section to create, modify and change the profile configuration.

![Wireshark - profiles](https://cdn-images.tryhackme.com/user-uploads/6131132af49360005df01ae3/room-content/9254b0bb582c55723327550a68c9a11e.png)