Presently Upvote **requires** that you configure _at least one_ OmniAuth provider so that users can register. There is an (open issue)[https://github.com/upvote/upvote/issues/10] to support a traditional, "organic" registration method. Presently, Twitter, Facebook and GitHub are supported out-of-the-box, though forking the codebase and adding your own should be trivial. For more on that route, see the (https://github.com/intridea/omniauth)[OmniAuth] documentation.

Each provider requires that you set up an app with them (free and easy, see links below). Each provider will issue you an **API key** and **secret token** (these may have different names depending on the provider you select).

## Using the 'Deploy to Heroku' Button


### Twitter

### Facebook



  "env": {
    "APP_SECRET_TOKEN": {
      "generator": "secret"
    },
    "TWITTER_API_KEY": {
      "description": "Twitter OAuth API Key. See https://apps.twitter.com/ to create one."
    },
    "TWITTER_API_SECRET": {
      "description": "Twitter OAuth API Secret."
    },
    "GITHUB_CLIENT_ID": {
      "description:": "GitHub Application Client ID. See https://github.com/settings/applications to create one.",
      "required": false
    },
    "GITHUB_CLIENT_SECRET": {
      "description:": "GitHub Application Secret Key",
      "required": false
    },
    "FACEBOOK_APP_ID": {
      "description:": "Facebook App ID. See https://developers.facebook.com/apps/ to create one.",
      "required": false
    },
    "FACEBOOK_APP_SECRET": {
      "description:": "Facebook App Secret Key",
      "required": false
    }
  },