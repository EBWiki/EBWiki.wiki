# HOWTO: Share an Issue with another Developer

When sharing an issue with another developer, it is essential to have certain information available, similar to filing a bug report. That info includes:

1. The [issue](https://github.com/BOWiki/BOW/issues) being worked on when running into this problem. If there is not an issue or a feature associated with this, then open one.
2. The feature branch where the code can be found. If that isn't already available in the issue, then add the feature branch to the issue.
3. A description of the expectation for the situation, what is happening that is different from the expectation, and any forensic information associated with the issue. This includes:
  * Error message
  * Stack trace
  * Steps to reproduce
4. A clean TravisCI build of that branch. If the branch has an error, that error should be listed in the forensics listed above.

Having this info will help make sharing an error message easier. 


