## Platforms
* [Ionic 5.14.0](https://ionicframework.com/)
* [Node.js](https://nodejs.org/en/)
* [NPM](https://www.npmjs.com/)
* [Angular CLI 8.2.6](https://cli.angular.io/)
* [Sequelize 4.44.3](https://sequelize.org/)
* [Express.js 4.17.1](https://expressjs.com/)
* [Database: PostgreSQL v 12](https://www.postgresql.org/)
* [Docker](https://www.docker.com/)

*** 

## Docker

### Short introduction to Docker
With Docker it is possible to run applications in customized containers. We, for example, run three Linux containers to develop our back-end infrastructure: one container for the express.js application, one for the PostgreSQL database and one for phpmyadmin. Thanks to Docker, we can easily specify what software versions we want to use and we can run this environment on Linux as well as on MacOS and on Windows (our current setup is not quite compatible with Windows).

#### Setting up backend using docker-compose
`docker-compose` helps to 'compose' more complex Docker setups. Docker for Windows and MacOS ships with `docker-compose`, on Linux it must be installed manually (for the most distributions it can be installed from the repository).

To fire up the the containers, run the following:

    cd GIT_REPO/ && docker-compose up -d

This reads the `docker-compose.yml` file and sets up the containers accordingly. I will not dive into the specifics of our setup. The important thing to know is that `docker-compose` builds a postgres and a pgadmin container from [dockerhub](https://hub.docker.com/) images and a node.js-webserver from the `backend/Dockerfile`. The database folder for postgres (the database is stored under `/var/lib/mysql`) is stored at `GIT_REPO/../ese-db-volume`. If we would not store the database outside the container, it would be lost after an update to the database container which might become annoying later on in the development process (furthermore it can easily be moved and saved this way). The backend-webserver listens at `localhost:3000`, phpmyadmin listens at `localhost:8081`, the databse is not reachable outside the virtual docker network `dev-net` (docker-compose changes its name slightly, to see how it is really called, run `docker network ls`)

**Three very important remarks for the use of `docker-compose`:**
* If the design of the Database changes in a way that a table cannot just be expanded, it may be necessary to remove the folder `GIT_REPO/../ese-db-volume` (I didn't test that, however, I assume it could be problematic).
* After changing something in the back-end, `docker-compose` must be called with the `--build`-flag. Otherwise Docker will use cached files instead of recompiling the TypeScript code. If you only want to build one of the services you can run `docker-compose build SERVICE_NAME` before you run `docker-compose up -d`
* The Dockerfile for the node.js container runs `tslint` before compiling the code. This means that the container will not start up if the linter finds anything. If you really don't want this, you can change `RUN npm run tslint && npm run tsc` to `RUN npm run tsc` in the `backend/Dockerfile`. Please make sure not to commit the modified Dockerflile ;-)

#### Setting up the whole application using docker-compose
There is a second file named `docker-compose-all.yml` that can be used like this:

    cd GIT_REPO/ && docker-compose up -f docker-compose-all.yml -d

This sets up the back-end (like `docker-compose.yml` does) but also a web server serving the front-end on `localhost:8100`. The front-end project is compiled every time the docker image for the frontend-webserver is built. Like mentioned above, if change something in the application, you have to rebuild the container for this part of the application, either by rebuilding _all_ the images (`docker-compose up --build -d`) or by rebuilding only the image for which the code changed (e.g. if modified the front-end, run `docker-compose -f docker-compose-all.yml build frontend-webserver` before `docker-compose -f docker-compose-all.yml up`)

### Tips
#### Pruning

To clean docker and to delete containers, images, networks, cache, etc.:
- First shut down docker-compose: `docker-compose down -d`
- Second: `docker system prune -a`
- Maybe: `docker system prune -a --volumes` to delete the volumes as well
- ⚡ Attention: This deletes a lot of stuff. ⚡

[More information is availaible in the official documentation.](https://docs.docker.com/engine/reference/commandline/system_prune/).

#### User permissions (this only concerns Linux)

To add your user to the docker group, which may be necessary if you don't want to run `docker-compose` with `sudo`:

- Create the docker group if it doesn't exist already: `sudo groupadd docker`
- Add the user to the group: `sudo usermod -aG docker $USER`
- Restart computer or logout / login. Whichever works.

Notice that this can be considered a security risk for it allows members of the docker-group to write to the filesystem with root permissions! More on this [here](https://docs.docker.com/engine/security/security/).