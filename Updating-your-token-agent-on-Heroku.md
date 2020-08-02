The Heroku button featured in the project Readme is great for deploying the latest version of the app, but it doesn't help you to update your app once it's deployed. To do this, follow these instructions:

First time users: both options below require you have the [Heroku Command Line tool installed](https://devcenter.heroku.com/articles/heroku-cli) and logged into your Heroku account.

From there, there are two options:

* [I'm comfortable with command-line Git](#using-git-from-the-command-line).
* [I don't want to use the command line](#updating-without-the-command-line).

# Using Git from the Command Line

Follow these steps to update your heroku app with the latest version of Instagram Token Agent.

1. Clone the repository to your machine `git clone https://github.com/companionstudio/instagram-token-agent.git`
1. Add the remote for your app on Heroku: `heroku git:remote -a [YOUR_HEROKU_APP_NAME]`
1. Push the latest version of the agent to Heroku: `git push heroku`

That's it. Your app will restart to run the new version.

# Updating without the command line 

This method uses [GitHub's desktop app](https://desktop.github.com/), so download and install that if you haven't already. These steps are based on GitHub for Mac, but they should be very similar on Windows or Linus.

1. In Github desktop, clone the instagram-token-agent repository: `companionstudio/instagram-token-agent`
2. Go to _Repository → Repository Settings_ and change the 'Primary remote repository to `https://git.heroku.com/[YOUR HEROKU APP NAME].git`
3. Got to _Repository → Push_ or hit `[CMD/CTRL] + P` to push the latest version to Heroku. This might take a few seconds.

That's it. Your app will restart to run the new version.

_Note: Github Desktop is a bit annoying, in that it doesn't provide a way to manage more than the primary remote. This means that each time you update, you'll need to change the remote to Github, pull the latest code, then change it back to Heroku, then push. If you can set up the Heroku remote in the command line (`heroku git:remote -a [YOUR_HEROKU_APP_NAME]`), you can then use GitHub Desktop to pull and push without touching the settings again._

