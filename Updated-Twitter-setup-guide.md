**This post is an updated guide for creating Twitter API keys, following [Twitter's changes to developer accounts](https://blog.twitter.com/developer/en_us/topics/tools/2018/new-developer-requirements-to-protect-our-platform.html). When these instructions are complete, they will be added to the proper wiki articles.**

### Applying for a developer account

1. [Sign in](https://twitter.com/login) with the Twitter account you want to use with the bot.
2. Once logged in, go [apply for a developer account](https://developer.twitter.com/en/apply/user).
3. When asked "Who are you requesting access for?", click the checkbox for "I am requesting access for my own personal use".
4. Twitter will ask you to explain how you will use the APIs. Type something like this:

```
1. I'm using Twitter's APIs to repost images from reddit.com to Twitter.
2. I am not analyzing any tweets.
3. I will be occasionally posting images to Twitter. The tool using the API will not interact with users in any way.
4. No Twitter content will be displayed.
```
5. Once you submit your application, you have to wait for approval from Twitter. You should receive an email in the next day or two.
6. Once you get accepted, go to the [application dashboard](https://developer.twitter.com/en/apps) and click the 'Crete an app' button.
7. Fill out the required text boxes and click 'Create' at the bottom.
8. Click the 'Permissions' tab, and make sure the Access permission says 'Read and write'
9. Click the 'Keys and tokens' tab, and click the 'Create' button underneath 'Access token & access token secret'.