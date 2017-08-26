#Running WordPress on Google App Engine

##Basic procedures please read

[Google App Engine for PHP](https://github.com/GoogleCloudPlatform/php-docs-samples/tree/master/appengine/wordpress)

[Hosting WordPress in the App Engine Flexible Environment](https://cloud.google.com/php/tutorials/wordpress-app-engine-flexible)

Local environment Debian 9.1

First install all the prerequisites

Install Composer

Create a new Cloud Project on Developers Console

Enable Billing on that project

Create App Engine default bucket at App Engine Setting Page(Now the default bucket is created for you by defauly)

Install Google Cloud SDK(**<--Note this**)

When install Google Cloud SDK, please follow https://cloud.google.com/sdk/downloads#versioned.
Then the Google PHP SDK is more easily to be downloaded, or you have to build Google PHP SDK manually.

# Prepare the local database
Install MySQL
Create a database for WordPress
Create a user and grant the user all the privileges for the database
    create user 'USERNAME'@'%' identified by 'PASSWORD';
    GRANT ALL ON wp.* TO 'cmwang'@'%';
Flush the privileges
    FLUSH PRIVILEGES;
Exit MySQL
    EXIT;

Now get the local WordPress to run.

**Clone the repository**

    $ git clone https://github.com/GoogleCloudPlatform/php-docs-samples.git.

I clone this repository in my home directory.

**Go to the directory**

    $ cd php-docs-samples/appengine/wordpress

**Install the dependencies**

    $ composer install

**Run the helper script**

    $ php wordpress-helper.php setup -n \
        -d ./wordpress-project \
        --db_instance=tutorial-sql-instance \
        --db_name=tutorialdb \
        --db_user=tutorial-user \
        -p [YOUR_PROJECT_ID] \
        --db_password=[YOUR_DATABASE_PASSWORD]

The helper script can be run in an interactive mode.

Run the local WordPress
    $ vendor/bin/wp(.bat) server --path=wordpress
php wordpress-helper.php setup

## Create a specific configuration for gcloud
Use `gcloud init` to interactively create a specific configuration for your google cloud project

Choose the **database name** carefully.  I use the same database name locally and on the google cloud.

The user names for the WordPress on Google Cloud SQL and the local database are the same.

The reason is explained below

Create a 2nd MySQL server instance in google cloud

There are two types of MySQL server instances, the 1st and 2nd generations.
 
A 2nd generation of MySQL ver 5.6 and 5.7 confirmed that can be used in GAE.

Choose the 2nd generation MySQL 5.7 with a proper scale.

Databases and users can be created on Google Cloud.

An alternative way to create databases and users is to use cloud_sql_proxy.

[Install cloud_sql_proxy](https://cloud.google.com/sql/docs/mysql-connect-proxy#install)

A service account should be created for cloud_sql_proxy to connect to the Cloud SQL instance.

[Create service account for Cloud SQL](https://cloud.google.com/appengine/docs/standard/php/cloud-sql/#setting-up)

Before using the cloud_sql_proxy, the local mysqld must be stopped.

    sudo service mysqld stop

Connect to Cloud SQL

INSTANCE CONNECTION NAME can be found in Instance details

    ./cloud_sql_proxy \
        -dir /tmp/cloudsql \
        -instances=[INSTANCE CONNECTION NAME]=tcp:3306 \
        -credential_file=[CREDENTIAL_FILE_CREATED_IN_SERVICE_ACCOUNT_SECTION]

Enable Cloud SQL Administration API by visiting https://console.developers.google.com/apis/api/sqladmin.googleapis.com/overview?project=[PROJECT_ID]. 

After connect to the cloud Cloud server, open another terminal window and run the command below to connect to Cloud SQL instance

    mysql -h 127.0.0.1 -u cmwang -p

Use the same steps for creating the local databases and users to create databases and users on Google Cloud SQL.

Keep connection of cloud_sql_proxy, WordPress installation can be done by
    wp core install \
        --url=stage.cottageclothing.biz \
        --title='Site Title' \
        --admin_user='USER NAME' \
        --admin_password='PASSWORD' \
        --admin_email='USER EMAIL' \
        --skip-email \
        --path=PATH_TO_WORDPRESS




