I recently purchased a Chromebook Pixel after not being satisfied with the new Macbook Pros. Since the ChromeOS doesn't have a local filesystem and a built in command line, setting up EBWiki to run in an online development environment became an option. While there are lots of options for these environments, I chose [Cloud9 IDE Pro](https://c9.io), which gives you a number of private development environments for $19.00 per month.

While the editor and command line aptly fulfill the requirements of a Unix environment, there are some differences worth mentioning. Here's an outline of the installation process to get EBWiki running from the [EBWiki](https://github.com/BOWiki/BOW) respository.

## Create a [Cloud9](https://c9.io/signup) account.

![Cloud9 Create Account Page](https://i.imgur.com/4mR0FxN.png)

Follow the instructions to create an account. After the account is created, log in to the dashboard:

![Cloud9 Dashboard](https://i.imgur.com/LjyNhP6.png?1)

Click on the "Create a New Workspace" square to bring up the Create Workspace screen

![Create a Workspace](https://i.imgur.com/uiTjOZ4.png?1)


## PostgreSQL

First, I needed to configure EBWiki to work with the Cloud9 PostgreSQL database. Cloud9 environments come with Postgres 9.3 installed and EBWiki requires Postgres version 9.4 (for JSON fields), so the first step was to upgrade the server from 9.3 to 9.4. I ran the following command to install a more recent version of PostgreSQL: `sudo apt-get install postgresql-9.4`. In case you have a 9.3 database that you want to explicitly upgrade to 9.4 including data, more detailed instructions are available [here](https://community.c9.io/t/can-we-upgrade-to-postgres-9-4/3897/3).

Once the database was installed, I needed to change the default user configuration in `/etc/postgresql/9.4/main/pg_hba.conf`. The client authentication for the postgres user needed to be changed from `md5` (or whatever value is currently set) to `trust`. When that change is made, the line in the `pg_hba.conf` file should read as follows:

``` 
# Database administrative login by Unix domain socket
local   all             postgres                                trust
```

Next, I ran the new database server by using the command `sudo service postgresql start`. The console returned:

```
 * Starting PostgreSQL 9.4 database server
   ...done.
```


Once the service was up and running, I had to update the [postgres template](https://www.postgresql.org/docs/9.5/static/manage-ag-templatedbs.html) database, which it uses to create a new db when the `CREATE DATABASE` command run. The steps to do so are outlined in this [guide](https://github.com/Aerogami/guides/wiki/Cloud9-workspace-setup-with-Rails-and-Postgresql). 

Once the database template was updated, I then configured `config/database.yml` to use the database's credentials. I added the `user: postgres` line to the development section of the config file.

Once the configuration is properly set up, I created the Rails databases for EBWiki using the `bundle exec rake db:create` command.

## Elasticsearch

The Elasticsearch service runs as a Heroku add-on in staging and production, and ran as a local Elasticsearch service in my Macbook Pro development environment. Note; EBWiki works best with an older version of Elasticsearch (1.7.x to be specific) In order to get Elasticsearch to run on Cloud9, I had to:
* Install Java `sudo apt-get install oracle-java8-installer`
* Download Elasticsearch from https://www.elastic.co/downloads/elasticsearch
* Install Elasticsearch using the command `sudo dpkg -i elasticsearch-1.7.6.deb`
* Configure Elasticsearch to use port 8080 by modifying the Elasticsearch config file using `sudo less /etc/elasticsearch/elasticsearch.yml`. Within that file, set the cluster.name to 'ebwiki' and the http.port to 8080
* Start the elasticsearch service using the command `sudo service elasticsearch start`

## Environment configuration
Rails environmental variables need to be set. The best durable way to do that is to create an `.env` file in the `workspace` directory and fill in the following values from the environment variables section of "Settings" in the "ebwiki-staging" heroku app. Copy the env values listed below into this file
```
AWS_ACCESS_KEY_ID=<INSERTED VALUE>
AWS_SECRET_KEY_ID=<INSERTED VALUE>
MAILCHIMP_API_KEY=<INSERTED VALUE>
MAILCHIMP_LINK=<INSERTED VALUE>
MAILCHIMP_LIST_ID=<INSERTED VALUE>
```

## Redis

## Rails 

## Travis

## Testing
