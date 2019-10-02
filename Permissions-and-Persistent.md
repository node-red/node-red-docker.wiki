# Permissions
The user `node-red` inside the Node-RED Docker container runs the Node-RED application. This user has user id `1000` and belongs to group `node-red`, which has group id `1000`. This is applicable to all Node-RED Docker images.

# Persistent (highly recommended)
Docker containers are ephemeral (don’t persist data across runs). Inside the Node-RED Docker container the `/data` is the location, where Node-RED stores files and directories like `settings`, `flows`, `node_modules`, `projects`, `context`, `libs` etc. Typically content to persist outside the container for later usage. For example when a container gets re-depoyed - Node-RED reloads the `/data` directory and the new container is up and running with all restored. The `/data` directory is owned by user `node-red` (`1000:1000`) and all files and directories are saved with the same user `node-red`. This means when the `/data` directory persists outside the Docker container the `node-red` user needs read/write permissions to the outside directory.

Only UIDs (user ids) and GIDs (group ids) matter. For example names and passwords of users and groups do not need to match or even exist in both host and container.

Make sure your host directory exists and is owned by a user with `1000:1000`.

For example on Ubuntu the default user is `ubuntu` and is member of group `ubuntu`. To identify the uid and gid of this user and group you can run the following command:

```shell
id ubuntu
```

output:
```
uid=1000(ubuntu) gid=1000(ubuntu) groups=1000(ubuntu)
```

Creating the host directory with user `ubuntu` automatically inherits uid and gid from the user. Creating a directory is done by the following command:

```shell
mkdir -p /home/ubuntu/node-red/data
```

The above command creates the `node-red` directory and its sub-directoru `data` in the home directory of user `ubuntu`.

To veryfy the uid and gid of the newly created directory:

```shell

ls -nal /home/ubuntu/node-red/data

```

output example:
```
drwxrwxr-x 3 1000  100 4096 Oct  2 12:02 .
drwxrwxr-x 3 1000  100 4096 Oct  2 09:25 ..
drwxr-xr-x 3 1000 1000 4096 Oct  2 10:23 data
```

The last line of this output example shows in the third column the uid `1000` and in the fouth column the gid `1000`.

The first colomn shows the permissions, which means: 
- the owner has read, write and execute permissions
- the group has read, and execute permissions
- and public (any one else) has read, execute permissions

An easy calculator can be found at [chmod-calculator.com](https://chmod-calculator.com)

In our case the newly create directory has the right uid, gid and permissions. 

On the host 
The Docker command would be:

```shell
docker run -it -v /docker/node-red/data:/data nodered:node-red:latest
```
