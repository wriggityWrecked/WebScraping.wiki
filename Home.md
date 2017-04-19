# Overview

This is a simple project aimed at implementing an automated webscraper using Python and Linux. The problem I wanted to solve was scraping "near real-time"* web inventory of product and sending alerts when new product was added. After searching around it seemed that this could be accomplished relatively quickly in Python and after a simple test script I started down the rabbit hole....

The main parts of the problem are:

1. Define a set of "interesting" web scraping spiders to harvest site inventory and store locally
2. Compare datasets between scrapes and determine results
3. Use an alert mechanism to publish new, compared data
4. Setup on a dedicated linux box
5. Run spiders periodically
6. (For fun) Learn a bit more about Python, its concurrency, and proper style (https://google.github.io/styleguide/pyguide.html) with the exception that I sometimes comment code a lot. 

## Scrapy and Spiders

The main utilization is the  [Scrapy](https://scrapy.org/) library, where a spider scrapes data from specified sites. Here is where all the fun HTML parsing happens, given the page request. Though many spiders are implemented, they follow the same routine where an item is found and the two main identifiers are 'name' and 'id': 'id' is extremely useful because now we can compare later using the properties of maps.

Since many of the same routines are used by the scrapers calling the spiders, as the sites scraped are similar, a scraper object was defined which encapsulates much of the desired behavior previously copy + pasted from various scripts. Given that the Scrapy spider API provides an easy mechanism to save scraped data to a JSON file, this seemed like the no brainer solution to scrape and save. 

While following Scrapy's best recommended practices, this was an interesting read: https://www.scrapehero.com/how-to-prevent-getting-blacklisted-while-scraping/

## Data handling
The compareInventories modules contains many custom comparison methods to use with the scraped + saved JSON data. Care is taken to avoid unnecessary checking and maps are used whenever possible. Once compared the results (new added data + old removed data) are persisted as a timestamped JSON file. 

## Slack and bots
I originally thought using email could be fun, but then I wanted an easy way to mute scrapers with various levels (e.g. a particular scraper could be very spammy given scheduling routines, etc). After searching it seemed that [Slack](https://github.com/slackapi/python-slackclient) was one of the best platforms given the ability to mute separate channels, limiting exposure to a TEAM (specific people) and both desktop + mobile notifications. I was surprised at how easy it was to go through their process, which is:

* login to slack / create account, usual setup (duh)
* create a slack team
* create a slack app (bot -  https://api.slack.com/slack-apps) specific to this team
* get your app token and don't be stupid (http://slackapi.github.io/python-slackclient/auth.html#handling-tokens)

and that's about it. The method slackTools.postMessage is fairly simple and provided a convenient test fixture. 

One caveat that I found: their API didn't seem to like multiple instances of a SlackClient, where the destructions of one client would cause a WebSocketConnectionClosedException to be thrown. My workaround, for a slack bot receiver that I want to run for a long period of time, was:

	try:
		...

	except WebSocketConnectionClosedException:
		exc_type, exc_value, exc_tb = sys.exc_info()
		print 'Caught ' + str( traceback.format_exception( exc_type, exc_value, exc_tb ) )
		#try to re-connect
		sc.rtm_connect() 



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

## Chron jobs?

WIP. I've never worked with chron before and I need fairly irregular scheduling....

It could be possible to use [Scrapyd](https://doc.scrapy.org/en/latest/topics/deploy.html#topics-deploy), but I do need to learn chron so there's that answer. 

## On Being Pythonic

I'll try to comment here about interesting pieces and link to code. 

Resources: 
 - https://google.github.io/styleguide/pyguide.html
 - https://www.pylint.org/
 - https://pypi.python.org/pypi/autopep8/
 - http://python-guide-pt-br.readthedocs.io/en/latest/writing/structure/

```bash
 pip install pylint
 pip install --upgrade autopep8
```