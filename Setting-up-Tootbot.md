This guide will help you get Tootbot running on your computer or server. You will need to run some commands on your computer's terminal or command line. On Mac, you can do this from the 'Terminal' app. On Windows, type 'cmd' in the Start Menu search, and click on 'Command Prompt'.

## Download Tootbot

If you haven't already, download Tootbot to your computer. You can grab the latest .zip or .tar.gz file from the [releases page](https://github.com/corbindavenport/tootbot/releases). Unzip the file to somewhere on your computer.

## Install dependencies

Next, you will need to install Python 3. You can download the latest version from [the official Python website](https://www.python.org/downloads/).

After that, install the [tweepy](https://github.com/tweepy/tweepy), [PRAW](https://praw.readthedocs.io/en/latest/), [py-gfycat](https://github.com/ankeshanand/py-gfycat), [imgurpython](https://github.com/Imgur/imgurpython), [Pillow](https://github.com/python-pillow/Pillow), and [Mastodon.py](https://github.com/halcy/Mastodon.py) libraries. You can install everything by running this one command:

    pip3 install tweepy praw gfycat imgurpython PhotoHash Pillow Mastodon.py

## Using the config file

All settings for the bot can be found in the `config.ini` file. Open the file in any text editor and add the following info:

1. Under the [BotSettings] section, add the name of the subreddit to `SubredditToMonitor` (do not include the /r/). You can also set multiple subreddits using the `+` symbol (example: `AnimalsBeingBros+babyelephantgifs+aww`).
2. By default, the bot will wait at least 600 seconds between tweets to prevent spamming. You can change this by editing the `DelayBetweenTweets` setting in the `[BotSettings]` section.
3. By default, the bot will only look at the top 10 'hot' posts in a subreddit. You can change this by editing the `PostLimit` setting in the `[BotSettings]` section.
4. You can enable or disable NSFW posts and self-posts, by changing `NSFWPostsAllowed` and `SelfPostsAllowed` to true or false.
5. If you want Tootbot to only post media (images, GIFs, GIFV files, etc), set `MediaPostsOnly` to `true`. Keep in mind that only uploads from Imgur, Giphy, Gfycat, and Reddit will work with this feature.

## Setting up Imgur and Reddit access

First, you will have to create an application on Reddit, so Tootbot can obtain posts from Reddit:

1. Sign in with your Reddit account
2. Go to your [app preferences](https://www.reddit.com/prefs/apps) and create a new application at the bottom
3. Select the application type as 'script'
4. Add the token (seen below the name of the bot after it's generated) and the secret to the [Reddit] section of the config file

Next, you need to create an application on Imgur, so the bot can obtain direct image links from Imgur posts and albums:

1. Sign into [Imgur](https://imgur.com/) with your account, or make one if you haven't already.
2. Register an application [here](https://api.imgur.com/oauth2/addclient). Choose 'OAuth 2 authorization without a callback URL' as the app type.
3. Add the Client ID and Client secret to the `[Imgur]` section of the config file

## Setting up Twitter posting

If you want Tootbot to make posts on Twitter, you'll need to create API keys and place them in the config file:

1. [Sign in](https://dev.twitter.com/apps) with the Twitter account you want to use with the bot
2. Click the 'Create New App' button
3. Fill out the Name, Description, and Website fields with anything you want (you can leave the callback field blank)
4. Make sure that 'Access level' says 'Read and write'
5. Click the 'Keys and Access Tokens' tab
6. Click the 'Create my access token' button
7. Fill out the `[PrimaryTwitterKeys]` section in the config file with the info

To disable Twitter posting, delete everything you entered in the `[Twitter]` section of the config file.

## Setting up Mastodon posting

If you want Tootbot to make posts on Mastodon, you'll need to complete a short setup process.

1. If you haven't already, create an account on any Mastodon instance (you can find one [here](https://instances.social/)).
2. In the `[Mastodon]` section of the config file, put the name of the instance you are using in the `InstanceDomain` field. Only type the domain of the instance, not the https:// part. For example, only type `mastodon.social` or `mstdn.io`, and not `https://mastodon.social/` or `https://mstdn.io/`.
3. When you start up Tootbot for the first time, you will be asked for the email account and password for your Mastodon account. Once you enter it, an authentication key will be stored in a file called `mastodon.secret`.

To change the account Tootbot uses, just delete the `mastodon.secret` file and start up the script again. To disable Mastodon posting entirely, delete whatever you entered in the `InstanceDomain` field in the config file.

## Running Tootbot

Now that you have everything set up, you can run Tootbot. See [this page](https://github.com/corbindavenport/tootbot/wiki/Running-Tootbot) for instructions.