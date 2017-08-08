The module is installed in the same way as other WordPress modules:

1. extract the source files into a directory named `lti` within the plugins area of your WordPress instance; the source files can be obtained from:
  * the `lti` directory of this repository; or
  * the `lti.zip` file available from the [project site in OSCELOT](https://github.com/OSCELOT/wordpress-lti)
1. log into WordPress as a network administrator;
1. navigate to the Network Admin Dashboard;
1. select the Network Activate option on the Plugins page to enable the module.

![Plugins page in the Network Admin Dashboard](images/plugins.gif)

Once enabled, the module will automatically create a set of tables in the WordPress database and a new menu option named "LTI Tool Consumers" will appear on the dashboard menu.

To completely remove the plugin from the WordPress installation, delete the `plugins/lti` directory and remove the database tables using the following SQL:

```sql
DROP TABLE wp_lti_user;
DROP TABLE wp_lti_nonce;
DROP TABLE wp_lti_share_key;
DROP TABLE wp_lti_context;
DROP TABLE wp_lti_consumer;
```
