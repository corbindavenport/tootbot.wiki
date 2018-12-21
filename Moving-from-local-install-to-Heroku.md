Instead of setting up Tootbot locally on your own computer or server, you can now run Tootbot for free in the cloud using [Heroku](https://www.heroku.com/). This guide will walk you through the process of moving your bot from a local installation to Heroku.

**If you're setting up Tootbot for the first time ever, use [these instructions](https://github.com/corbindavenport/tootbot/wiki/Setting-up-Tootbot-(Heroku)) instead.**

## Important notes

There are some differences between running Tootbot locally and running it on Heroku. Most people won't mind these limitations, but it's important to keep them in mind:

* **You can't modify the Tootbot script.** If you need to change how Tootbot works, you should set up Tootbot locally instead. Heroku doesn't allow you to modify scripts running in the cloud, unless you install [the Heroku command line application](https://devcenter.heroku.com/categories/command-line). You can still change all of Tootbot's settings.
* **Cache works differently.** The Heroku version of Toobot uses a [Redis](https://en.wikipedia.org/wiki/Redis) database for storing Reddit links that have been posted, instead of adding them to the `cache.csv` file.

If that all sounds good to you, continue on!

## Deploying to Heroku

First, you'll need to [create a Heroku account](https://signup.heroku.com), if you don't have one already. You only need a free account. If you already have an account, go ahead and [sign in](https://id.heroku.com/login). Once you're logged in, click the button below to deploy a Tootbot application.

[![Deploy](https://www.herokucdn.com/deploy/button.svg)](https://heroku.com/deploy?template=https://github.com/corbindavenport/tootbot/tree/master)

## Configuring Tootbot

You should see a 'Create new App' page that looks like this:

![](https://i.imgur.com/ss95HFa.png)

You can set the 'App name' to whatever you want, but it's best to give it the same name as the social media account. Below that are the 'Config vars', which are all of Tootbot's settings. These are identical to the options in `config.ini`, so you can just copy and paste the values from your existing config file.

**Note about hashtags:** If you're not using the hashtags feature, make sure the `HASHTAGS` variable is set to `false`. You can't leave it blank like in `config.ini`.

You also need to enter the Reddit and Imgur API keys on this page. Tootbot stores the Reddit keys in the `reddit.secret` file, and the Imgur keys are in `imgur.secret`. Just paste your existing keys into the correct text boxes - no need to create new API keys.

### Create the app

Once you've configured all the settings and pasted in the API keys for Reddit and Imgur, click the `Deploy app` button at the very bottom of the page. Once the installation process is done (all the circles have a checkmark), click the `Manage app` button.

### Setting up Twitter API access (if Twitter posting is enabled)

Tootbot stores your Twitter API keys in the `twitter.secret` file. You'll need to create some config variables in Heroku and paste your existing keys in.

1. Go to the [Heroku dashboard](https://dashboard.heroku.com/apps) and click on the Tootbot app you just made.
2. Click the Settings tab, and click the `Reveal Config Vars` button. At the bottom of the variables list are two blank boxes, one for `KEY` and one for `VALUE`.
3. Paste `TWITTER_ACCESS_TOKEN` in the `KEY` box, then paste the Twitter Access Token from `twitter.secret` in the `VALUE` box. Then click the `Add` button.
4. Paste `TWITTER_ACCESS_TOKEN_SECRET` in the `KEY` box, then paste the Twitter Access Token Secret from `twitter.secret` in the `VALUE` box. Then click the `Add` button.
5. Paste `TWITTER_CONSUMER_KEY` in the `KEY` box, then paste the Twitter Consumer Key from `twitter.secret` in the `VALUE` box. Then click the `Add` button.
5. Paste `TWITTER_CONSUMER_SECRET` in the `KEY` box, then paste the Twitter Consumer Secret from `twitter.secret` in the `VALUE` box. Then click the `Add` button.

### Setting up Mastodon API access (if Mastodon posting is enabled)

1. Go to the [Heroku dashboard](https://dashboard.heroku.com/apps) and click on the Tootbot app you just made.
2. Click the Settings tab, and click the `Reveal Config Vars` button. At the bottom of the variables list are two blank boxes, one for `KEY` and one for `VALUE`.
3. Paste `MASTODON_ACCESS_TOKEN` in the `KEY` box, then paste the Access Token from your `mastodon.secret` file. Then click the `Add` button.
4. Paste `MASTODON_INSTANCE_DOMAIN` in the `KEY` box, then paste the domain name of the Mastodon instance you're using (e.g. mastodon.social, no 'https' or slashes) in the `VALUE` box. Then click the `Add` button.
3. Paste `MASTODON_SENSITIVE_MEDIA` in the `KEY` box, then type `false` in the `VALUE` box. If you want all media attachments on Mastodon to be marked as sensitive, type `true` instead. Then click the `Add` button.

## Turning on Tootbot

Now that all your settings and API keys are configured, you can turn on Tootbot. Click on the `Overview` tab, and click the `Configure Dynos` link. Then click the pencil icon on the right, click the switch (so it's turned on), and click `Confirm`.

![](https://i.imgur.com/OVc0pwU.png)

Tootbot should now be running. You can see Tootbot's messages by clicking the `More` button on the top right and selecting `View logs`.

If you ever want to change Tootbot's settings, just go back to the Settings tab, click the `Reveal Config Vars` button, and click the pencil icon next to whatever option you want to change. To see the description/usage instructions for each option, just look at the [deploy page](https://heroku.com/deploy?template=https://github.com/corbindavenport/tootbot/tree/master) again.

**You have to reboot Tootbot each time you change a setting.** The easiest way to reboot Tootbot is to click the `More` button on the top right of the Heroku dashboard and select `Restart all dynos`.

Make sure to subscribe to the Tootbot updates feed [via email](https://feedburner.google.com/fb/a/mailverify?uri=tootbot) or [with an RSS reader](http://feeds.feedburner.com/tootbot), so you'll be notified when a new version is available.