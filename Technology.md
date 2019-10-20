## Platforms
* Ionic v x.x
* Express.js 4.17.1
* Database: MariaDB v 10.4.3
* Docker v x.x

## Short introduction to Docker
With Docker it is possible to run applications in customized containers. We, for example, run three Linux containers to develop our back-end infrastructure: one container for the express.js application, one for the MariaDB database and one for phpmyadmin. Thanks to Docker, we can easily specify what software versions we want to use and we can run this environment on Linux as well as on MacOS and on Windows (our current setup is not quite compatible with Windows).

### Setup backend using docker-compose
`docker-compose` helps to 'compose' more complex Docker setups. Docker for Windows and MacOS ships with `docker-compose`, on Linux it must be installed manually (for the most distributions it can be installed from the repository).

To fire up the the containers, run the following:

    cd GIT_REPO/ && docker-compose up -d

This reads the `docker-compose.yml` file and sets up the containers accordingly. I will not dive into the specifics of our setup. The important thing to know is that `docker-compose` builds a mariadb and a phpmyadmin container from [dockerhub](https://hub.docker.com/) images and a node.js-webserver from the `backend/Dockerfile`. The database folder for mariadb (the database is stored under `/var/lib/mysql`) is stored at `GIT_REPO/../ese-db-volume`. If we would not store the database outside the container, it would be lost after an update to the database container which might become annoying later on in the development process (furthermore it can easily be moved and saved this way). The backend-webserver listens at `localhost:3000`, phpmyadmin listens at `localhost:8081`, the databse is not reachable outside the virtual docker network `dev-net` (docker-compose changes its name slightly, to see how it is really called, run `docker network ls`)

**Three very important remarks for the use of `docker-compose`:**
* If the design of the Database changes in a way that a table cannot just be expanded, it may be necessary to remove the folder `GIT_REPO/../ese-db-volume` (i didn't test that, however, it assume it could be problematic).
* After changing something in the back-end, `docker-compose` must be called with the `--build`-flag. Otherwise Docker will use cached files instead of recompiling the TypeScript code. If you only want to build one of the services you can run `docker-compose build SERVICE_NAME` before you run `docker-compose up -d`
* The Dockerfile for the node.js container runs `tslint` before compiling the code. This means that the container will not start up if the linter finds anything. If you really don't want this, you can change `RUN npm run tslint && npm run tsc` to `RUN npm run tsc` in the `backend/Dockerfile`. Please make sure not to commit the modified Dockerflile ;-)

### Setup the whole application using docker-compose
There is a second file named `docker-compose-all.yml` that can be used like this:

    cd GIT_REPO/ && docker-compose up -f docker-compose-all.yml -d

This sets up the back-end (like `docker-compose.yml` does) but also a web server serving the front-end on `localhost:8100`. The front-end project is compiled every time the docker image for the frontend-webserver is built. Like mentioned above, if change something in the application, you have to rebuild the container for this part of the application, either by rebuilding _all_ the images (`docker-compose up --build -d`) or by rebuilding only the image for which the code changed (e.g. if modified the front-end, run `docker-compose -f docker-compose-all.yml build frontend-webserver` before `docker-compose -f docker-compose-all.yml up`)

### Setup using the bash-script (deprecated)
Another way to build the back-end and set up the infrastructure on Linux/MacOS is to run the shell script in the back-end folder ('build_and_run.sh'). It must be executed from inside the back-end folder and the first (and only) argument must be the path to a directory that will contain the volume for the database container (this is required to make changes on the database persistent).

```
$ cd /PATH/TO/GIT/DIR/backend

$ sudo ./build_and_run.sh /PATH/TO/DB_VOLUME/DIR
  ...
$ sudo docker ps

CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS              PORTS                      NAMES

4ed142becfbc        backend-dev             "docker-entrypoint.s…"   14 seconds ago      Up 13 seconds       127.0.0.1:3000->3000/tcp   backend-dev
201d6d1480f3        phpmyadmin/phpmyadmin   "/docker-entrypoint.…"   15 seconds ago      Up 14 seconds       127.0.0.1:8081->80/tcp     phpmyadmin-dev
ad902537af60        mariadb:10.4.3          "docker-entrypoint.s…"   16 seconds ago      Up 15 seconds       3306/tcp                   database-dev
```

On MacOS, 'sudo' can be omitted. The first time you run this will take some time because all the required data must be downloaded first. Afterwards, the build process will take about 10-20 seconds. Note that the database will not be reachable from localhost. It is launched inside a docker-network called 'dev-net' and listens on 'database-dev:3306'.