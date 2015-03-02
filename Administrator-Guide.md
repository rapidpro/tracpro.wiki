## System Requirements

 * [PostgreSQL](http://www.postgresql.org/)
 * [Redis](http://redis.io/)
 * [Python 2.7](https://www.python.org/)

## Getting Started

The following steps take you through the process of creating a new organization in TracPro. If you are using your local development installation, then ensure that both the webserver and celery are running.
 
### Creating An Organization

 * Navigate to http://localhost:8000/
 * Login as the superuser
 * Navigate to http://localhost/manage/user/ and add a new administrator user account
 * Navigate to http://localhost/manage/org/ and click _Add_ to create a new organization
 * Include the newly created user as an administrator
 * Use the API token provided by your RapidPro organization. If you don't know it then visit the [API explorer](https://rapidpro.io/api/v1/explorer).
 * Save new org and navigate to http://SUBDOMAIN.localhost:8000/ where SUBDOMAIN is the subdomain of your new organization
 * Login in as the new administrator user

### Configuring An Organization

There won't be much to see until you tell TracPro about which flows and groups to use.

 * Navigate to _Administration_ &rarr; _Polls_ and click _Select_ to select which flows in RapidPro will be used as polls in TracPro
 * Navigate to _Administration_ &rarr; _Reporter Groups_ and click _Select_ to select which contact groups in RapidPro will be used as reporter groups in TracPro
 * Navigate to _Administration_ &rarr; _Regions_ and click _Select_ to select which contact groups in RapidPro will be used as regions in TracPro. This will trigger a fetch of all contacts from those groups.