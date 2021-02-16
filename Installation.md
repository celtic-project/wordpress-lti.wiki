The module is installed in the same way as other WordPress modules involving two steps:

1. Add the source files to the WordPress server.
1. Enable the plugin in WordPress.

## Source files

The easiest way to install the source files is to use *composer*:

1. Log into the WordPress server.
1. Navigate to the `wp-content/plugins` directory of the WordPress installation.
1. Run the command `composer create-project celtic/wordpress-lti lti`.

Alternatively the source files and dependencies can be added manually:

1. Extract the source files into a directory named `lti` within the plugins area of your WordPress instance; the source files can be obtained from:
  * this repository; or
  * the `lti.zip` file available from the [project site in OSCELOT](https://github.com/OSCELOT/wordpress-lti).
1. Follow the manual instructions in the [LTI class library documentation](https://github.com/celtic-project/LTI-PHP/wiki/Installation) for installing the LTI library and its dependencies.

Finally, create a `config.php` file for your configuration settings.  You can use the `config-dist.php` file as the basis for this.  The following settings are used:

| Name | Description | Default value |
| ---  | ---         | ---           |
| `LTI_ID_SCOPE_DEFAULT` | Default username scope | None, see below |
| `LTI_LOG_LEVEL` | Logging level to use | Util::LOGLEVEL_NONE |
| `LTI_SIGNATURE_METHOD` | Signature method to use for LTI 1.3 connections | None, see below |
| `LTI_KID` | A random string to identify the signature key value | None |
| `LTI_PRIVATE_KEY` | Private key in PEM format | None |
| `AUTO_ENABLE` | Whether registered platforms should be automatically enabled | False |
| `ENABLE_FOR_DAYS` | The number of days a registered platform should be enabled for | Unlimited |

The default username scope should be one of the following values:
* `3` - Prefix the ID with the consumer key and resource ID
* `2` - Prefix the ID with the consumer key and context ID
* `1` - Prefix an ID with the consumer key
* `0` - Use ID value only

See the *Options* section of the *Administration* page of this documentation for more information.

The log level will determine the detail level of the entries in your PHP log file; it should be one of the following:
* `Util::LOGLEVEL_NONE`
* `Util::LOGLEVEL_ERROR`
* `Util::LOGLEVEL_INFO`
* `Util::LOGLEVEL_DEBUG`

The debug level can be set for connections with specific platforms when it is configure (see the *Adminstration* section of this documentation).

A signature method of `RS256` is recommended as this is the only method required by the IMS specification.

## Enable the plugin

1. Log into WordPress as a network administrator.
1. Navigate to the Network Admin Dashboard.
1. Select the *Network Activate* option on the Plugins page to enable the module.

![Plugins page in the Network Admin Dashboard](images/plugins.png)

Once enabled, the module will automatically create a set of tables in the WordPress database and a new menu option named "LTI Platforms" will appear on the dashboard menu.

## Updating the plugin

If you already have version 1 of the plugin installed, then it is possible to upgrade to version 2 as follows:

1. Remove the files from the existing `plugins/lti` directory.
1. Install the new source files (see above).
1. Log into WordPress as a network administrator.
1. Navigate to the Network Admin Dashboard.
1. Select the *Network Deactivate* option on the Plugins page to disable the module.
1. Select the *Network Activate* option on the Plugins page to enable the module (which will create the new database tables).
1. Migrate the data from the old tables by running the [migration script](sql/wordpress-lti-tables-migrate.sql) (note that the script assumes a table name prefix of `wp_`; edit the file if your system is using a different value).
1. Optionally remove the old database tables; e.g.:
```sql
DROP TABLE wp_lti_user;
DROP TABLE wp_lti_nonce;
DROP TABLE wp_lti_share_key;
DROP TABLE wp_lti_context;
DROP TABLE wp_lti_consumer;
```

## Removing the plugin

To completely remove the plugin from the WordPress installation use the `Network Deactivate` option on the `Plugins` page in the Network Admin Dashboard, and then select the `Delete` option for the plugin.  To permanently remove the data created by the plugin from the WordPress instance, ensure that the following options have been checked before it is deactivated:

* Delete data on uninstall?
* Delete LTI blogs on uninstall?

The latter will remove any blogs created via an LTI link, and the former will then remove the LTI tables from the database and the plugin option settings.

## Dynamic registration

The exchange of details between a platform and a tool to establish an LTI 1.3 connection has the risk of human error, so a process of automatically registering a tool within a platform is available.  At the time of writing, this has only been implemented in Moodle 3.10 and the *saLTIre* test tool pending the public release of the specification.  The endpoint for registration messages is the same as used for other LTI messages (such as launch requests, see above).  By default a source will be created for the platform sending the request, but it will **not** be enabled.  This behaviour can be modified by the adding configuration settings to the `config.php` file (see above); for example:

```
define('AUTO_ENABLE', true);
define('ENABLE_FOR_DAYS', 10);
```

will cause platforms being registered to be enabled for the next 10 days, after which any connection requests will be declined unless it has been updated via the admin interface in WordPress.
