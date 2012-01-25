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

Following is the Elementary Dependency Structure associated with the
(preferred) ERG analysis of the sentence *Abrams promised the dog to
bark.*

      {e2:
       _1:proper_q<0:6>[BV x5]
       x5:named<0:6>("Abrams")[]
       e2:_promise_v_1<7:15>[ARG1 x5, ARG2 x10, ARG3 e16]
       _2:_the_q<16:19>[BV x10]
       x10:_dog_n_1<20:23>[]
       e16:_bark_v_1<27:32>[ARG1 x5]
      }

Semi-formally, the above EDS is a dependency graph where nodes are
labelled (among other things) with semantic predicates (e.g. proper\_q
or \_dog\_n\_1) and arcs are labelled with semantic argument roles (e.g.
ARG1, ARG2, or BV).
