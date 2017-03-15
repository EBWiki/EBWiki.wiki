I recently purchased a Chromebook Pixel after not being satisfied with the new Macbook Pros. One consequence of this is that the development environment changes from the local filesystem to a remote environment elsewhere. While there are lots of options for these environments, I chose [Cloud9 IDE Pro](https://c9.io), which gives you a number of private development environments for $19.00 per month.

In order to modify the existing app to work on Cloud9, I had to make some configuration changes to the Rails app.
First, I need to configure EB Wiki to work with the Cloud9 PostgresQL database. First, I got the needed to change the default user configuration in `/etc/postgresql/9.4/main/pg_hba.conf`. The client authentication for the postgres user needed to be changed from `md5` (or whatever value is currently set) to `trust`. When that change is made, the line in the `pg_hba.conf` file should read as follows:

``` 



 running by using the command `sudo service postgresql start`. The console should return:

```
 * Starting PostgreSQL 9.4 database server
   ...done.
```

Once the service is started, the `config/database.yml` file needed to be configured to use the database's credentials.