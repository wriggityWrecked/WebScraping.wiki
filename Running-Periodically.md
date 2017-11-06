## Running Periodically

On first thought either chron or the python event scheduler seem like good choices, but both have drawbacks for my purposes. Given the need to circumvent bans and to not appear periodic and being unable to find a similar solution via Google, StackOverflow, etc, ~~I decided to write my own* (https://xkcd.com/927/) scheduler because~~

 ~~- for each scraper I can define a schedule dictionary for 'operating' and 'peak' hours~~
 ~~- rather than running via chron, I can share information between threads easily if running in python~~
 ~~- python's event scheduler won't take jobs after run is called! This was weird coming from Java and using Thread Pools / ScheduledExecutors.~~ 

~~So the meat of the implementation is done in schedule.py (which is basically a dictionary utility wrapper, should probably be a class) and scheduler.py (which is kind of a hack at the moment).~~ 

I did write my own schedule map to be used with a scheduler class (including unit tests!), but found that this was overkill. 

One of the major downsides using the Twisted Reactor is that, aside from not being able to restart the reactor, once run is called it will not execute any crawlers submitted post run (again really annoying like the python event scheduler). The current workaround is to run each scraper as a separate process from the scheduler, where the goal is to now learn about python's multiprocessing queue's to share information....

*I really don't want to be that guy that writes everything himself and would rather use existing libraries when possible, instead of reinventing the wheel. 
