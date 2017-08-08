## Options

The plugin adds an Options item to the Network Admin Dashboard menu which allows the configuration settings for the module to be viewed and edited.

![LTI Options item page](images/options.gif)

The username scope is used to determine how IDs for users are created within WordPress. To ensure that users can only access the blog for the link in the VLE from which they launched WordPress, the resource link scope should be used. This will create a unique user account in WordPress for each user and each blog. Thus if a user has access to 3 blogs, they will have 3 separate user IDs, one for each blog. If such a stringent authorisation regime is not required, the scope can be relaxed to allow a separate ID to be generated for each context (course) from which a user launches, or a single ID for all launches from the same VLE. If the WordPress instance is only to be used with a single VLE, then an ID can be created without prefixing it with the consumer key. The recommended scope is "resource level" as this ensures that all access controls are managed by the VLE.

## Tool consumers

A tool consumer record should be created for each VLE which is to be allowed to connect to the WordPress instance. The *Add New* option on the plugin menu displayed on the Network Admin Dashboard can be used to create a new tool consumer. Each consumer should be given a name for display within the WordPress Network Admin interface.

![Add Tool Consumer page](images/consumer.gif)

A consumer key and secret is assigned to a tool consumer automatically when it is created; the connection details are summarised on the screen at this time.

![Details for Tool Consumer page](images/details.gif)

The LTI Tool Consumers menu option lists all of the tool consumer records which have been defined. The following details are displayed for each record:

* name given to the tool consumer
* consumer key
* tool consumer name as provided on the last launch (a mouseover also shows the product family and version of the tool consumer from the last launch)
* whether the tool consumer is available for launch requests (to be available a tool consumer must be enabled and the current time must be within any start and end times specified)
* date of last launch request

Records may be edited, enabled/disabled and deleted from the options provided on this page (hover the mouse over a record to display the options). It is also possible to download an XML description of the record which can be used to define the tool in a tool consumer which supports an XML input option. The consumer key and secret are included in the XML using the extension properties for the LTI Building Block for Learn 9. The XML may need a little editing for use with different VLEs.

![Details for Tool Consumer page](images/details.gif)
