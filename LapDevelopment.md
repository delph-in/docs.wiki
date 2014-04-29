# Background

These pages are intended for LAP-internal use, to aid communication
among developers. As such, they complement the LAP
\[\[<https://sympa.uio.no/ifi.uio.no/info/lap-developers%7Cemail> list\]
and the \[\[<http://svn.emmtee.net/lap%7CSVN> repository\].

# LAP Components

LAP provides (language) processing services, e.g. segmenting a document
into sentences and tokens, tagging parts of speech, and syntactic
dependency parsing. We will refer to individual processing steps (e.g.
sentence segmentation) as *tools*, and to a (posibly singleton)
configuration of tools (e.g. the above pipeline) as a *workflow*. All
tools available through LAP are maintained in a version controlled
repository, dubbed the *LAP Tree*.
