When a new version of Node-RED is published, updated Docker images need to built and pushed to Dockerhub. Using [Greenkeeper.io](greenkeeper.io) and [Travis CI](https://travis-ci.org/node-red/node-red-docker), the process is mostly automated but requires a few manual steps.

setup
--

Greenkeeper monitors NPM dependencies for this project, using the packages listed in package.json. When a new Node-RED release is published to NPM, Greenkeeper sends a pull request with an updated package.json.

Travis CI's automated build process is [configured to build, test and publish](https://github.com/node-red/node-red-docker/blob/master/.travis.yml) Docker Hub images whenever the source repository changes.

Greenkeeper.io ---> [node-red-docker:master](https://github.com/node-red/node-red-docker) ---> Travis CI ---> [nodered/node-red-docker](https://hub.docker.com/r/nodered/node-red-docker/)

_Unfortunately, due to limitations with Travis Hub's CI, the Raspberry Pi image build isn't supported on their platform._


building latest & slim
--

* __Merge the Greenkeeper PR__.

* __Run version update script__. [This script](https://github.com/node-red/node-red-docker/blob/master/update.sh) will update the version references through the project. Commit this change to repository source to trigger the Travis CI builds.

building rpi
-- 

* __Ensure version has been updated as above__.

* __Run RPI build script__. [This script](https://github.com/node-red/node-red-docker/blob/master/build-rpi.sh) will build the Docker image locally, test it works and push to Docker Hub.