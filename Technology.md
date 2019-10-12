## Platforms
* Ionic v x.x
* Express.js 4.17.1
* Database: MariaDB v 10.4.3
* Docker v x.x

### Short introduction to Docker
With Docker it is possible to run applications in customized containers. We, for example, run three Linux containers to develop our back-end infrastructure: one container for the express.js application, one for the MariaDB database and one for phpmyadmin. Thanks to Docker, we can easily specify what software versions we want to use and we can run this environment on Linux as well as on MacOS and on Windows.

The easiest way to build the back-end and set up the infrastructure on Linux/MacOS is to run the shell script in the back-end folder ('build_and_run.sh'). It must be executed from inside the back-end folder and the first (and only) argument must be the path to a directory that will contain the volume for the database container (this is required to make changes on the database persistent).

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