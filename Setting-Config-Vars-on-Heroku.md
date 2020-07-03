Instagram Token Agent requires a few _Config vars_ (AKA Environment Variables) to work. Some of these you'll supply when deploying your app, and you can make changes to them in the Heroku Dashboard, under _Your App > Settings > Config Vars_.

Here's a list of variables and their effects:

| Key  | Description  | Default  |
|---|---|---|
| `HIDE_HELP_PAGES` | Set to `true` to turn off the setup pages that aren't needed in production.  | none (Help pages display by default) |
| `ALLOWED_DOMAINS`  | White-list of the domains that can request the token via JS snippet or JSON object | Your app's own herokuapp.com domain  |
| `REFRESH_MODE`  | How should the refresh schedule work? Currently, only 'cron' is allowed, which refreshes on a set schedule | `cron`  |
| `REFRESH_FREQUENCY`  | How often should we refresh the token? Currently 'daily', 'weekly', 'monthly' are supported.  | `weekly`  |
| `JS_CONSTANT_NAME` | Set the name of the constant provided by the JS snippet  | `InstagramToken` |

