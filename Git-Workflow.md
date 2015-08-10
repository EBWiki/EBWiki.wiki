We are currently using the [feature branch workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow) for individual branches to merge into master when done. 

We're currently ironing out challenges with our multiple stage heroku environment, and we're looking at both the workflow described in [Git Flow considered harmful](http://endoflineblog.com/gitflow-considered-harmful) and the [Git Workflow](https://guides.github.com/introduction/flow/) documents. 

We currently:
1. Work on feature branches
2. Push individual branches out to [Travis](https://travis-ci.org/BOWiki/BOW) to test
3. Merge back into master when finished and tested successfully
4. Test & Confirm on [Travis](https://travis-ci.org/BOWiki/BOW)
5. Deploy to Staging (since it's heroku, we `git push` but do not `git push -f`
6. Do acceptance testing on Staging
7. Tag Release
8. Deploy to Production

I will be filling in each step with more detailed information
