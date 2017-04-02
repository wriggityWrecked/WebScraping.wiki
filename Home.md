This is a simple project aimed at implementing an automated webscraper using Python and Linux. The main parts of the problem are:

1. Define a set of "interesting" web scraping spiders
2. Compare datasets between scrapes
3. Use an alert mechanism to publish new, compared data
4. Setup on a dedicated linux box
5. Run spiders periodically

## **Item 1**:
The main utilization is the  [Scrapy](https://scrapy.org/) library, where each site is implemented as a spider. Since many of the same routines are used, as the sites scraped are similar, a scraper object was defined which encapsulates much of the desired behavior previously copy + pasted from various scripts. 

##**Item 4**:
I chose to use a [RaspberryPi](https://www.raspberrypi.org/) for a few reasons, but mainly because I've always wanted to play with one. The setup with their [NOOBS](https://www.raspberrypi.org/downloads/noobs/) was surprisingly effortless and fairly quick. Once that completed then then usual enable ssh / disable default user / linux sysadmin work came into play, but I needed to do the following for library support:

```bash
sudo apt-get install vim libxml2-dev libxslt-dev python3-dev python-dev python-lxml libffi-dev libssl-dev

sudo pip install scrapy

sudo pip install twisted --upgrade

sudo pip install pprint

sudo pip install pyopenssl --upgrade

sudo pip install cryptography

sudo pip install pyasn1 --upgrade
```