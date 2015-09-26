BOWiki is hosted at GitHub and uses Git for source control. In order to obtain the source code, you must first install Git on your system. Instructions for installing and setting up Git can be found at https://help.github.com/articles/set-up-git.

If you simply want to create a local copy of the source to play with, you can clone the main repository using this command:

`> git clone git://github.com/BOWiki/BOW.git`

If you're planning on contributing to BOWiki, then it's a good idea to fork the repository. You can find instructions for forking a repository at https://help.github.com/articles/fork-a-repo. After forking the BOWiki repository, you'll want to create a local copy of your fork.

##Directory structure

The BOWiki directory follows basic Rails 4.2 structure:

* app - contains models, views, mailers and controllers
* config - contains configurations and initializers for 3rd party software
* spec - contains rspec test suite