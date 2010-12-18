# Background

Given a lattice of lexical hypotheses,
<sub>a</sub>L<sub>b</sub><sup>i</sup>, and a tagger
t<sup>j</sup>(<sub>a</sub>L<sub>b</sub><sup>i</sup>), develop a filter
function, filter(<sub>a</sub>L<sub>b</sub><sup>i</sup>,
t<sup>j</sup>(<sub>aL</sub>b<sup>i</sup>)), -&gt; (0,1) that discards
unlikely lexical hypotheses.

One such filter function is to intuitively map PTB tags output from the
TNT tagger onto LE Types:

-   t<sup>j</sup>(<sub>a</sub>L<sub>b</sub><sup>i</sup>) :
    map<sub>t</sub>(t<sup>j</sup>(<sub>a</sub>L<sub>b</sub>)) =
    map<sub>l</sub>(<sub>a</sub>L<sub>b</sub><sup>i</sup>) =&gt; 1

    -   map<sub>t</sub>() ∩ map<sub>l</sub>() ≠ ∬

# Related Work

-   Rebecca Driden (2009),
    \[<http://www.dridan.com/research/papers/dridan-phdthesis.pdf> Using
    Lexical Statistics to Improve HPSG Parsing\], PhD Thesis, Saarland
    University
