[![Docker build status](https://img.shields.io/docker/build/tdmalone/slackemon.svg)](https://hub.docker.com/r/tdmalone/slackemon)

In this wiki page you will find the instructions to set up a working `slackemon` server on your local machine.

First, [Docker](https://docs.docker.com/engine/installation/) needs to be installed. `slackemon` was tested with Docker version 17.

Once the installation is complete, you have to download the latest `slackemon` release and build an image from it:

```
git clone https://github.com/tdmalone/slackemon.git
cd slackemon
docker build -t slackemon .
```

Now you have to define some environment variables, by editing the [.env](https://github.com/tdmalone/slackemon/blob/master/.env.example) file, or by [loading them](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps) in memory (be sure to store them).

```
cp .env.example .env
nano .env
```

Now it is time to start a `slackemon` container.

If you edited `.env`, we will load it in the container:

```
docker run -p 80:80 -it --rm --env-file ./.env --name slackemonInstance slackemon
```

Otherwise, you have to set all the required environment variables and pass them to the Docker container (see the `.env.sample` file for details on the available variables):

```
docker run -p 80:80 -it --rm -e SLACKEMON_SLACK_TOKEN -e SLACKEMON_SLACK_TEAM_ID -e SLACKEMON_SLACK_GLOBAL_MAINTAINER -e SLACKEMON_CRON_TOKEN -e SLACKEMON_AWS_ID -e SLACKEMON_AWS_SECRET ... --name slackemonInstance slackemon
```

If you want to run the container detached from your current shell, remove the `-it --rm` switches and add `-d`.

If running in the foreground and you receive a `SIGWINCH` error when Docker starts Apache, you can try replacing `-it` with just `-i` to skip allocating a TTY.

Your server is now up at `localhost` - you can view it at http://localhost and probably also at `http://YOUR.LOCAL.IP.ADDRESS/`.

Now, if you want, you can use [ngrok](https://ngrok.com/) or [localtunnel.me](https://localtunnel.me) to make it accessible to the Internet (always use an https URL):

```
ngrok http 80
```

<hr />

## Development tips & tricks

For active development it can make sense to mount your working directory as a volume on the Docker container, using the `-v` flag. Any changes you make will be reflected immediately without needing to re-run the container.

In addition, to make it easier to change environment variables on the fly in the `.env` file, we make use of [phpdotenv](https://github.com/vlucas/phpdotenv) - for development use only. You just need to set `APP_ENV` to `development` and pass that through to Docker, and the vars will be loaded at runtime. Of course don't forget to actually fill in your vars in `.env`. 👍 

```
export APP_ENV=development
docker run -p 80:80 -v ${PWD}:/var/www/html -it --rm -e APP_ENV --name slackemonInstance slackemon
```

## Using Postgres as a data store

By default your player and battle data will be stored in the filesystem. As of v0.0.39 you can put it in Postgres instead. We're working on Docker Compose to make this easier, but for now you can hook yourself up as follows:

    docker pull postgres
    docker run -d -e POSTGRES_PASSWORD=whatever_you_want --name postgres postgres
    docker inspect postgres

Make a note of your Postgres container's IP address shown near the bottom of the last command's output, then edit the `SLACKEMON_DATABASE_URL` in `.env` to look something like `postgres://postgres:whatever_you_want@172.17.0.2:5432/slackemon`.

**TODO:** We need to add some help here on creating a database called eg. slackemon

Finally, it's time to start the `slackemon` container!

    docker run -p 80:80 -it --rm --env-file ./.env --link postgres:postgres --name slackemon slackemon

## Docker Pull

The latest version of Slackémon is also available by just running:

    docker pull slackemon

You won't have access to the `.env` file this way, though, so you'll need to load every required environment variable into memory.

You can then run the `docker run` commands suggested above.