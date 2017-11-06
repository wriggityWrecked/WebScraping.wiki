# Overview

This is a simple project aimed at implementing an automated web-scraper using Python on Linux / OSX. The problem I wanted to solve was scraping "near real-time"* web inventory of product and sending alerts when new product was added. After searching around it seemed that this could be accomplished relatively quickly in Python and after a simple test script I started down the rabbit hole....

The main parts of the problem are:

1. Define a set of "interesting" web scraping spiders to harvest site inventory and store locally ([link](https://github.com/wriggityWrecked/WebScraping/wiki/Scrapy-and-Spiders))

2. Compare datasets between scrapes and determine results ([link](https://github.com/wriggityWrecked/WebScraping/wiki/Scrapy-and-Spiders))

3. Use an alert mechanism to publish new, compared data ([link](https://github.com/wriggityWrecked/WebScraping/wiki/Slack-and-bots))

4. Setup on a dedicated linux box ([link](https://github.com/wriggityWrecked/WebScraping/wiki/RaspberryPi))

5. Run spiders periodically ([link](https://github.com/wriggityWrecked/WebScraping/wiki/Running-Periodically))

6. (For fun) Learn a bit more about Python, its concurrency / multiprocessing, and proper style (https://www.python.org/dev/peps/pep-0008/, https://google.github.io/styleguide/pyguide.html) with the exception that I sometimes comment code a lot. ([link](https://github.com/wriggityWrecked/WebScraping/wiki/Python))

*This is problematic if you don't want to get banned and don't want to use a proxy service, so "near real-time" is used somewhat liberally.