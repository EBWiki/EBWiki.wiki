I recently purchased a Chromebook Pixel after not being satisfied with the new Macbook Pros. One consequence of this is that the development environment changes from the local filesystem to a remote environment elsewhere. While there are lots of options for these environments, I chose [Cloud9 IDE Pro](https://c9.io), which gives you a number of private development environments for $19.00 per month.

In order to modify the existing app to work on Cloud9, I had to make some configuration changes to the Rails app.

## PostgreSQL

First, I need to configure EB Wiki to work with the Cloud9 PostgresQL database. I installed a recent version of the PostgreSQL database with the command `sudo apt-get install postgresql-9.4`. More detailed instructions on upgrading from Postgres from 9.3 to 9.4 are available [here](https://community.c9.io/t/can-we-upgrade-to-postgres-9-4/3897/3).

Once the database was installed, I needed to change the default user configuration in `/etc/postgresql/9.4/main/pg_hba.conf`. The client authentication for the postgres user needed to be changed from `md5` (or whatever value is currently set) to `trust`. When that change is made, the line in the `pg_hba.conf` file should read as follows:

``` 
# Database administrative login by Unix domain socket
local   all             postgres                                trust
```

The next step is to run the database by using the command `sudo service postgresql start`. The console should return:

```
 * Starting PostgreSQL 9.4 database server
   ...done.
```


Once the service is started, the postgres template needs to be updated. The steps to do so are outlined in this [guide](https://github.com/Aerogami/guides/wiki/Cloud9-workspace-setup-with-Rails-and-Postgresql). 

The next step is to configure `config/database.yml` to use the database's credentials. I added the `user: postgres` line to the development section of the config file.

Once the configuration is properly set up, we can create the database for EBWiki. Running `bundle exec rake db:create` should create the database.

## Elasticsearch

The Elasticsearch service runs as a Heroku add-on in staging and production, and ran as a local Elasticsearch service in my Macbook Pro development environment. Note; EBWiki works best with an older version of Elasticsearch (1.7.x to be specific) In order to get Elasticsearch to run on Cloud9, I had to:
* Install Java `sudo apt-get install oracle-java8-installer`
* Download Elasticsearch from https://www.elastic.co/downloads/elasticsearch
* Install Elasticsearch using the command `sudo dpkg -i elasticsearch-1.7.6.deb`
* Configure Elasticsearch to use port 8080 by modifying the Elasticsearch config file using `sudo less /etc/elasticsearch/elasticsearch.yml`. Within that file, set the cluster.name to 'ebwiki' and the http.port to 8080
* Start the elasticsearch service using the command `sudo service elasticsearch start`

## Environment configuration
Rails environmental variables need to be set. The best durable way to do that is to create an `.env` file in the `workspace` directory and fill in the following values from the environment variables section of "Settings" in the "blackops-staging" heroku app. Copy the env values listed below into this file
```
AWS_ACCESS_KEY_ID=<INSERTED VALUE>
AWS_SECRET_KEY_ID=<INSERTED VALUE>
MAILCHIMP_API_KEY=<INSERTED VALUE>
MAILCHIMP_LINK=<INSERTED VALUE>
MAILCHIMP_LIST_ID=<INSERTED VALUE>
```

