If you were previously using [Memebot](https://github.com/corbindavenport/memebot), it's fairly easy to upgrade to Tootbot. However, there are some things you should know:

* **Context tweets are no longer supported.** Instead, Tootbot adds the Reddit thread link to the main tweet. Due to Twitter no longer showing replies in chronological order (on most clients), context tweets would often be hidden below other replies, thus making it harder for followers to find the original Reddit link.
* **Repost protection is no longer supported.** The repost protection feature often caused issues, and introduced unnecessary complexity to Memebot's code. It is not available in Tootbot.
* **Tootbot can replicate Memebot's behavior.** Memebot would automatically ignore all posts that did not link to an image/GIF, but Tootbot is designed to post all types of links by default. However, you can easily go back to only posting media with a config setting. Read the below instructions for how to turn it on.

## Transitioning to Tootbot

You should install Tootbot in a new folder, and set it up like a brand new install (see [this page](https://github.com/corbindavenport/tootbot/wiki/Setting-up-Tootbot) for setup instructions). This ensures you won't experience weird bugs from an in-place upgrade.

Tootbot will ask for Twitter, Reddit, Imgur, and Twitter API keys at launch - they are not stored in `config.ini` like with Memebot. You can just paste the values from your old `config.ini` file. All of the config options that Memebot had still exist in Tootbot.

Since Tootbot is still a Python script, you run it just like you run Memebot. See [this page](https://github.com/corbindavenport/tootbot/wiki/Running-Tootbot) for instructions if you need help.

To make Tootbot function like Memebot, open the `config.ini` file and look in the `[BotSettings]` file. There is an option called `MediaPostsOnly`. If you set that to `true`, Tootbot will only post links with media (still images, GIFs, Gfycats, etc), just like Memebot did.

## New features

The main new feature in Tootbot, compared to the last version of Memebot, is the ability to post to both Twitter and [Mastodon](https://joinmastodon.org/) at the same time. Mastodon is an open-source and de-centralized clone of Twitter, with hundreds of servers (aka 'instances') that all communicate with each other.

As mentioned above, Tootbot is also more general-purpose, so you can easily create bots for subreddits not based around images.

Once you're done switching to Tootbot, please add it to [the list of accounts using Tootbot](https://github.com/corbindavenport/tootbot/wiki/Accounts-using-Tootbot)!

## Having problems?

If you're having issues moving to Tootbot, please [create an issue](https://github.com/corbindavenport/tootbot/issues) or send an email to me@corbin.io.