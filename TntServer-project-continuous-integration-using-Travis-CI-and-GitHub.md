This document describes how TntServer project continuous integration works using Travis CI and GitHub

## Why Travis CI?
* Travis CI is free when integrating with GitHub open source project
* Better docker support. docker-compose file can be directly used in CI process which is same with TntServer gradle. Developers do not need maintain 2 sets of docker config/script.(Compare with drone.io which has its own docker config/script)

## TntServer CI Process Overview
CI process takes master branch as the main branch for releases. Each release is tagged using git tag with version number like a.b.c

CI process begins when developer create a pull request. Let's say develop created a pull request which want to merge feature-1 branch into master branch:

1. Travis will start build on the feature-1 branch for validation. If the build failed, CI process ended with failure. Email alert sent out to notify developers.

1. With feature-1 build successful, pull request is validated and developers can merge the pull request on GitHub by clicking the merge button on the pull request page.

1. As pull request merged to master branch, Travis started the build on the master branch. If the build fails, CI process ended. Email alert sent out to notify developers.

1. With successful build on master branch, Travis will:
    1. tag the branch with current version (release tag).
    1. increase the version number and commit the version file, push it to master branch

1. Once release tag is created, Travis started build on the release tag, if the build failed, CI process stopped. Email alert sent out to notify developers.

1. With successful build on the release tag, Travis will start the deployment process which will finally push the jar to the GitHub [release page](https://github.com/tnt-develop-team/tntserver/releases) 

1. Once release to GitHub finished, a curl request will be sent to prod jenkins, prod jenkins will download the released jar file and restart prod service (not implemented)

## How to setup Travis CI

1. Create Travis CI account with GitHub. Simply use sign in by GitHub, then following the steps to import repository

1. In order to allow Travis commit/push back to GitHub, [configure a access token in GitHub](https://help.github.com/articles/creating-an-access-token-for-command-line-use/). **Please keep the token secret as password!**

1. In Travis CI, define variables in repository settings: ![Travis CI variables](https://docs.travis-ci.com/images/settings-env-vars.png) or refer [this for details](https://docs.travis-ci.com/user/environment-variables/)

1. Create the .travis.yml file under the code repository. This file defines CI steps.

1. Other supported scripts (check the code for details):
    1. deploy.sh runs after build success, which contains the logic for tag and release
    1. gradle task increaseBuildNumber to increase build version
    1. gradle task tagReleaseVersion to tag a release
    1. gradle task stageReleaseFile to prepare the jar file for release