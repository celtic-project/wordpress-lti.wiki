## Settings

The plugin adds an *LTI Platforms* item to the Admin Dashboard menu with sub-menu items of *Add New* and *Settings* (see below).  These items appear for all users who have the *manage_options* (or *manage_network_options* for multisite installations) capability.  This capability can be overridden by using the *lti_tool_admin_menu_page_capability* filter; for example, the following code changes the capability used to be *activate_plugins*:

```
function lti_tool_filter_admin_menu_page_capability($capability)
{
    return 'activate_plugins';
}

add_filter('lti_tool_admin_menu_page_capability', 'lti_tool_filter_admin_menu_page_capability', 10, 1);
```

The *Settings* menu item allows the configuration options for the module to be viewed and edited.

![LTI Settings item page](images/settings.png)

The username scope is used to determine how IDs for users are created within WordPress. To ensure that users can only access the blog for the link in the VLE from which they launched WordPress, the resource link scope should be used. This will create a unique user account in WordPress for each user and each blog. Thus if a user has access to 3 blogs, they will have 3 separate user IDs, one for each blog. If such a stringent authorisation regime is not required, the scope can be relaxed to allow a separate ID to be generated for each context (course) from which a user launches, or a single ID for all launches from the same VLE. If the WordPress instance is only to be used with a single VLE, then an ID can be created without prefixing it with the consumer key. For multisite instances of WordPress, the recommended scope is "resource level" as this ensures that all access controls are managed by the VLE., but WordPress only supports usernames of up to 60 characters, so this may not be possible if your VLE has long ID values.  For non-multisite instances of WordPress the global settings is recommended to ensure that usernames for different platforms cannot clash.

The *Accept custom parameters in launch URL?* option allows custom parameters to be passed via the query string of the message URL.  This feature can be useful for extensions of this plugin which depend upon custom parameters, as some LTI platforms do not make it easy to include ones specific to a resource link in the message body.  Using this option overcomes this by accepting them from the message URL.  For example, the following message URL is equivalent to sending a custom parameter named `debug` with a value of `true`:

```
https://mywordpress.site/?lti-tool&custom_debug=true
```

Note that if a custom parameter is included in both the message body and the message URL, the value of the former will be used.

The log level will determine the detail level of the entries in your PHP log file; it should be one of the following:

* No logging
* Log errors only
* Log error and information messages
* Log all messages

The last option can be set for connections with specific platforms when it is configured (see below).

The role mapping is the default for all platforms.  This can be overridden when configuring each platform (see below).

For LTI 1.3 connections, a signature method of `RS256` is recommended as this is the only method required to be supported by the 1EdTech specification.

## Platforms

A platform record should be created for each VLE which is to be allowed to connect to the WordPress instance. The *Add New* option on the plugin menu displayed on the Network Admin Dashboard can be used to create a new platform. Each platform should be given a name for display within the WordPress Network Admin interface.  The other settings are all optional:

* *Protected* - check this box to limit use to a single platform.
* *Enabled* - check the box to allow this platform to connect to WordPress.
* *Enable from* - enter a date and time from which connections are to be allowed.
* *Enable until* - enter a date and time until which connections are to be allowed.
* *Username format* - select the scope to be applied to usernames for this platform (see above).
* *Debug mode* - check this box to use debug-level logging for connections from this platform.
* *Roles* - use these options to override the default role mapping (see above) for connections from this platform.
* *LTI 1.3 Configuration* - enter these details provided by the platform when using LTI 1.3 for connections; the *Authorization server ID* may not apply to all platforms and only one of a *Public keyset URL* and *Public key* is necessary.

![Add Platform page](images/platform.png)

A consumer key and secret is assigned to a tool consumer automatically when it is created; the connection details are summarised on the screen at this time.

![Details for Tool Consumer page](images/details.png)

The LTI Platforms menu option lists all of the platform records which have been defined. The following details are displayed for each record:

* name given to the platform
* consumer key
* tool consumer name as provided on the last launch (a mouseover also shows the product family and version of the tool consumer from the last launch)
* whether the platform is available for launch requests (to be available a tool consumer must be enabled and the current time must be within any start and end times specified)
* whether debug-level logging is enabled
* date of last launch request

Records may be edited, enabled/disabled and deleted from the options provided on this page (hover the mouse over a record to display the options). It is also possible to download an XML description of the record which can be used to define the tool in a platform which supports the 1EdTech XML input option. The consumer key and secret are included in the XML using the extension properties for the LTI Building Block for Blackboard Learn. The XML may need a little editing for use with different VLEs.

![Details for Platform page](images/platforms.png)

### Configuring platforms

For versions of LTI before version 1.3, a platform will need to be given the following information:

* launch URL
* consumer key
* secret

The launch URL is shown at the top of the *Platforms* page, the consumer key is displayed in the second column of the list of platforms and the secret can be displayed by editing the record for the platform.

For convenience, a 1EdTech-compliant XML file containing this configuration information can be downloaded by using the *XML* option for the platform.  This can be used, for example, when configuring the tool in the open source building block for Blackboard Learn.  Canvas platforms use a proprietary version of this XML format and can be configured using the XML configuration URL given at the top of the *Platforms* page.

For LTI 1.3 a platform must be given the following information:

* Initiate login URL
* Redirection URI
* Public keyset URL

The values for these are displayed at the top of the *Platforms* page; the first two have the same value.  (Note that the consumer key and secret are not used for LTI 1.3 connections.)

An icon for WordPress can be referenced by adding `&icon` to the launch URL.

For convenience, Canvas platforms can be configured using the JSON configuration URL given at the top of the *Platforms* page.

For all versions of LTI, the plugin will seek to use the LTI Membership service, either the Basic Outcomes service or the Score publish service, and the Tool Settings service if they are made available by the platform.

## Dynamic registration

The exchange of details between a platform and a tool to establish an LTI 1.3 connection has the risk of human error, so a process of automatically registering a tool within a platform is available.  The endpoint for registration messages is the same as used for other LTI messages (such as launch requests, see above).  By default a source will be created for the platform sending the request, but it will **not** be enabled.  This behaviour can be modified changing the following dynamic registration options:

* Auto enable?
* Period to auto enable for

For example, check the first option and setting the second to 1 week will cause platforms being registered to be enabled for the next 7 days, after which any connection requests will be declined unless it has been updated via the admin interface in WordPress.
