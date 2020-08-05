The module is installed in the same way as other WordPress modules involving two steps:

1. Add the source files to the WordPress server.
1. Enable the plugin in WordPress.

## Source files

The easiest way to install the source files is to use *composer*:

1. Log into the WordPress server.
1. Navigate to the `wp-content/plugins` directory of the WordPress installation.
1. Run the command `composer create-project celtic\wordpress-lti lti`.

Alternatively the source files and dependencies can be added manually:

1. Extract the source files into a directory named `lti` within the plugins area of your WordPress instance; the source files can be obtained from:
  * this repository; or
  * the `lti.zip` file available from the [project site in OSCELOT](https://github.com/OSCELOT/wordpress-lti).
1. Follow the manual instructions in the [LTI class library documentation](https://github.com/celtic-project/LTI-PHP/wiki/Installation) for installing the LTI library and its dependencies.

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

To completely remove the plugin from the WordPress installation, delete the `plugins/lti` directory and remove the database tables using the following SQL:

```sql
DROP TABLE wp_lti2_user_result;
DROP TABLE wp_lti2_access_token;
DROP TABLE wp_lti2_nonce;
DROP TABLE wp_lti2_share_key;
DROP TABLE wp_lti2_resource_link;
DROP TABLE wp_lti2_context;
DROP TABLE wp_lti2_consumer;
```
