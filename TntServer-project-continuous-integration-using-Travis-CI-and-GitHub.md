This document describes how TntServer project continuous integration works using Travis CI and GitHub

## Why Travis CI?
* Travis CI is free when integrating with GitHub open source project
* Better docker support. docker-compose file can be directly used in CI process which is same with TntServer gradle. Developers do not need maintain 2 sets of docker config/script.(Compare with drone.io which has its own docker config/script)