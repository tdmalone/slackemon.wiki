*These instructions are currently under construction.*

1. Click this button: &nbsp; [![Deploy to Heroku](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy)
1. Sign in to Heroku if you need to, and follow the instructions on screen
1. Follow the main instructions for setting up the Slack side of things in [the README](https://github.com/tdmalone/slackemon/blob/master/README.md)
1. When you get to setting up environment variables From your Heroku app screen, navigate to the *Settings* tab, and click *Reveal Config Vars*. You'll need to add at least the 6 required config variables here, which you can find at the top of [.env.example](https://github.com/tdmalone/slackemon/blob/master/.env.example).
1. TODO: A method for using a data store on Heroku (for caching of API data + storing local player data).
1. TODO: A method for setting up cron on Heroku.
1. TODO: Add optional steps for setting up automatic updates (redeployments) from GitHub every time a new version of Slackémon is released.

More instructions coming soon.