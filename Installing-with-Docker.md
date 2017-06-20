[![Docker build status](https://img.shields.io/docker/build/tdmalone/slackemon.svg)](https://hub.docker.com/r/tdmalone/slackemon)

***NOTE:** These instructions have recently been updated for our new Docker Compose setup, which is currently available on the [`develop`](https://github.com/tdmalone/slackemon/tree/develop) branch. If you want to use our old separate-container set up currently available on `master`, [see the old instructions here](https://github.com/tdmalone/slackemon/wiki/Installing-with-Docker/6669235ea72862f5baf82c3bea8655363dfea9f6). More information about the move to Docker Compose is available in [this pull request](https://github.com/tdmalone/slackemon/pull/35).*

In this wiki page you will find the instructions to set up a working Slackémon server using Docker.

First, [Docker](https://docs.docker.com/engine/installation/) needs to be installed if it isn't already. Slackémon has been tested with Docker version 17.

Once the installation is complete, download the latest Slackémon release from GitHub:

```
git clone https://github.com/tdmalone/slackemon.git
cd slackemon
git checkout develop # This step is temporary until we have merged our Docker Compose configuration into master
```

Now you have to define some environment variables, by editing the [.env](https://github.com/tdmalone/slackemon/blob/master/.env.example) file, or by [loading them](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps) in memory (if you load them in memory, be sure to store them so they're still there next time).

```
cp .env.example .env
nano .env
```

Full instructions are available inline in the `.env.example` file - read them carefully, and be sure to at the very minimum set the *required* variables - we do need to connect to your Slack organisation, after all.

Now it is time to start `slackemon`!

```
./scripts/start
```

Wait for the download and the build - this will take some time the first time you do it.

Then, your server will be up at `localhost` - you can view it at http://localhost and probably also at `http://YOUR.LOCAL.IP.ADDRESS/` (you should get a message saying you're not authorised - that's good, that means it's working! Only calls sent by Slack will be allowed all the way through).

Now, to allow Slack to access your installation, you can install [ngrok](https://ngrok.com/) or [localtunnel.me](https://localtunnel.me) to make it accessible to the Internet (always use an https URL):

```
ngrok http 80
```

To take the server down, run `./scripts/stop`. You can start it again at any time with `./scripts/start`.  
Also available is `./scripts/restart`, and `./scripts/reset` which will do a full cycling of the containers and refresh the database storage (if you're using that storage method).

_These scripts simply run `docker-compose` with various arguments. You can view the files to see exactly what they're doing._

<hr />

## Using Postgres as a data store

By default your player and battle data will be stored in the filesystem. Our Docker Compose setup comes with a Postgres container, and you can use it as your data store by setting `SLACKEMON_DATA_STORE_METHOD` to `postgres` in your `.env` file. This mimics how Slackémon will run on a platform-as-a-service host such as [Heroku](https://github.com/tdmalone/slackemon/wiki/Installing-on-Heroku).

_If you're making changes to your `.env` file or changing your environment variables in memory, run `./scripts/restart` to refresh the environment and bring the containers up again._

If you want to view and even edit the database fields live, try downloading [pgAdmin 3](https://www.pgadmin.org/download/) (**not** pgAdmin 4 - you could, but it's not as easy to use!). You then just need to publish your Postgres ports by creating `docker-compose.override.yml` with the following configuration:

```
version: "2"
services:
  database:
    ports:
      - "5432:5432"
```

Your database will then be available on port 5432 on your localhost, with the username, password and database name you have set in your `.env` file. You'll need to run `./scripts/reset` for the above changes to take effect.

_For security reasons, binding your database ports is not recommended in a production environment._