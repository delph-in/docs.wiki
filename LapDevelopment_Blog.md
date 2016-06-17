# Week 23

## Monitoring

Milen attended an USIT-internal workshop on monitoring and come home
with [great ideas](https://rt.uio.no/Ticket/Display.html?id=2161812) for
how to set up alerts when critical LAP services are in jeopardy; we
still hope to see at least an initial set of monitors implemented before
the summer break.

## Job Resources

Milen & oe just put the new scheme for [per-tool job defaults and custom
resource
specifications](https://rt.uio.no/Ticket/Display.html?id=2099594) into
production. The USIT-specific drmaa\_usit.py now resides outside of the
Galaxy tree, and the resource specifications from tools/resources.xml
and tools/jobs.xml appear to be taking effect. One way of testing these
is via the new ‘driver’ tool in the ‘test’ category, which simply
invokes the top-level LAP driver and makes it report the run-time
environment, e.g. LAP and SLURM environment variables.

## OBT Action Plan

We (milen and eman) have met and decided on action plan in order to
investigate the [errors in
OBT](https://rt.uio.no/Ticket/Display.html?id=2097066) due to wrong and
strange input. The goal of this plan is to pinpoint failures in one or
more of the following components:

1\) MTag 2) MTag wrapper 3) Rule Based Disambiguator 4) Rule Based
Disambiguator wrapper 5) Statistical Disambiguator 6) Statistical
Disambiguator wrapper.

To do so we have decided to use the Storting Data and parts of AVIS
corpus as a test data. We have discussed also the possibility of using
Norwegian Wikipedia as a source of more strange text input but decided
to postpone this step till the moment that all of the test
infrastructure in place and we have processed the other corpora. The
action plan consists of the following steps:

1\) Export to CG3 the input and output of each of the aforementioned
components. 2) Log the output and error messages corresponding to each
step. 3) Customize the lap script in order to handle a more verbose
output of relevant information.

# Week 24

Eman and Milen worked jointly on the OBT debugging sketched in week 23.
We ran a full OBT workflow on some 15000 input files from the storting
dataset and were able to find a new feature of OBT: for closing
parentheses at the end of a sentence, the pos tag occupies the slot
usually reserved for features, tricking LAP into thinking that the
end-of-sentence symbol "&lt;&lt;&lt;" is a pos and breaking sentence /
token alignment.

LAP is now patched to work with this feature, with several improvements
both in the obt wrappers and the Library (see commit messages for info).

We also started discussing avenues for overcoming the single mongodb
bottleneck in LAP/Galaxy proper. For our backdoor LAP runs, we have now
decided to launch N mongos (for instance 10) to improve performance.
Milen is launching a new batch of jobs as I am writing this, we are
hopeful we won't discover new OBT features on Monday.
