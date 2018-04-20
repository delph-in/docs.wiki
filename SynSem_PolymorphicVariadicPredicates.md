# Problem Statement

In the ERG meaning representations (and in logic-based semantics, more
generally), how to deal with variation in the number and types of
semantic arguments?

Survey what other broad-coverage initiatives do, e.g. EngValLex,
PropBank, FrameNet, OntoNotes, AMR, etc.

# Reading List

-   [Fillmore
    1986](https://journals.linguisticsociety.org/proceedings/index.php/BLS/article/download/1866/1638)
    Pragmatically controlled zero anaphora

-   [Fillmore
    2007](https://books.google.no/books?hl=en&lr=&id=2iiLDr9FJJYC&oi=fnd&pg=PA129&dq=fillmore+definite+null+instantiation&ots=mFM3r34jH5&sig=nBccOt1vplGN-uqMK8d_EjwNs4c&redir_esc=y#v=onepage&q=fillmore%20definite%20null%20instantiation&f=false)
    Valency Issues in FrameNet

-   [Johnson and Fillmore
    2000](http://delivery.acm.org/10.1145/980000/974313/p56-johnson.pdf?ip=193.157.118.135&id=974313&acc=OPEN&key=4D4702B0C3E38B35%2E4D4702B0C3E38B35%2E4D4702B0C3E38B35%2E6D218144511F3437&__acm__=1523876575_25770daa723fe7d7737cea01327f479f)
    The FrameNet tagset for frame-semantic and syntactic coding of
    predicate-argument structure

-   Grimshaw

-   [Koller & Lascarides
    2009](http://aclweb.org/anthology/E/E09/E09-1052.pdf)

-   ([Kilgariff
    1997](https://link.springer.com/article/10.1023/A:1000583911091) I
    don't believe in word senses)

-   [Flickinger et al
    2005](https://pdfs.semanticscholar.org/57e3/8ae47e81824a74f8af46e8d90c0d4c540211.pdf)
    Sem-I Rational MT

# Resources to Review

-   ERG Lexicon

-   Prague valency lexicon

-   VerbNet

-   FrameNet

-   Levin, B. (1993) English Verb Classes and Alternations: A
    Preliminary Investigation, University of Chicago Press, Chicago, IL.

# Clear Cases

-   Argument still there semantically even when dropped: *eat*

-   Argument gone semantically if not satisfied syntactically: *kick*

-   Argument can be NP or CP/S: *report*

-   Accepts clausal complement only: *contend* ... but FrameNet provides
    an example with *and X contends the latter*, so we need a better
    example here.

# Examples

## deny

FrameNet lists two frames for *deny*,
[Affirm\_or\_deny](https://framenet2.icsi.berkeley.edu/fnReports/data/lu/lu18238.xml?mode=lexentry)
and
[Prevent\_or\_allow\_possession](https://framenet2.icsi.berkeley.edu/fnReports/data/lu/lu14972.xml?mode=lexentry).
On examining the annotated data, we found the following valence frames,
and aligned them with the *disavow* and *decline* like senses:

|       |               |             |
|-------|---------------|-------------|
|       | disavow (1,3) | decline (2) |
| V-ing | ✓             |             |
| S\|CP | ✓             |             |
| NP    | ✓             |             |
| NP NP |               | ✓           |
| NP PP |               | ✓           |

With example arguments:

|       |                   |                                          |
|-------|-------------------|------------------------------------------|
|       | disavow (1,3)     | decline (2)                              |
| V-ing | cheating          |                                          |
| S\|CP | that they cheated |                                          |
| NP    | the rumor         |                                          |
| NP NP |                   | the petitioners; the request; Kim a kiss |
| NP PP |                   | a kiss to Kim                            |

Note1: In the NP, NP frame, either of the NPs can go missing, but not
both at once: \*Kim denied. Note2: FrameNet has one instance of
something like *deny a request* classified with the frame that otherwise
has the disavow senses. We think this is probably an annotation error.

### Options

    deny_v_1(e,x,h)                      deny_v_1(e,x,p)
    deny_v_3(e,x,x)
    deny_v_2(e,x,x,x)                    deny_v_2(e,x,x,x)

Would like to know how each of these options (as well as always getting
the same predicate symbol) look to a logically-inclined semanticist.
Which is preferable? Is there yet something different that would be
better?

Observations: In this case at least, the analysis is consistent with the
approach to having the Sem-I do the refining, since the information
needed to distinguish between the predicate symbols is all apparent in
the ERS. Exception: Since both ARG2 and ARG3 are syntactically optional
in deny\_v\_2, how would we know which way to specialize *NP denies NP*?
Alternatively, how do we know when to put in ARG3, especially given that
in *NP denies NP*, the second NP could be either ARG2 or ARG3?

-   *Kim denied the rumor.*

-   *Kim denied the request.*

-   *Kim denied the petitioners.*

This entails two separate lexical entries, which could then have
different PRED values.

More data:

-   *Kim denied to Sandy that Pat arrived.*

-   %*Kim denied the rumor to Sandy.* -- corpus study needed

-   \**Kim denied to Sandy cheating.*

-   \**Kim denied cheating to Sandy.*

Interesting that the addressee is available for CP complement but not
the VP one. Necessarily unexpressed in VP frame, but still there in the
semantics?

-   ?*He denied my having received any bribes.*

-   \**He denied me having received any bribes.*

Are gerunds similar in semantic type to CPs and nouns like *rumor*?

-   *I resent that he sang that song.*

-   *I resent his singing of that song.*

Is *rumor* something like a proposition in its semantics? But:

-   *I deny most rumors that circulate about me.* -- clearly quantified

-   *Kim denied every annoying rumor.* -- what is *annoying* modifying?
    Is it the content that's annoying? The frequency of the repetition?

-   *I deny every false rumor.* -- clearly the content is false.

-   *The whispered rumors of his affairs*

-   *The frequent rumors of his affairs*

The word *rumor* requires something above the content, that the story
had been passed from person to person --- but what *deny* targets is the
content.

-   *It was frequently rumored that Kim would quit.* -- Suggests that
    *the frequent rumors* has *frequent* modifying the event of
    rumoring.

Are there predicates that just want the propositional content in their
complements and can't take individuals? *hope*, *insist*, ... Dan has
created a list.

Deny seems to want to take as its complement a proposition that has been
asserted to be true --- some nouns carry this for the propositions they
package, some don't. So one can deny a rumor, a claim, a conclusion but
not a hypothesis, theory, hope or suspicion. The nouns that deny can
take denote a communicative event with a truth value assigned. Deny
asserts the opposite of that truth value. *belief* can't be a complement
because it's an attitude about truth but not communicative. Deficient in
both ways: *wager*, *likelihood*.

*Deny* with a CP complement presupposes that someone believes that the
CP is true.

*Deny a request* similarly involves one actor pushing for one state of
affairs (that they request) and the other pushing back the opposite
(denying the request). Both *rumor* and *request* case involve flipping
like this.

Request case also has the communicative act property: *Kim denied Sandy
a kiss* suggests that Kim knew Sandy wanted a kiss.

*The supervisor denied the employee a raise* in the case where the
person who put in the request was HR (and the employee never knew).

*The guard denied the prisoner his 10 minutes in the sun.* Allowed every
day, standing request/expectation. Guard prevents it happening one day;
*deny* is still good here even if prisoner said nothing.

In basketball --- player A goes up to make a shot which player B blocks
at the basket: Denied! *Cleo was on her way to Oslo. She had even gotten
on the plane. And then: Denied!* That *denied* is passive not past
tense.

*I denied him his rights.* *I denied her the privilege.* Again: Standing
expectations?

@*The deputy president said for those such as MaMbeki, the struggle
against apartheid was inherently a struggle to reclaim their birthright
as a people, as successive racist regimes denied them their citizenship,
dignity and identity.*
([source](https://mg.co.za/article/2014-06-14-mambeki-a-heroine-of-peace))
--- what's being denied is the ability to claim or benefit from
citizenship, dignity and identity.

*NdT denied the solar system its 9th planet*: What's being denied is the
community's shared belief in 9 planets, but also the thing we enjoyed
which was having 9 planets.

*Mom denied my sister her green peas* -- not okay if said sister hates
peas.

Attempting to get just one sense for request/rumor cases, with all
differences following from unsettled v. settled:

|                                                    |                                              |
|----------------------------------------------------|----------------------------------------------|
| **request type**                                   | **rumor type**                               |
| prop content *p* through coercion from NP          | prop content *p* directly or through package |
| unsettled                                          | settled                                      |
| for some agent it's a good thing that p (become) + | communicative event asserts p -&gt; +        |
| rights? attempts? states?                          |                                              |
| flips potential for + to -                         | flips + to - by asserting                    |

*request* type takes a much broader range of nouns, but can get that
from "p (become) +" being good for agent A.

The only thing that doesn't fall out is the lack of communicative event
on the unsettled/request side.

Antonym: *grant*, seems to work in both cases. *I grant you that belief*
--&gt; only works in the unsettled case, which is predicted. *I grant
you the ability to hold that belief.*

More ex from [FrameNet](/FrameNet): *deny any wrong-doing* *deny any
mistakes* ... interpreted as charges/claims that there had been
wrong-doing or mistakes. Needs to be coerced into proposition with
presupposed communicative event.

In settled case *denied the rumor to everyone* : everyone can include
people who didn't assert the rumor in the first place; addressee of
second assertion, not speaker of first. In unsettled case *denied x y*
or *denied y to x* : y has to be the person for whom "p (become) +" is
beneficial.

Would we see the same thing for *grant*?

# Other Wiki Pages

-   [FeforDroppedArguments](FeforDroppedArguments)

-   [TheAbbey/Chrysalis2014Arity](TheAbbey_Chrysalis2014Arity)

-   [TheAbbey/Chrysalis2014OpenEndedPredicates](TheAbbey_Chrysalis2014OpenEndedPredicates)

-   [SaarlandSententialArgument](SaarlandSententialArgument)

-   [TheAbbey/Chrysalis2014Nominalization](TheAbbey_Chrysalis2014Nominalization)
