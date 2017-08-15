Basic procedure please read 
https://github.com/GoogleCloudPlatform/php-docs-samples/tree/master/appengine/wordpress
https://cloud.google.com/php/tutorials/wordpress-app-engine-flexible

Local environment Debian 9.1

However, the above document for running WordPress on GAE may not be up to date.
Some research is made and recorded in this project.
There are two types of MySQL server instances.
A 2nd generation of MySQL ver 5.6 is confirmed that can be used in GAE.
A 2nd generation of MySQL ver 5.7 is confirmed that can be used in GAE.

Before using the cloud_sql_proxy, the local mysqld must be stopped.
    sudo service mysqld stop
After connect to the cloud sql server, open another terminal to do things.

**Create a user**
create user 'wp'@'%' identified by 'PASSWORD';
**Grant all privilege to above user**
GRANT ALL ON wp.* TO 'cmwang'@'%';
FLUSH PRIVILEGES;

