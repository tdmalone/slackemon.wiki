First up, click this button!

[![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)

Sign in/up to Heroku if you need to, and follow the instructions on screen. Note that you'll also need an [AWS](https://aws.amazon.com/) account, because we'll need to store assets on S3. You'll be asked for your AWS access details during the Heroku set up process, including the name of two existing S3 buckets: one for public read access of image assets, and another for private access for game data storage.

You'll also be asked for access details to your Slack organisation. To get the Slack side of things set up, follow the main instructions in [the README](https://github.com/tdmalone/slackemon/blob/master/README.md). The environment variables step is already taken care of for you during the Heroku set up, but everything else needs to be done.

Once you're set up in Slack, AWS and on Heroku, you'll need to set up cron, as discussed in the README. Probably the simplest method of doing this at the moment is to use an external service such as [cron-job.org](https://cron-job.org/) (Heroku _does_ offer a scheduler, but it doesn't have the granularity that Slackémon needs at present). Create an account on cron-job.org, and set up a cron for ___every minute___ to call your Heroku server like this:

`https://your-app-name.herokuapp.com/cron.php?token=XXXXXXXXXXXXXXXXXXXX`

In the URL above, you'll need to replace the token with the value of the `SLACKEMON_CRON_TOKEN` environment variable that was set up when you installed the app (you can find it under the _Settings_ tab of your app, after clicking _Reveal Config Vars_). This token prevents people from stumbling across and invoking the cron script unauthorised.

If you've followed all these steps, including the normal Slack setup steps in [the README](https://github.com/tdmalone/slackemon/blob/master/README.md), it's time to start playing! You should now be able to run `/slackemon` anywhere in your Slack team to start the quick user onboarding process 👍 

### Things to keep in mind

* We're currently using AWS as both an image cache, a data cache, and a _data store_. The latter of these is potentially a problem, due to AWS being an [eventually consistent](https://en.wikipedia.org/wiki/Eventual_consistency) filesystem. It is theoretically possible that some player and battle data could be lost, overridden, or temporarily step back in time. In addition, there is no concept of file locking built in: a player trying to perform certain actions simultaneously, across different Slack messages or button actions, could potentially also find they lose some data. This will be redesigned at some point, likely using a Redis or Postgres solution on Heroku. **See [this issue](https://github.com/tdmalone/slackemon/issues/21) for more details.**

* Due to the cron running every minute, your Heroku dyno will **always be active**, even when you or others on your Slack organisation aren't using Slackémon. There are enough hours on a **verified** free Heroku plan to keep Slackémon running 24/7, as long as you don't have any other apps using up those hours. You can limit your cron when setting it up to only run during waking hours if you want to curb this a little, however with the present version of Slackémon this can cause issues if people are battling while the cron isn't running. A future version of Slackémon will make it easier to turn the app off completely during certain hours.

### Todo's

* The S3 buckets could probably be created automatically via the AWS API

* We should add optional steps for setting up automatic updates (redeployments) from GitHub every time a new version of Slackémon is released.