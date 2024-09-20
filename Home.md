# Development Workflow for React Pelcro JS Library

The [Git Flow workflow](https://www.gitkraken.com/learn/git/git-flow) is used by all members of the engineering team. Please familiarize yourself with it and ask questions if needed.

## Normal Release

### Steps

Assume the next release version is `vX.X.X`.

### Create Feature Branch and PR for Review

- Create a `feature` branch named `feature/YYYYMMDD_feature_name` from the `develop` branch and push it to origin.
- Implement the feature in your branch.
- Test your changes locally.
- Merge the feature branch into the `beta` branch and push it to origin.
- This will trigger a new beta release that can be consumed and tested on the default UI.
- Notify the QA team that the feature is ready for testing in the beta environment.
- Once the feature is fully tested and all bugs are resolved:
  - Create a pull request from the `beta` branch to the `develop` branch, including all necessary details.
  - After the PR is approved, merge it into the `develop` branch.
  - Then, merge the `develop` branch into the `master` branch.

### Deploy the Release

- The release process, including version tagging, changelog updates, and deployment, will be handled automatically by our [semantic release](https://semantic-release.gitbook.io/) setup through [GitHub Actions](https://github.com/pelcro-inc/react-pelcro-js/actions).
- Finally, validate that the release is live on production after the deployment is completed.

**Note:** The deployment process may still fail during the `Prebuild - Test` phase due to a timeout issue. If so, confirm the failure reason and re-run the process if necessary.
