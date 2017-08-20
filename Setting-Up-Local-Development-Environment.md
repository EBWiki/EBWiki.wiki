This guide will explain the process of setting up a local development environment for EBWiki.  The guide assumes that you are using a Linux based command line prompt and either a Linux or Windows Operating System.  If you are using a different command line prompt and/or operating system, note that the order and exact nature of the installation and configuration may vary.

# Table of Contents
1. [Prerequisites](##Prerequisites)
2. [Installation](##Installation)
3. [Configuration](##Configuration)
4. [AWS](##AWS)

## Prerequisites
Before beginning the installation and configuration of your environment, ensure that you have a copy of git, Ruby, and Rails on your computer.  You can find installation instructions at the links below:
* [Git](https://git-scm.com/downloads)
* [Ruby v2.3.0](https://www.ruby-lang.org/en/downloads/)
* [Rails v4.2.7](http://rubyonrails.org/)

## Installation
To work on EBWiki locally you will need to have PostgreSQL and Elasticsearch running on your local environment.  You will also need to have an Amazon Web Services (AWS) account to use S3 for storage.  Information on how to install and configure these programs and services is listed below:
* [Sign up for a free AWS account here](https://aws.amazon.com/free/) - Note that information on how to configure your account will be detailed further below.
* [PostGreSQL](https://www.postgresql.org/)
* [Elasticsearch](https://www.elastic.co/products/elasticsearch)

It is generally recommended that you have PostGreSQL and Elasticsearch start at bootup.

## Configuration
Using your command line, navigate to the location where you will store your local copy of the codebase.  Use the following command to clone a copy of the repo to your local environment:

`git clone https://github.com/BOWiki/BOW.git`

Once the git clone is complete, navigate into the `BOW` folder.  Then, use the following command to install dependencies:

`bundle install`

## AWS
Login into your Amazon Web Services (AWS) account.  Navigate to the IAM service using the services tab at the top left.  Select the option to create a user.  Set the name of the user to be EBWiki_user, or some other similar name.  Choose the option for programmatic access.  Click next. Select the policy for full access s3 permissions.  Click next.  After reviewing the details, select create user.

Once the user has been created, open the tab to view the access key and secret access key.  Add these values as environment variables to your .bashrc file.  Reboot your command line prompt.  If necessary, update the following files with your specific environment variable names:
* `/config/initializers/s3.rb`
* `/config/sitemap.rb`

If you prefer, you can add these files to `.gitignore` so that your personal changes are not tracked.

start postgres and add authentication for production database - linux
	use command psql -p 5432 -h localhost -U postgres to start postgres console
	use command CREATE USER blackops WITH PASSWORD 'ebwiki'; to create user (change password to be whatever you choose)
	use \q to exit console
	in .bashrc, add export BLACKOPS_DATABASE_PASSWORD='ebwiki' to save password as environment variable
start postgres and add authentication for databases - windows
	use command psql -p 5432 -h localhost -U postgres to start postgres console
	use command CREATE USER blackops WITH PASSWORD 'ebwiki'; to create user (change password to be whatever you choose)
	use \q to exit console
	in .bashrc, add export BLACKOPS_DATABASE_PASSWORD='ebwiki' to save password as environment variable
	for each database type, add username: blackops and password: <%= ENV['BLACKOPS_DATABASE_PASSWORD'] %>
	under development and test databases, add host: localhost and port: 5432
	add updated file to gitignore(optional)
run rake db:create to create databases
run rake db:migrate to migrate schema to databases
run rake db:seed to seed database
use command rails s to start ebwiki on localhost:3000
