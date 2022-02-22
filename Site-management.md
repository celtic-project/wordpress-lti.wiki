A new blog (site) can be added to a course by simply adding an instance of the LTI WordPress tool (see instructions for the VLE being used) and following the link. The plugin uses the following role mappings:

| LTI Role | Multisite WordPress Role | Non-multisite WordPress Role |
| --- | --- | --- |
| Learner | Author | Author |
| Instructor<br />TeachingAssistant<br />ContentDeveloper	| Administrator | Editor |
| Administrator | Administrator | Administrator |
| None of the above roles (including no role) | Subscriber | Subscriber |

These mappings can be changed on the *Settings* page.

Note: The LTI roles are all context-level roles, except that the *Administrator* role is also accepted from the System and Institution levels. If a user has LTI roles which would map to both *Author* and *Administrator* (e.g. both *Learner* and *TeachingAssistant*) they are assigned the former WordPress role. Any user given the WordPress site role of *Administrator* or *Editor* will have additional menu items added to the *Site Admin* page which are described below.

## Membership synchronisation

If the LTI link added to the VLE supports a memberships service then a *Sync Enrolments* option will appear on the Users menu of the blog dashboard, or at the top level if this menu is not available. Using this option allows the list of users registered for the blog to be synchronised with the users enrolled in the course in the VLE.

![Membership synchronisation page](images/sync1.gif)

## Share keys

When using a multisite instance of WordPresss, it is possible to have more than one link from one or more VLEs share the same blog in WordPress by issuing a share key to each. The share key is a value which should be added as a custom parameter to the link and will ensure that, rather than accessing a blog specific to that link, users will be redirected to the shared blog. Each link sharing a blog should be issued with its own share key. Share keys may be set to be approved automatically on first use, or it may be left to be approved from the Site Admin page once it has been setup in the other link.

![Add Share Key page](images/sharekey.gif)

The share key is sent by email to the instructor for the course containing the link with the details being displayed on a confirmation page.

![Share This Site page](images/shared.gif)

The share keys page lists all the activated share keys for a site. They may be activated/suspended and deleted using the options provided.

![LTI Share Keys page](images/sharekeys.gif)
