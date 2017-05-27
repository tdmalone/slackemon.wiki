In this wiki page you will find the instructions to set up a working `slackemon` server on your local machine.

First, [Docker](https://docs.docker.com/engine/installation/) needs to be installed. `slackemon` was tested with Docker version 17

Once the installation is complete, you have to download the latest `slackemon` release and build an image from it

```
git clone https://github.com/tdmalone/slackemon.git

docker build -t slackemon .
```

Now you have to define some environment variables, or by editing [.env](https://github.com/tdmalone/slackemon/blob/master/.env.example) <!-- once tim will be merged in master, this URL will become valid --> file, or to [load them](https://www.digitalocean.com/community/tutorials/how-to-read-and-set-environmental-and-shell-variables-on-a-linux-vps) in your memory (be sure to store them).

```
cp .env.example .env
nano .env
```

Now it is time to start a `slackemon` container.

If you edited `.env`, we will load it in the container,

```
docker run -p 80:80 -it --rm --env-file ./.env --name slackemonInstance slackemon
```

otherwise, you have to pass all the environment variables to the Docker container.

```
docker run -p 80:80 -it --rm -e SLACKEMON_SLACK_TOKEN -e SLACKEMON_SLACK_TEAM_ID -e SLACKEMON_SLACK_GLOBAL_MAINTAINER -e SLACKEMON_CRON_TOKEN -e SLACKEMON_AWS_ID -e SLACKEMON_AWS_SECRET ... --name slackemonInstance slackemon
```

If you want to run the container detached to your the current shell, remove `-it --rm` switches and add `-d`.

Your server is now up to `localhost`, probably you can find even at `http://10.0.75.1/`.

Now, if you want, you can use [ngrok](https://ngrok.com/) to make it accessible to the Internet (always use https URL)

```
ngrok http 80
```