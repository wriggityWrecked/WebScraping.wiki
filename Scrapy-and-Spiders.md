## Scrapy and Spiders

The major component here is the [Scrapy](https://scrapy.org/) library, where a spider scrapes data from specified sites. Each spider can scrape specified pages, which are then parsed in a certain fashion given the implementation provided by the developer. Though I've implemented many spiders, they follow the same routine where an inventory item is found and the two main identifiers are a human readable 'name' and inventory 'id': 'id' is extremely useful because now we can compare later using the properties of maps.

Since many of the same routines are used by the scrapers calling the spiders, as the sites scraped are similar, a scraper object was defined which encapsulates much of the desired behavior previously copy + pasted from various scripts. Given that the Scrapy spider API provides an easy mechanism to save scraped data to a JSON file, this seemed like the no brainer solution to scrape and save as many libraries can utilize JSON data and it's at least human readable (great for debugging). 

While following Scrapy's best recommended practices, this was an interesting read: https://www.scrapehero.com/how-to-prevent-getting-blacklisted-while-scraping/

## Data handling
The compare_tools modules contains a few custom comparison methods to use with the scraped + saved JSON data. Care is taken to avoid unnecessary checking and dictionaries (hash maps) are used whenever possible. Once compared the results (new added data + old removed data) are persisted as a timestamped JSON file. 

## Design 

todo

Spider subclass

Scraper class

Commandline execution