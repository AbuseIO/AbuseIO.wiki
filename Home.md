# AbuseIO
... is a toolkit to receive, process, correlate and notify about abuse reports received by network operators, typically hosting and access providers.

The idea for AbuseIO started at [BIT](https://www.bit.nl) as SpamCheck (version 1) and AbuseReporter (version 2), but when others started to show their interest in a similair system, we've decided to create a community-driven and open source project for anyone that wants to use it. There are some similair projects however they are unnecessarily complex or require a big bag of money to use. AbuseIO's purpose is to consolidate efforts by various companies and individuals to automate and improve the abuse handling process.

At this moment we're working to release 'version 3' which is to be released in April 2015. The currently available codebase should be functional enough to get you started. All comments, ideas, bug reports or code suggestions are very welcome!

The documentation is not complete yet, but you can find us on IRC if you have any questions. This is a open source and community supported project and if you need help you can use IRC (server: irc.freenode.net, channel: #abuseio) which is the fastest way in getting help. If you can't use IRC then e-mail bart [at] abuse [dot] io (also for press and non-technical questions).


*Please note: even though Kruisdraad/Crosswire works at BIT, this does not mean BIT provides any kind of support. Please do not e-mail or call BIT for AbuseIO support.*


# AbuseIO's main features:

* Receive (through a postfix handler) abuse messages and automaticaly parse them into abuse cases
* Combine abuse message that already have an open case to reduce the amount of noise
* Classify each type of abuse and create actions on specific cases
* Create localy defined customers and/or netblocks or easily integrate your own IPAM system to resolve IP addresses to customers
* Set automatic (re)notifications per case or customer
* Allow customers to reply, close or add notes to cases, keeping them organized
* Link customers to a self help portal in case they need more clue
* Works with IPv4 and IPv6 addresses


# Available parsers:

* Any ARF formatted message
* Shadowserver (www.shadowserver.org)
* SpamCop (www.spamcop.net)
* IP Echelon (www.ip-echelon.com)
* fail2ban reporting service (www.blocklist.de)
* Junk Email Filter (www.junkemailfilter.com)
* Google Safe Browsing reports for ASN's (safebrowsingalerts.googlelabs.com)
* Project Honey Pot (www.projecthoneypot.org)
* Clean MX (http://www.clean-mx.de)
* Cyscon / C-SIRT (https://www.c-sirt.org)
* Netcraft (http://www.netcraft.com/)
* SpamExperts (https://www.spamexperts.com)
* USGO-Abuse


# Coming soon:

* Bambenek
* Arbor 
* Autoshun 
* Brute Force Blocker project
* DragonBot
* Malc0de
* abuse.ch
* Open blacklist
* Phishtank
* AbuseIX / AbuseHUB
* CI Army (http://www.ciarmy.com/#list)

# Being investigated for addition:

* http://labs.sucuri.net/?malware
* https://isc.sans.edu/xml.html
* https://isc.sans.edu/suspicious_domains.html