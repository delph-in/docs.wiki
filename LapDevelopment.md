# Background

These pages are intended for LAP-internal use, to aid communication
among developers. As such, they complement the LAP [email
list](https://sympa.uio.no/ifi.uio.no/info/lap-developers) and the [SVN
repository](http://svn.emmtee.net/lap).

# General Principles

# LAP Ingredients

LAP provides (language) processing services, e.g. segmenting a document
into sentences and tokens, tagging parts of speech, and syntactic
dependency parsing. We will refer to individual processing steps (e.g.
sentence segmentation) as *tools*, and to a (posibly singleton)
configuration of tools (e.g. the above pipeline) as a *workflow*. All
tools available through LAP are maintained in a version controlled
repository, dubbed the *LAP Tree*. Tools in the LAP Tree are
ready-to-run binaries for a reasonably recent 64-bit (x86) Linux
environment; external dependencies beyond basic operating components and
a small set of standard shared libraries are wrapped with each tool, to
make it possible to run tools from the LAP Tree without system
administrator support. To allow installation of tools from the LAP Tree
into an arbitrary location, there cannot be any configuration in terms
of absolute path names; instead, where necessary, tools can refer to
relative locations below the root of the LAP Tree, which is recorded in
an environment variable $LAPROOT.

Tools in LAP typically receive some input to be processed and upon
completion provide some result data, for example further analysis or
annotation of the input. All input and output data to LAP tools is
represented using the data model of the Linguistic Annotation Framework
(LAF). LAF annotation records (in LAP) are typically serialized in JSON
format and stored in a NoSQL [MongoDB
database](https://www.mongodb.org/). This LAP-internal repository of
annotation records is dubbed *LAP Store*.

The LAP heart, in a sense, is an instance of the [Galaxy
Framework](http://galaxyproject.org/), a software platform for
data-intensive processing originally developed for applications in
bio-informatics. Galaxy internally can be sub-divided into various
components. Following are brief characteristics of some noteworthy ones:

-   *Galaxy System User*: Galaxy runs as a non-priviliged user laportal
    (uid=226904) with Unix group laportal (gid=160632).

-   *Galaxy SQL Database*: For internal storage, Galaxy uses a PostGres
    database hpc\_lap hosted on dbpg-it-forskning.uio.no.

-   *Galaxy Data Directory*:

-   *Galaxy Web Server*:

-   *Galaxy Tool Descriptions*:
