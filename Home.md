# Overview

This is a simple project aimed at implementing an automated webscraper using Python and Linux. The problem I wanted to solve was scraping "near real-time"* web inventory of product and sending alerts when new product was added. After searching around it seemed that this could be accomplished relatively quickly in Python and after a simple test script I started down the rabbit hole....

The main parts of the problem are:

1. Define a set of "interesting" web scraping spiders to harvest site inventory and store locally
2. Compare datasets between scrapes and determine results
3. Use an alert mechanism to publish new, compared data
4. Setup on a dedicated linux box
5. Run spiders periodically
6. (For fun) Learn a bit more about Python, its concurrency, and proper style (https://www.python.org/dev/peps/pep-0008/, https://google.github.io/styleguide/pyguide.html) with the exception that I sometimes comment code a lot. 

## Scrapy and Spiders

The main utilization is the  [Scrapy](https://scrapy.org/) library, where a spider scrapes data from specified sites. Here is where all the fun HTML parsing happens, given the page request. Though many spiders are implemented, they follow the same routine where an item is found and the two main identifiers are 'name' and 'id': 'id' is extremely useful because now we can compare later using the properties of maps.

Since many of the same routines are used by the scrapers calling the spiders, as the sites scraped are similar, a scraper object was defined which encapsulates much of the desired behavior previously copy + pasted from various scripts. Given that the Scrapy spider API provides an easy mechanism to save scraped data to a JSON file, this seemed like the no brainer solution to scrape and save as many libraries can utilize JSON data and it's at least human readable (great for debugging). 

While following Scrapy's best recommended practices, this was an interesting read: https://www.scrapehero.com/how-to-prevent-getting-blacklisted-while-scraping/

## Data handling
The compare_tools modules contains a few custom comparison methods to use with the scraped + saved JSON data. Care is taken to avoid unnecessary checking and dictionaries (hash maps) are used whenever possible. Once compared the results (new added data + old removed data) are persisted as a timestamped JSON file. 

## Slack and bots
I originally thought using email could be fun, but then I wanted an easy way to mute scrapers with various levels (e.g. a particular scraper could be very spammy given scheduling routines, etc). After searching it seemed that [Slack](https://github.com/slackapi/python-slackclient) was one of the best platforms given the ability to mute separate channels, limiting exposure to a TEAM (specific people) and both desktop + mobile notifications. I was surprised at how easy it was to go through their process, which is:

* login to slack / create account, usual setup (duh)
* create a slack team
* create a slack app (bot -  https://api.slack.com/slack-apps) specific to this team
* get your app token and don't be stupid (http://slackapi.github.io/python-slackclient/auth.html#handling-tokens)

and that's about it. The method slackTools.postMessage is fairly simple and provided a convenient test fixture. 

One caveat that I found: their API didn't seem to like multiple instances of a SlackClient, where in this case the destruction of a client would cause a WebSocketConnectionClosedException to be thrown. My workaround, for a slack bot receiver that I want to run for a long period of time, was:

     while True:

        sc = SlackClient( slackToken )

	try:
            ...

	except WebSocketConnectionClosedException:
		exc_type, exc_value, exc_tb = sys.exc_info()
		print 'Caught ' + str( traceback.format_exception( exc_type, exc_value, exc_tb ) )
		#try to re-connect
		sc.rtm_connect() 

The receiver needs some work though: the eventual goal is to run a python Slack module that is centralized for multiple scrapers, where scrapers are started in separate threads and post their messages to a Queue. This queue would then be drained by the slackbot process. This approach would be nice because a scraper would be manually started by a user via slack commands in a channel, instead of relying on scheduled threads in a single process (we can't restart the TwistedReactor so separate processes are needed, see [Running Periodically](https://github.com/wriggityWrecked/WebScraping/wiki#running-periodically)).  

## RaspberryPi

I chose to use a [RaspberryPi](https://www.raspberrypi.org/) Model B for a few reasons (low cost, small form factor, useful for future hardware projects) but mainly because I've always wanted to play with one. The setup with their [NOOBS](https://www.raspberrypi.org/downloads/noobs/) was surprisingly effortless and fairly quick. Once that completed then then usual enable ssh / disable default user / linux sysadmin work came into play, but I needed to do the following for library support:

```bash
sudo apt-get install vim libxml2-dev libxslt-dev python3-dev python-dev python-lxml libffi-dev libssl-dev

sudo pip install scrapy

sudo pip install twisted --upgrade

sudo pip install pprint

sudo pip install pyopenssl --upgrade

sudo pip install cryptography

sudo pip install pyasn1 --upgrade

sudo pip install slackclient

sudo pip install pyasn1-modules --upgrade

```
Here's a link to the exact kit purchased: [Amazon](https://www.amazon.com/CanaKit-Raspberry-Complete-Starter-Kit/dp/B01C6Q2GSY)

One fun bug (when running periodically below) is to make sure the timezone is what you expect: use tzselect (https://www.raspberrypi.org/forums/viewtopic.php?t=4977&f=5). 

## Running Periodically

On first thought either chron or the python event scheduler seem like good choices, but both have drawbacks for my purposes. Given the need to circumvent bans and to not appear periodic and being unable to find a similar solution via Google, StackOverflow, etc, I decided to write my own* (https://xkcd.com/927/) scheduler because

 - for each scraper I can define a schedule dictionary for 'operating' and 'peak' hours
 - rather than running via chron, I can share information between threads easily if running in python
 - python's event scheduler won't take jobs after run is called! This was weird coming from Java and using Thread Pools / ScheduledExecutors. 

So the meat of the implementation is done in schedule.py (which is basically a dictionary utility wrapper, should probably be a class) and scheduler.py (which is kind of a hack at the moment). One of the major downsides using the Twisted Reactor is that, aside from not being able to restart the reactor, once run is called it will not execute any crawlers submitted post run (again really annoying like the python event scheduler). The current workaround is to run each scraper as a separate process from the scheduler, where the goal is to now learn about python's multiprocessing queue's to share information....

*I really don't want to be that guy that writes everything himself and would rather use existing libraries when possible, instead of reinventing the wheel. 

## On Being Pythonic

My code style is currently atrocious, so I'm currently using autopep8 religiously. Pylint is very handy, but can be very annoying at times. 

Resources: 
 - https://google.github.io/styleguide/pyguide.html
 - https://www.pylint.org/
 - https://pypi.python.org/pypi/autopep8/
 - http://python-guide-pt-br.readthedocs.io/en/latest/writing/structure/

```bash
 pip install pylint
 pip install --upgrade autopep8
```