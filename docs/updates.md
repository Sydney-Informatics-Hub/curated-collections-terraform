# Updates

![Diagram of the update process](updates_v2.drawio.png)

The diagram shows how software updates will be managed with the new multi-tenant setup.

Updates are in two categories:

* security updates - these are at the level of the container operating system and web server
* distribution updates - these at the level of Omeka S and its installed modules, and require the update to be kept in sync with the database.
 
Security updates, in most cases, will not affect the application layer, and can be applied relatively quickly by pulling updated images from Harbor and restarting containers in place.

Distribution updates are more complex, as the Omeka S and database images need to be kept in sync, and some updates may require database migrations.

For distribution updates, a new staging stack will be deployed with the migrated database and update images, and automated testing will be used to ensure that:

* all Omeka S items in the old instance are available in the new instance
* specialised site visualisations like maps are still working

In 2027, security and distribution updates will be run quarterly (exact dates to be scheduled in early 2027)

* March
* June
* September
* December

A mailing list (hosted at USyd) will be established to notify users of both scheduled and unscheduled updates.
