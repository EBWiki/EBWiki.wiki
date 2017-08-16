This guide will explain the process of setting up a local development environment for EBWiki.  The guide assumes that you are using a Linux based command line prompt and either a Linux or Windows Operating System.  If you are using a different command line prompt and/or operating system, note that the order and exact nature of the installation and configuration may vary.

# Table of Contents
1. [Prerequisites](##Prerequisites)
2. [[Installation and Configuration of Third-Party Solutions|##Installation and Configuration of Third-Party Solutions]]

## Prerequisites
Before beginning the installation and configuration of your environment, ensure that you have a copy of git, Ruby, and Rails on your computer.  You can find installation instructions at the links below:
* [Git](https://git-scm.com/downloads)
* [Ruby v2.3.0](https://www.ruby-lang.org/en/downloads/)
* [Rails v4.2.7](http://rubyonrails.org/)

## Installation and Configuration of Third-Party Solutions
To work on EBWiki locally you will need to have PostgreSQL and Elasticsearch running on your local environment.  You will also need to have an Amazon Web Services (AWS) account to use S3 for storage.  Information on how to install and configure these programs and services is listed below:
* [Sign up for a free AWS account here](https://aws.amazon.com/free/) - Note that information on how to configure your account will be detailed further below.
* [PostGreSQL](https://www.postgresql.org/)
* [Elasticsearch](https://www.elastic.co/products/elasticsearch)

It is generally recommended that you have PostGreSQL and Elasticsearch start at bootup.


First, clone a copy of the repo
	go to the home page of the repo
	git the repo address to clone
	on your terminal, navigate to your desired location for the local folder
	use command git clone https://github.com/BOWiki/BOW.git
go into top directory of repo
	use command cd BOW/
install dependencies using bundle install
create AWS IAM user with appropriate permissions:
	login
	navigate to IAM
	select create user
	add name of user like EBWiki_user and set for programmatic access
	get full access s3 permissions
	create user
	add access key and secret access key as environment variables
	reboot shell
	update s3 initializer and sitemap.rb with corrected names
	add updated files to gitignore (optional)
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
start elasticsearch
use command rails s to start ebwiki on localhost:3000
