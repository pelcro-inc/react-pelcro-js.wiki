Development Workflow for React Pelcro JS Library
The [Git Flow workflow](https://www.gitkraken.com/learn/git/git-flow) is used by all members of the engineering team. Please familiarize yourself with it and ask questions if needed.

Normal Release
Steps
Assume the next release version is vX.X.X.

1. Create Feature Branch and PR for Review
Create a feature branch named feature/YYYYMMDD_feature_name and push it to origin.
Implement the feature in your branch.
Test your changes locally.
Merge the feature branch into the staging branch and push to origin for testing.
Notify the QA team that the feature is ready for testing on the staging environment.
Once the feature is fully tested and all bugs are resolved:
Create a pull request from your feature branch to the develop branch, including all necessary details.
Notify your colleagues that the PR is ready for review.
2. Merge PRs to develop
Once all PRs intended for the release are reviewed, merge them into the develop branch.
3. Deploy the Release
Simply merge the develop branch into master.
The release process, including version tagging, changelog updates, and deployment, will be handled automatically by our semantic release setup through [GitHub Actions](https://github.com/pelcro-inc/react-pelcro-js/actions).
Finally, validate that the release is live on production after the deployment is completed.

Note: The deployment process may still fail during the Prebuild - Test phase due to a timeout issue. If so, confirm the failure reason and re-run the process if necessary.