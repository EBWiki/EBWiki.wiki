We are currently using the [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) for individual branches to merge into master when done. 

We're currently ironing out challenges with our multiple stage heroku environment, and we're looking at both the workflow described in [Git Flow considered harmful](http://endoflineblog.com/gitflow-considered-harmful) and the [Github Workflow](https://guides.github.com/introduction/flow/) documents. 

We currently:

1. Work on feature branches until they are satisfactory per rspec and local browser testing

1. Push individual branches out to [Travis](https://travis-ci.org/BOWiki/BOW) to test

1. Merge back into master when finished and tested successfully

1. Test & Confirm on [Travis](https://travis-ci.org/BOWiki/BOW)

1. Deploy to Staging (since it's heroku, we `git push` but do not `git push -f`

1. Do acceptance testing on Staging

1. Tag Release

1. Deploy to Production (@trystant manages merges to the master branch and production deploys)

More info on these steps is forthcoming
