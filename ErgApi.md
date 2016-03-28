# Background

To provide a programmatic interface to the [ERG on-line
demonstrator](http://erg.delph-in.net/), a sub-set of its functionality
is available via a
[RESTful](https://en.wikipedia.org/wiki/Representational_state_transfer)
(HTTP-based) application programming interface (API). Through this
interface, parsing requests can be submitted anonymously to a server at
the [University of
Oslo](http://www.mn.uio.no/ifi/english/research/groups/ltg/), and
processing results will be returned in machine-readable form to the
requester.

As of Easter 2016, this service is still under development and has not
been broadly tested. The following terse sections aim to provide minimal
documentation to users who might want to obtain ERG parses without
creating their own installation of the DELPH-IN software stack.

# A First Example

In a nutshell, the API is accessed through HTTP GET requests to the
following base URI: <http://erg.delph-in.net/rest/0.9/parse>. There is
one required parameter, named input, to provide a string for the parser
to analyze. The HTTP response will be of type application/json and will
contain some high-level statistics about the parsing process (e.g. the
number of distinct readings and overall parsing time), as well as an
array of *result* structures. At present, two perspectives on each
parsing result are provided by default: its *derivation* tree (e.g. the
full recipe for deriving this analysis; see the
[ItsdbDerivations](ItsdbDerivations) page) and a simplification of the
associated semantics as an *Elementary Dependency Structure* (EDS; see
the [EdsTop](EdsTop) page for background).

For example, the query
<http://erg.delph-in.net/rest/0.9/parse?input=Abrams%20arrived.> will
request the on-line service to parse the string *Abrams arrived.* (note
how some special characters, including whitespace, in the input need to
be [percent-encoded](https://en.wikipedia.org/wiki/Percent-encoding)).
The JSON document returned for this query will include the following
pieces of information:

      {"readings": 1, "tcpu": 0.05,
       "results":
       [{"result-id": 0,
         "derivation": [...]
         "eds": [...]}]}

# Parameterizing the Parser

-   results: *integer* (default: 1)

-   time (tbd)

-   roots (tbd)

-   derivation: json (default), udf, or null

-   mrs (tbd)

-   eds: json (default), native, latex, or null

-   properties (tbd)

-   filter:

# Usage Example in Python

The following code snippets exemplify how to connect to the RESTful
parsing service using Python 2.6 or upwards.

    import urllib, json
    base = "http://erg.delph-in.net/rest/0.9/parse"
    input = urllib.quote("Have her report on my desk!")
    fd = urllib.urlopen("%s?nresults=5&derivation=null&input=%s" % (base, input))
    item = json.load(fd)
    eds = item["results"][0]["eds"]
    eds["nodes"][eds["top"]]["label"]
