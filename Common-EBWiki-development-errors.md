### [ArgumentError: Missing required arguments: aws_access_key_id, aws_secret_access_key](https://github.com/EBWiki/EBWiki/issues/891) 
This occurs when an [S3](https://aws.amazon.com/s3/) bucket for development needs to be set up for your local instance of EBWiki to access. EBWiki uses S3 in order to upload pictures associated with cases. The simplest way to do this is to do the following:
* Sign up for an [AWS account](https://aws.amazon.com) if you don't have one. 
* Create an s3 bucket. Here is [a tutorial](https://geekylane.com/how-to-create-an-s3-bucket-on-aws/) on doing so. Note; you do not have to make your bucket public for this project.
* Create an AWS access key ([tutorial](https://kerneltalks.com/cloud-services/create-access-keys-in-aws/)) here.
* Include the following keys in a `.env` file in your project root directory.
```
AWS_ACCESS_KEY_ID=<credentials from Amazon AWS Account>
AWS_SECRET_KEY_ID=<credentials from Amazon AWS Account>
S3_BUCKET=<bucket created from Developers' AWS Account>
```

### [ArgumentError: Missing required arguments: aws_access_key_id, aws_secret_access_key on Travis PR build requests](https://travis-ci.org/EBWiki/EBWiki/builds/595924276)
This is occurring because Travis does not allow people who fork the repository to use the environment variables from the main repo. We're working on a solution involving setting the AWS_ACCESS_KEY_ID, AWS_SECRET_KEY_ID and EBWIKI_SITEMAP_URL environment variables on the Travis fork to get a successful build. Once this is confirmed to work, this page will be updated to reflect that.

### [NameError: [safely] uninitialized constant Ahoy::Store::Visit](https://github.com/EBWiki/EBWiki/issues/3335) 
This is a known error occurs sporadically when accessing a specific case page or cases index in development. It doesn't affect the overall page display and can be ignored. 


### [Faraday::ConnectionFailed: connection refused: localhost:9200](https://github.com/EBWiki/EBWiki/issues/3328) 
EBWiki uses [Elasticsearch](https://www.elastic.co/products/elasticsearch) to search for cases. By default it expects a server to be running on port 9200 on the same machine as the Rails app server.  This can be resolved by setting up and running an Elasticsearch server or set the SEARCHBOX_URL environment variable in the project's `.env` file to an accessible Elasticsearch server.

### [Failsafe from rollbar-gem](https://github.com/EBWiki/EBWiki/issues/3338)
This happens when there is a connectivity issue when attempting to send an error. This could involve connecting to the database, Elasticsearch server or some other part of the system. If this happens continually, please contact someone on the EBWiki team