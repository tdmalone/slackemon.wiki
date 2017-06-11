First up, click this button!

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

Sign in/up to Heroku if you need to, and follow the instructions on screen. Note that you'll also need an [AWS](https://aws.amazon.com/) account, because we'll need to store assets on S3. You'll be asked for your AWS access details during the Heroku set up process, including the name of two existing S3 buckets: one for public read access of image assets, and another for private access for game data storage.

You'll also be asked for access details to your Slack organisation. To get the Slack side of things set up, follow the main instructions in [the README](https://github.com/tdmalone/slackemon/blob/master/README.md). The environment variables step is already taken care of for you during the Heroku set up, but everything else needs to be done.

Once you're set up in Slack, AWS and on Heroku, you'll need to set up cron, as discussed in the README. Probably the simplest method of doing this at the moment is to use an external service such as [cron-job.org](https://cron-job.org/) (Heroku _does_ offer a scheduler, but it doesn't have the granularity that Slackémon needs at present). Create an account on cron-job.org, and set up a cron for ___every minute___ to call your Heroku server like this:

`https://your-app-name.herokuapp.com/cron.php?token=XXXXXXXXXXXXXXXXXXXX`

In the URL above, you'll need to replace the token with the value of the `SLACKEMON_CRON_TOKEN` environment variable that was set up when you installed the app (you can find it under the _Settings_ tab of your app, after clicking _Reveal Config Vars_). This token prevents people from stumbling across and invoking the cron script unauthorised.

If you've followed all these steps, including the normal Slack setup steps in [the README](https://github.com/tdmalone/slackemon/blob/master/README.md), it's time to start playing! You should now be able to run `/slackemon` anywhere in your Slack team to start the quick user onboarding process 👍 .

### Things to keep in mind

* Due to the cron running every minute, your Heroku dyno will **always be active**, even when you or others on your Slack organisation aren't using Slackémon. There are enough hours on a **verified** free Heroku plan to keep Slackémon running 24/7, as long as you don't have any other apps using up those hours. You can limit your cron when setting it up to only run during waking hours if you want to curb this a little, however with the present version of Slackémon this can cause issues if people are battling while the cron isn't running. A future version of Slackémon will make it easier to turn the app off completely during certain hours.

* Postgres is recommended as your data _store_ (not data cache) - 'postgres' is now the default for `SLACKEMON_DATA_STORE_METHOD` when installing on Heroku. You can use 'aws' or 'local', but both of these will not give the best results: AWS' S3 is an [eventually consistent](https://en.wikipedia.org/wiki/Eventual_consistency) filesystem, which theoretically means that some player and battle data could be lost, overridden, or temporarily step back in time. And, [Heroku's local file system is ephemeral](https://devcenter.heroku.com/articles/dynos#ephemeral-filesystem), so using 'local' will see your data regularly reset! We are working on further improving the data store methods; see [this issue](https://github.com/tdmalone/slackemon/issues/21) for more details.

### Todo's

* The S3 buckets could probably be created automatically via the AWS API

* We should add optional steps for setting up automatic updates (redeployments) from GitHub every time a new version of Slackémon is released.

<hr />

## Running with `heroku local`

If you have the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) or the [Ruby Foreman gem](https://github.com/ddollar/foreman#foreman) installed, you can also try running Slackémon locally:

    git clone https://github.com/tdmalone/slackemon.git
    cd slackemon
    heroku local # OR foreman start

You may need to run `sudo heroku local` / `sudo foreman start` instead, and there may be other dependencies you need to install on your system - follow the errors if required!

Once you're done, you should be able to access a local server at http://localhost:5000. If you get permission errors relating to `/tmp/heroku.fcgi.5000.sock`, open a new shell and run:

    sudo chmod 0667 /tmp/heroku.fcgi.5000.sock

<small>(Thanks to [Andrew Berezovskyi](https://berezovskyi.me/2015/02/deploying-sample-silex-app-to-heroku/) for the tip).</small>

This is not an officially support method of running Slackémon, yet. But it is included here for completeness.