## The thing about AWS buckets:
When the production db is copied to development or local environments, the images for new cases will not be present. That is because each environment points to its own AWS bucket. To get the images for the added cases to show on other environments you will need to copy the images from the production AWS bucket to the bucket for the specific environment whose db you have updated. Fortunately, s3 command line tools make this relatively simple.

## Downloading S3CMD tools:
If you don't already have them installed, download the free tools here: http://s3tools.org/s3cmd. In addition to copying buckets, which we are focused on initially, there are many other features of s3cmd which we will add instructions for to this page as needed.

## Copying files between buckets:
To copy files from one bucket to another, the general command structure is:
`s3cmd sync s3://from/this/bucket/ s3://to/this/bucket/`

In our specific case, to copy from the production bucket to your local environment bucket use:
`s3cmd sync s3://blackopswiki/ s3://blackopswiki-dev`

Likewise to copy from production to staging use:
`s3cmd sync s3://blackopswiki/ s3://blackops-staging`

## To manually back up the s3 bucket use:
`s3cmd sync s3://blackopswiki/ s3://blackops-backup`



