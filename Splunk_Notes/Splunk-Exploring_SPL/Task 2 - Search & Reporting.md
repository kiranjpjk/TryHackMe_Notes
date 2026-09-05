Splunk's **Search & Reporting App** is the default interface used for searching and analyzing data on the Splunk home page. It has various functionalities that assist analysts in improving the search experience.

Upon accessing the app, we discover several key functionalities.

1. **Search Head**: Where analysts put the queies to filter or aggregate log data
2. **Time Picker**: Provides multiple options to select the timeframe of your search
3. **Search History**: Saves Splunk's search queries that have previously been used
4. **Data Summary**: Provides a summary of the hosts, sources, and sourcetypes available

Take a look through the search history in your Splunk instance and begin by answering the first question.

![A screenshot of the Splunk Search & Reporting App highlighting the search head, time duration picker, search history, and data summary.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761637957195.svg)

## Your First Search

In this room, we will be working with the `windowslogs` index, where index is like a Splunk database or container for organizing the data. You can proceed by submitting your first query using the search function and setting the time range to `All time`.

![A screenshot of the query index=windowslogs using the Splunk search head. The query and All time range are highlighted.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761982351687.svg)

|   |
|---|
|**Note**: Both `index=windowslogs` and `index = windowslogs` are valid syntax in Splunk.|

## Fields Sidebar

The Field Sidebar can be found on the left panel of Splunk search. This sidebar features two sections: one displays selected fields, and the other highlights interesting fields. It also provides quick results, including top values and raw values for each field.

1. **Selected Fields**: The default extracted fields. You can select other fields by clicking them and toggling `Selected`
2. **Interesting Fields**: Pulls all the interesting fields it finds and displays them in the left panel to further explore
3. **Numeric Fields** `#`: This symbol represents fields that contain numerical values
4. **Alpha-numeric Fields** `α`: The alpha symbol represents fields that contain strings (text values)
5. **Count**: The number of events containing the listed field
6. **More available fields**: If more fields are available, they can be accessed and selected here

![A screenshot of the Splunk fields sidebar highlighting selected fields, interesting fields, numeric value fields, alpha-numeric value fields, field count, and more available fields. The selected: yes/no option for the AccountName field is also highlighted.](https://cdn-images.tryhackme.com/user-uploads/616945d482ef350052080da1/room-content/616945d482ef350052080da1-1761637958326.svg)