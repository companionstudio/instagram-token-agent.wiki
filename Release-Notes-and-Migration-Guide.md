Important changes between versions, including any migration steps you'll need to take when upgrading.

## 1.0.1 (August 1, 2020)

Changes related to complying with Heroku's app guidelines and preventing potential abuse.

### Required steps when upgrading

You'll need to make sure your `ALLOWED_DOMAINS` setting on Heroku is set up with the domain you'd like to show your Instagram feed on. 

### Key changes

* Enforce ALLOWED_DOMAINS list
* Identify the agent with User-agent string of `Instagram Token Agent`

## 1.0.0 (July 2, 2020)

Initial version of the app.