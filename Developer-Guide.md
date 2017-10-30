This guide is intended for those who wish to contribute code to EBWiki.

In order to work with EBWiki as a developer, it's recommended that:
- You are familiar with Ruby on Rails, since EBWiki utilizes that framework.
- You are familiar with testing generally and Rspec, in particular since EBWiki utilizes that testing framework.

If that describes you, then please continue reading!

##First: [Get the Code](https://github.com/EBWiki/EBWiki/wiki/Get-Code)
Before you can get started, you'll need to get a copy of the EBWiki source code. This section explains how to do that and a little about the source code structure.

##Second: [Run the Rspec tests](https://github.com/EBWiki/EBWiki/wiki/Run-Rspec)
There are a number of tests (we're adding more every day!) written into EBWiki to make sure that we're keeping on top of code quality. This section explains how to run them.

##Third: Set Up Your Local Environment
EBWiki relies on a number of third party tools that require some setup on your local machine including:
* [Elasticsearch](https://github.com/EBWiki/EBWiki/wiki/Elasticsearch)
* Amazon S3

##Last: [Contribute](https://github.com/EBWiki/EBWiki/wiki/Contribute)
Once you've made changes that you want to share with the community, the next step is to submit those changes back via a pull request. We are in the process of ironing it out, but here are our [current thoughts on workflow](https://github.com/EBWiki/EBWiki/wiki/Git-Workflow).

## Miscellaneous Notes
* We aim for comprehensive code coverage. If code coverage gets below 85%, no new features will be launched until coverage has reached back above 85%