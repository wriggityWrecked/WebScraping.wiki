## Slack and bots

I originally thought using email could be fun, but then I wanted an easy way to mute scrapers with various levels (e.g. a particular scraper could be very spammy given scheduling routines, etc). After searching it seemed that [Slack](https://github.com/slackapi/python-slackclient) was one of the best platforms given the ability to mute separate channels, limiting exposure to a TEAM (specific people) and both desktop + mobile notifications. I was surprised at how easy it was to go through their process, which is:

* login to slack / create account, usual new user setup
* create a slack team
* create a slack app (bot -  https://api.slack.com/slack-apps) specific to this team
* obtain your app token and protect it (http://slackapi.github.io/python-slackclient/auth.html#handling-tokens)
* read the docs: http://slackapi.github.io/python-slackclient/

and that's really about it. The method slackTools.postMessage is fairly simple and provided a convenient test fixture. 

One caveat that I found: their API didn't seem to like multiple instances of a SlackClient, where in this case the destruction of a client would cause a WebSocketConnectionClosedException to be thrown. A crude workaround, for a slack bot receiver that I want to run for a long period of time, was:

     while True:

        sc = SlackClient( slackToken )

	try:
            ...

	except WebSocketConnectionClosedException:
		exc_type, exc_value, exc_tb = sys.exc_info()
		print 'Caught ' + str( traceback.format_exception( exc_type, exc_value, exc_tb ) )
		#try to re-connect
		sc.rtm_connect() 

The receiver needs some work though: the eventual goal is to run a python Slack module that is centralized for multiple scrapers, where scrapers are started in separate threads and post their messages to a multiprocessing Queue. This queue would then be drained by the slackbot process (or some other worker). This approach would be nice because a scraper would be manually started by a user via slack commands in a channel, instead of relying on scheduled threads in a single process (we can't restart the TwistedReactor so separate processes are needed, see [Running Periodically](https://github.com/wriggityWrecked/WebScraping/wiki#running-periodically)). 