Background =

The instructions on this page are intended to provide a step by step
installation of a lap+galaxy instance with:

\* Abel Cluster Support \* FEIDE Authetification \* POSTGRES Data
Storage \* Gold Accounting

# MongoDB

As a prerequisite to LAP installation, there must be a MongoDB database
available for access by the LAP user. Some notes on how MongoDB is
configured on the LAP servers is available on the
LapDevelopment/MongoDB, but for local installations

-   Install MongoDB via your package manager, e.g.

          yum -y install mongodb-server

-   Confirm that the database directory (/var/lib/mongodb/ by default)
    is available;

-   Optionally, review MongoDB settings (e.g. in /etc/mongodb.conf and
    /etc/sysconfig/mongod);

-   Start the server and optionally enable automated start-up, e.g.

          systemctl start mongod
          systemctl enable mongod

By default, MongoDB initially allocates database space relatively
generously (at around three gigabytes, it appears). If disk space is at
a premium (as can be the case on a laptop :-), consider adding the
--smallfiles option to the start-up sequence of the MongoDB server.

# Download LAP

On the (non-Galaxy) LAP side, the following components are required: the
LAP Tree, Library, tool descriptions, and (optionally) operational
scripts.

      cd /home/laportal
      svn co http://svn.emmtee.net/lap/trunk/tree
      svn co http://svn.emmtee.net/lap/trunk/library
      svn co http://svn.emmtee.net/lap/trunk/tools
      svn co http://svn.emmtee.net/lap/trunk/operation

# Galaxy

In early 2016, there are several versions of Galaxy in use with LAP.
However, development focus now shifts towards the 2015.03 release, and
there is a pre-configured snapshot available in SVN with local
extensions (e.g. custom datatypes) and the basic configuration to use
the LAP Tool descriptions (assuming the above locations):

      cd /home/laportal
      svn co http://svn.emmtee.net/lap/trunk/local/galaxy

When using this version, no symbolic links should be required (assuming
the LAP components reside in the recommended location), i.e.
config/galaxy.ini already points to the LAP tool configuration:

      tool_config_file = /home/laportal/tools/config.xml
      tool_path = /home/laportal/tools

To start Galaxy:

      cd /home/laportal/galaxy
      ./run.sh > main.log

At this point, with a bit of luck, the built-in Galaxy web server will
be listening at http://localhost:8080.

Except for (currently, a small number of) LAP-specific extensions, this
Galaxy version corresponds to the following release:

      git clone https://github.com/galaxyproject/galaxy/
      cd galaxy
      git checkout release_15.03

# Background

The instructions on this page are intended to provide a step by step
installation of a lap+galaxy instance with:

\* Abel Cluster Support \* FEIDE Authentication \* POSTGRES Data Storage

# MongoDB

As a prerequisite to LAP installation, there must be a MongoDB database
available for access by the LAP user. Some notes on how MongoDB is
configured on the LAP servers is available on the
LapDevelopment/MongoDB, but for local installations

-   Install MongoDB via your package manager, e.g.

          yum -y install mongodb-server

-   Confirm that the database directory (/var/lib/mongodb/ by default)
    is available;

-   Optionally, review MongoDB settings (e.g. in /etc/mongodb.conf and
    /etc/sysconfig/mongod);

-   Start the server and optionally enable automated start-up, e.g.

          systemctl start mongod
          systemctl enable mongod

By default, MongoDB initially allocates database space relatively
generously (at around three gigabytes, it appears). If disk space is at
a premium (as can be the case on a laptop :-), consider adding the
--smallfiles option to the start-up sequence of the MongoDB server.

# Download LAP

On the (non-Galaxy) LAP side, the following components are required: the
LAP Tree, Library, tool descriptions, and (optionally) operational
scripts.

      cd /home/laportal
      svn co http://svn.emmtee.net/lap/trunk/tree
      svn co http://svn.emmtee.net/lap/trunk/library
      svn co http://svn.emmtee.net/lap/trunk/tools
      svn co http://svn.emmtee.net/lap/trunk/operation

# Galaxy

In early 2016, there are several versions of Galaxy in use with LAP.
However, development focus now shifts towards the 2015.03 release, and
there is a pre-configured snapshot available in SVN with local
extensions (e.g. custom datatypes) and the basic configuration to use
the LAP Tool descriptions (assuming the above locations):

      cd /home/laportal
      svn co http://svn.emmtee.net/lap/trunk/local/galaxy

When using this version, no symbolic links should be required (assuming
the LAP components reside in the recommended location), i.e.
config/galaxy.ini already points to the LAP tool configuration:

      tool_config_file = /home/laportal/tools/config.xml
      tool_path = /home/laportal/tools

To start Galaxy:

      cd /home/laportal/galaxy
      ./run.sh > main.log

At this point, with a bit of luck, the built-in Galaxy web server will
be listening at http://localhost:8080.

Except for (currently, a small number of) LAP-specific extensions, this
Galaxy version corresponds to the following release:

      git clone https://github.com/galaxyproject/galaxy/
      cd galaxy
      git checkout release_15.03

# Installing Postgres

PostgresSQL is the database used to store users data. The database is
provided by UIO DB Hotell

To install Postgres on Fedora/Redhat use the following command:

    dnf install postgresql postgresql-server postgresql-devel

For test purposes the following commands initialize postgres server on
local machine that can be used by galaxy. This server will be replaced
in the production and development version of LAP
