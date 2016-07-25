When a new version of Node-RED is published, updated Docker images need to built and pushed to Dockerhub. Using [Greenkeeper.io](greenkeeper.io) and [Dockerhub CI](https://docs.docker.com/docker-hub/builds/), the process is partially automated but requires a few manual steps.

setup
--

Greenkeeper monitors NPM dependencies for this project, using the packages listed in package.json. When a new Node-RED release is published to NPM, Greenkeeper sends a pull request with an updated package.json.

Docker Hub's automated build process can re-build and publish Docker Hub images whenever the source repository changes. Configuring this to connect the master branch on Github with our Node-RED Docker organisation on Docker Hub, new Docker images will be published each time the Node-RED NPM module dependency version is updated.

Greenkeeper.io ---> [node-red-docker:master](https://github.com/node-red/node-red-docker) ---> Dockerhub CI ---> [nodered/node-red-docker:master](https://hub.docker.com/r/nodered/node-red-docker/)

_Unfortunately, due to limitations with Docker Hub's CI, additional image builds require manual steps to trigger re-building and publishing, instructions below..._


building master
--

* __Merge the Greenkeeper PR__. This is the only manual step required.

building small
-- 

* __Ensure master has been updated__.

* __Merge updated package.json from master to small__. Using a local copy of this repository, running the following Git commands. An automated build on Docker Hub is also configured for this branch.

```
$ git checkout master
$ git pull upstream master
$ git checkout small
$ git checkout master package.json
$ git commit -m "Node-RED version 0.X.Y"
$ git push upstream small
```

building rpi
-- 

* __Ensure master has been updated__.

* __Merge updated package.json from master to rpi__. Using a local copy of this repository, running the following Git commands. 

```
$ git checkout master
$ git pull upstream master
$ git checkout rpi
$ git checkout master package.json
$ git commit -m "Node-RED version 0.X.Y"
$ git push upstream rpi
```

* __Build RPI image and publish to Docker Hub__. Docker Hub CI cannot build images for architectures other than x86.

```
$ docker build -t nodered/node-red-docker:rpi .
$ docker push nodered/node-red-docker:rpi
```