# Background

This page provides some historical and statistical background to the
discussion on modernizing the DELPH-IN collaboration infrastructure
during the [2020 Annual
Summit](http://moin.delph-in.net/VirtualSchedule).

# A Little Bit of History

    $ whois delph-in.net | grep Date
    Updated Date: 2019-12-04T14:35:04
    Creation Date: 2002-12-19T21:45:28
    Registrar Registration Expiration Date: 2020-12-19T21:45:28

In 2020, some [50,000 visits](/traffic.delph-in.net) to DELPH-IN web
pages per month (excluding SVN, WeSearch, and probably the ERG
demonstration).

Used to be hosted as part of Norwegian HPC services (at Oslo
University), which gave premium up-time and availability. National HPC
is moving away from Oslo (to Northern Norway, later to Finland), which
will make it harder for [StephanOepen](StephanOepen) to continue support
of these services.

# Public (Outward-Facing) Web Pages

<http://www.delph-in.net>

Hosted in Mediawiki (1.16) with MySQL back-end. Maintained by the
DELPH-IN standing committee (average two edits per year since 2013; last
edit in August 2017). Practically unmaintained ... candidate for
removal.

# The Wiki (You are Here)

<http://moin.delph-in.net>

Hosted in MoinMoin (version 1.9.3, current is 1.9.10; both require
Python 2.7). Some 34,000 pages and 12,000 users (has been frequent
target of spam attacks).

# SubVersion

<http://svn.delph-in.net>

|                      |          |             |
|----------------------|----------|-------------|
| *repository*         | *gbytes* | *revisions* |
| ERG                  | 36       | 2090        |
| [DeepBank](DeepBank) | 27       | 1306        |
| LKB                  | 0.9      | 4724        |
| Burger               | 0.002    | 5           |
| KRG                  | 0.3      | 107         |

# Mailing Lists

<http://lists.delph-in.net>

Five or so (of originally 16+) mailing lists remain active (developers,
erg, logon, sdp-users, and standing) remain active. Most are very
low-traffic in recent years, with occasional spikes on developers.
Archives are about 3.5 gbytes for 28,519 message (306 mbytes and 3084
messages for developers).

# ERG On-line Demonstration

<http://erg.delph-in.net>

    $ for i in 2010 2011 2012 2013 2014 2015 2016 2017 2018 2019 2020; do
    echo -n "${i}: "; egrep -- "-[a-z]{3}-${i} " pure.txt | wc -l; done;
    2010: 3578
    2011: 5124
    2012: 5653
    2013: 8419
    2014: 17703
    2015: 26950
    2016: 69790
    2017: 85862
    2018: 263998
    2019: 59154
    2020: 222654

# WeSearch Semantic Graph Query

<http://wesearch.delph-in.net>

Built using Java Enterprise technologies (Apache Jena, Apache Tomcat,
and others), hence near-trivial to maintain and adapt for adult software
engineers. The original developer ([MilenKouylekov](/MilenKouylekov))
has moved on, so remaining support at UiO (practically) is limited to
keeping the current versions running in support of the [Semantic
Dependency Parsing](http://sdp.delph-in.net) community. Hosted on (what
used to be) relatively 'beefy' hardware (256 gbytes of RAM, 2 tbytes of
solid-state RAID5).

# Semantic Dependency Parsing

<http://sdp.delph-in.net>

# SWEAGLESW (ACE, FFTB, etc.)

# Matrix Customization (UW)

# Discourse Forum (UW)

<https://delphinqa.ling.washington.edu/>

# DELPH-IN Visualizations (M$ GitHub)

<http://delph-in.github.io/delphin-viz/demo/>

# Linguistic Type Databases

# Notes (by Emily M. Bender)
