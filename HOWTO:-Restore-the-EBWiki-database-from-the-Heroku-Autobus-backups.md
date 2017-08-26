## Key Steps to restoring the db from an Autobus backup:

#### We currently store database snapshots daily using Heroku's Autobus Add-on. In the event that our production db becomes disabled, we can restore the db from the latest snapshot.

### Download the latest snapshot

Visit the Heroku dashboard at https://dashboard.heroku.com/apps/blackopswiki and click on the Autobus add-on icon. This will bring you to a list of snapshots. On the right side of each line will be three icons. On the top line of the snapshot list, click the middle icon to download the snapshot.

### Dump the db into the development database

Find the file in your downloads folder. The filename will resemble this one: `DATABASE_5604c49569702d5473cc0000.dump`

Copy that file into the root of the local project directory on your machine for the EBWiki project. then, substituting your local information where appropriate, run:


`pg_restore --verbose --clean --no-acl --no-owner -h localhost -U dariusgoore -d blackops_development DATABASE_5604c49569702d5473cc0000.dump`

### Push restored database to production

`PGUSER=**** PGPASSWORD=**** heroku pg:push blackops_development DATABASE_URL --app blackopswiki`
                             
### Copy the AWS S3 bucket if necessary
see how here: https://github.com/BOWiki/BOW/wiki/S3CMD-command-line-tools-and-AWS-buckets