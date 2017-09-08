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
