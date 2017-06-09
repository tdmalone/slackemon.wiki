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

In addition, to make it easier to change environment variables on the fly in the `.env` file, we make use of [phpdotenv](https://github.com/vlucas/phpdotenv) - for development use only. You just need to set `APP_ENV` to `development` and pass that through to Docker, and the vars will be loaded at runtime. Of course don't forget to actually fill in your vars in `.env` 👍 

```
export APP_ENV=development
docker run -p 80:80 -v ${PWD}:/var/www/html -it --rm -e APP_ENV --name slackemonInstance slackemon
```