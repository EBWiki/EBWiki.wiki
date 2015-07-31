## Contributing
One of the great things about open source projects is that anyone can contribute code. BOWiki will thrive with the contributions from the developer community and we want to encourage everyone to submit their code freely. To help you in that process, there are several things that you should keep in mind.

## Use Pull Requests
If you want to submit code, please use a GitHub pull request. This is the fastest way for us to evaluate your code and to merge it into the code base. Please don't file an issue with snippets of code without a PR. Doing so means that we need to manually merge the changes in and update any appropriate tests. Please use pull requests.

## Write Tests for Any Code Additions
Regardless of the changes you are making, please make sure that your pull request includes appropriate rspec tests by updating or adding to the tests in the spec directory.

## Confirm Tests on the Integration Server
BOW uses [Travis](https://travis-ci.org) for its [Continuous Integration build](https://Travis-ci.org/BOWiki/BOW) server. Pull Requests are run against the server as well. Please make sure that the tests from the CI server run green. Github will return the results of the CI run in the Pull Request UI 