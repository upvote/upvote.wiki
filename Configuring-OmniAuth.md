Presently Upvote **requires** that you configure **at least one** OmniAuth provider so that users can register (note that there is an [open issue](https://github.com/upvote/upvote/issues/10) to support a traditional, "organic" registration method).

Presently, Twitter, Facebook and GitHub are supported out-of-the-box, though forking the codebase and adding your own should be trivial. For more on that route, see the [OmniAuth](https://github.com/intridea/omniauth) documentation.

Each provider requires that you set up an app with them (free and easy, see links below). Each provider will issue you an **API key** and **secret token** (these may have different names depending on the provider you select).

## Environment Variables

Upvote uses Rails' [secrets.yml](https://github.com/upvote/upvote/blob/master/config/secrets.yml) to configure these credentials. By default they are pulled from your environment config. If cloning the Upvote codebase locally, you'll want to modify your copy of `secrets.yml` to include your credentials (or export them via the command line).

For handy reference, here are the default configuration variables Upvote looks for:

* `TWITTER_API_KEY`
* `TWITTER_API_SECRET`
* `GITHUB_CLIENT_ID`
* `GITHUB_CLIENT_SECRET`
* `FACEBOOK_APP_ID`
* `FACEBOOK_APP_SECRET`

They are all optional, but unless **at least one** pair is provided, users will not be able to sign-in.

### Heroku

If deploying with Heroku, you can specify these credentials by [configuring your environment](https://devcenter.heroku.com/articles/config-vars). 

## Using the 'Deploy to Heroku' Button

If you used the "deploy to Heroku" button from the README, you'll be given a form where you can add these credentials to your environment configuration. Presently the Twitter credentials are marked as required, though you can remove that configuration from your Heroku instance at any time after deploying. There is an [open issue](https://github.com/upvote/upvote/issues/28) to change this behavior.

## Provisioning an App

### Twitter

Visit [https://apps.twitter.com/](https://apps.twitter.com/) to create an app. Ensure that the **Sign in with Twitter** setting is enabled.

You'll need your **OAuth API Key** and **OAuth API Secret**. 

### GitHub

Visit [https://github.com/settings/applications](https://github.com/settings/applications) to create an app.

You'll need your **Application Client ID** and **Application Secret Key**.

### Facebook

Visit [https://developers.facebook.com/apps/](https://developers.facebook.com/apps/) to create an app.

You'll need your **Facebook App ID** and **Facebook App Secret Key**. 