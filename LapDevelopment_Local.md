# Download Lap

Checkout the lap source code from <http://svn.emmtee.net/lap/trunk> to
somewhere sensible. If your setup is different, some things will
necessarily have to change.

# Bash setup

Add the following to your .bashrc and re-source it (or start a fresh
shell):

    export LAPTREE=/path/to/lap/tree
    export LAPLIBRARY=/path/to/lap/library

    ### Activate this if you want to run galaxy in lappython only
    #. $LAPTREE/etc/dot.bashrc

    ### Address to MongoDB to the local host 
    export LAPSTORE=mongodb://127.0.0.1:27017/lapstore

# MongoDB

Some notes on how MongoDB is configured on the LAP servers is available
on the LapDevelopment/MongoDB.

-   Install MongoDB via your package manager (or from source, whatever
    floats your boat); on Ubuntu, the package is simply called mongodb.

-   Create a directory for MongoDB's files. I use \~/mongodb

-   Start the server: mongod --dbpath \~/mongodb. If disk space is at a
    premium (by default, MongoDB wants to create 3GB of stuff initially)
    the --smallfiles option is your friend.

-   You can start the server as a demon with the following command:
    mongod --fork --logpath mongodb.log --dbpath \~/mongodb

# Galaxy

We also need a clean Galaxy, as the production instance has some changes
to make things work nice with Abel and such.

This assumes you install galaxy side-by-side with the production
instance (that is, in the root of the SVN checkout). If you want
something else, the file manipulation commands will necessarily have to
be different.

-   Check out the appropriate revision of Galaxy:
    hg clone -r 5c789ab4144a http://bitbucket.org/galaxy/galaxy-dist

-   Copy the tool config from the production instance to your checkout:
    cp trunk/development/galaxy/tool\_conf.xml\* galaxy-dist/

-   Remove the default tools: rm -r galaxy-dist/tools

-   Symlink in the LAP tools: ln -s trunk/tools galaxy-dist/tools

-   In the galaxy-dist directory, run the file run.sh

On Debian Sid the first run fails with the following message:

    WebError 0.8a couldn't be downloaded automatically.  You can try
    building it by hand with:
      python scripts/scramble.py -e WebError
    Fetch failed.

-   Run the indicated command python scripts/scramble.py -e WebError

-   Run run.sh again

On Ubuntu 14.04, the first run of run.sh fails when downloading eggs.
This seems to be a version conflict between the system Python's version
of some library and what Galaxy wants. It can be fixed by doing the
first invocation in a virtualenv:

-   Make sure virtualenv is installed:
    sudo apt-get install python-virtualenv

-   Set up a virtualenv: virtualenv --no-site-packages galaxy\_env

-   Activate it: . galaxy\_env/bin/activate

-   Run run.sh again

The server should now start, and subsequent runs should not require the
virtualenv.

**[ToDo](/ToDo)** And what about our custom data types (oe; 14-jan-16)?

# Test Suite

Relevant parts of the repository:

    trunk/library/python/lap/test.py
    /home/emanuel/work/lap/trunk/tree/tests/function/{eng.t|eng.txt|...}

Before committing changes, developers must make sure that all tests
pass. To run all tests, from the top level trunk directory, run:

------------------------------------------------------------------------

:warning:
