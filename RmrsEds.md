# Background

This page provides some semi-formal and semi-technical background on the
so-called *Elementary Dependency Structures* (EDS, or at times also
EDs), a reduction of full MRS formulae to a variable-free form, i.e. a
semantic dependency graph. The original motivation for this
representation was ease of downstream processing (for an information
extraction application, say), but EDS since its 2002 inception has found
a number of DELPH-IN-internal applications, typically where it is
desirable to 'break down' a full meaning representation into relevant,
variable-free component pieces: designing so-called discriminants for
semantics-based treebanking (Oepen & Lønning, 2006), for example;
features encoding co-occurence of semantic predicates in parse
disambiguation (Fujita, et al., 2007); or granular semantic parser
evaluation (Dridan & Oepen, 2011).

# A First Example

Following is the Elementary Dependency Structure (EDS) associated with
the (preferred) ERG analysis of the sentence *Abrams promised the dog to
bark.*

      {e2:
       _1:proper_q<0:6>[BV x5]
       x5:named<0:6>("Abrams")[]
       e2:_promise_v_1<7:15>[ARG1 x5, ARG2 x10, ARG3 e16]
       _2:_the_q<16:19>[BV x10]
       x10:_dog_n_1<20:23>[]
       e16:_bark_v_1<27:32>[ARG1 x5]
      }

Semi-formally, the above structure is a dependency graph where nodes are
labelled (among other things) with semantic predicates (e.g. proper\_q
or \_dog\_n\_1) and arcs are labelled with semantic argument roles (e.g.
ARG1, ARG2, or BV). Node labels can optionally be suffixed with
so-called *characterization* pointers, e.g. &lt;7:15 on the
\_promise\_v\_1 predicate; more on these below.

For unique reference (in the textual format depicted above), each node
further has a node identifier (e.g. \_1 or x5, prefixed to node labels
and separated by a colon), which serves to depict node occurences in
argument positions, i.e. as the target of an incoming dependency arc.
While node identifiers in EDS may superficially resemble logical
variables in an underlying MRS, they formally have a very different
(non-variable) status and could be uniquely renamed without any loss of
information or generality.

Consider our example above: the fourth line renders the node identified
as e2 and labelled with the predicate \_promise\_v\_1 (at
characterization &lt;7:15&gt;). This node has three outgoing dependency
arcs, labeled ARG1, ARG2, and
ARG31, pointing to nodes x5, x10, and e16\`, respectively. Outgoing arcs
are depicted as a comma-separated list enclosed in a pair of square
brackets following each node label; nodes without any outgoing arcs will
have an empty such list (as do for example nodes x5 and x10).

Some predicates may be parameterized, i.e. they take one or more
constant arguments. In our running example, this is true of the named
predicate (the label of dependency node x5), which shows its parameter
enclosed in a pair of parentheses, following the predicate and
characterization (if any).

Finally, the root node of the dependency graph is identified by the node
identifier immediately following the opening curly brace (on the first
line), i.e. in our running example node e2 is the root of the graph.

# Reflections on Selected Phenomena

# Breaking Up Things Further: EDS Triples

      {
        proper_q<0:6> BV named<0:6>(Abrams)  
        _promise_v_1<7:15> ARG1 named<0:6>(Abrams)  
        _promise_v_1<7:15> ARG2 _dog_n_1<20:23>  
        _promise_v_1<7:15> ARG3 _bark_v_1<27:32>  
        _the_q<16:19> BV _dog_n_1<20:23>  
        _bark_v_1<27:32> ARG1 named<0:6>(Abrams)  
      }

# Software Support in DELPH-IN Tools

# References
