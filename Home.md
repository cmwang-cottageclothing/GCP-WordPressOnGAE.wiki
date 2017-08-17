**Basic procedure please read**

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

#Prepare the local database#
Install MySQL
Create a database for WordPress
Create a user and grant the user all the privileges for the database
Flush the privileges
 

Now get the local WordPress to run.

**Clone the repository**

    git clone https://github.com/GoogleCloudPlatform/php-docs-samples.git.

I clone this repository in my home directory.

**Go to the directory**

    cd php-docs-samples/appengine/wordpress

**Install the dependencies**

    composer install

**Run the helper script**

    php wordpress-helper.php setup -n \
    -d ./wordpress-project \
    --db_instance=tutorial-sql-instance \
    --db_name=tutorialdb \
    --db_user=tutorial-user \
    -p [YOUR_PROJECT_ID] \
    --db_password=[YOUR_DATABASE_PASSWORD]

The helper script can be run in an interactive mode.

php wordpress-helper.php setup

Use gcloud init to interactively create a specific configuration for your google cloud project

Choose the database name carefully.  I use the same database name locally and on the google cloud

Create a 2nd MySQL server instance in google cloud

There are two types of MySQL server instances the 1st and 2nd generation.
 
A 2nd generation of MySQL ver 5.6 is confirmed that can be used in GAE.

A 2nd generation of MySQL ver 5.7 is confirmed that can be used in GAE.

Click the SQL tab in Google Cloud Platform

Choose the 2nd generation MySQL 5.7 with the smallest scale.

Before using the cloud_sql_proxy, the local mysqld must be stopped.
    sudo service mysqld stop
After connect to the cloud sql server, open another terminal to do things.

**Create a user**
create user 'wp'@'%' identified by 'PASSWORD';
**Grant all privilege to above user**
GRANT ALL ON wp.* TO 'cmwang'@'%';
FLUSH PRIVILEGES;

