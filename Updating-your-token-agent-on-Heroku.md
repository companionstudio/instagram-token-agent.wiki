The Heroku button featured in the project Readme is great for deploying the latest version of the app, but it doesn't help you to update your app once it's deployed. There are two options for updating your app:

* I'm comfortable with command-line Git.
* I don't want to use the command line.

# Using Git from the Command Line

Follow these steps to update your heroku app with the latest version of Instagram Token Agent.

1. Clone the repository to your machine `git clone https://github.com/companionstudio/instagram-token-agent.git`
1. Add the remote for your app on Heroku: `heroku git:remote -a [YOUR_HEROKU_APP_NAME]`
1. Push the latest version of the agent to Heroku: `git push heroku`

That's it. Your app will restart and be running the new version.

# Updating without the command line 

This method uses [GitHub's desktop app](https://desktop.github.com/), so download and install that if you haven't already. These steps are based on GitHub for Mac, but they should be very similar on Windows or Linus.

1. In Github desktop, clone the instagram-token-agent repository: `companionstudio/instagram-token-agent`
2. Go to _Repository → Repository Settings_ https://git.heroku.com/token-friend-tester.git  

