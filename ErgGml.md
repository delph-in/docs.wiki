# Background

Work in progress: definition of the Grammar Markup Language (GML).

# General Syntax

To not only allow nesting but partially overlapping spans (as we expect
might be seen in HTML or LaTeX sources, for example), there is both an
opening and matching closing tag; both carry their name, e.g

      ⌊i¦text¦i⌋

To not steel 'common' characters, GML utilizes three graphic characters,
the left and right floor symbols and the broken vertical bar. These can
be embedded in GML text, using the following escape conventions

      ⌊⌋⌋
      ⌊⌊⌋
      ⌊¦⌋

These conventions mean that there cannot be empty tags, nor can there be
no content between the opening or closing bracket (⌊ and ⌋) and the
separator (¦).

What about self closing tags (for instance images)?

      ⌊img¦¦img⌋ or even ⌊img⌋?

# List of Element Types

|                      |                                                                         |                                                         |
|----------------------|-------------------------------------------------------------------------|---------------------------------------------------------|
| **Name**             | **GML markup**                                                          | **Comment**                                             |
| Heading              | ⌊=¦text¦=⌋                                                              | level as an attribute or maybe use a html-style tag     |
| Link                 | ⌊&gt;¦text¦&gt;⌋                                                        | do we need different types? optional target attribute?  |
| Template             | ⌊x¦text¦{{template-name\|par1\|par2}}¦x⌋                                | ditch the curly braces? normal or broken vertical bars? |
| Source code          | ⌊code¦text¦code⌋                                                        |                                                         |
| List                 | ⌊ol¦⌊\#¦item1¦\#⌋⌊\#¦item2¦\#⌋¦ol⌋ and ⌊ul¦⌊\#¦foo¦\#⌋⌊\#¦bar¦\#⌋¦ul⌋ ? | numbered and unnumbered; do we need parameters?         |
| List item            | ⌊\#¦item¦\#⌋                                                            |                                                         |
| Bold                 | ⌊\*¦text¦\*⌋                                                            |                                                         |
| Italics              | ⌊/¦text¦/⌋                                                              |                                                         |
| Strike through       | ⌊-¦text¦-⌋                                                              |                                                         |
| Quote                | ⌊quote¦text¦quote⌋                                                      |                                                         |
| Abbrivation          | ⌊abbr¦text¦abbr⌋                                                        | optional parameter for the extended term?               |
| Underline            | ⌊\_¦text¦\_⌋                                                            |                                                         |
| Superscript          | ⌊^¦text¦^⌋                                                              |                                                         |
| Subscript            | ⌊,¦text¦,⌋                                                              |                                                         |
| Small text           | ⌊small¦text¦small⌋ ?                                                    |                                                         |
| Big text             | ⌊big¦text¦big⌋ ?                                                        |                                                         |
| Paragraph            | ⌊p¦text¦p⌋                                                              | (?)                                                     |
| Definiton list       | ⌊deflist¦text¦defllist⌋                                                 | (?)                                                     |
| Definiton item       | ⌊def¦text¦def⌋                                                          | (?)                                                     |
| Definiton term       | ⌊term¦text¦term⌋                                                        | (?) Often used for indentation in mw-markup             |
| Variable             | Merge with source code ?                                                |                                                         |
| Math                 | Merge with source code ?                                                |                                                         |
| Citation             | ⌊cite¦text¦cite⌋                                                        |                                                         |
| Image                | ⌊img¦???¦img⌋                                                           | what about captions?                                    |
| Preformatted text    | ⌊pre¦text¦pre⌋                                                          |                                                         |
| Tele-typed           | ⌊tt¦text¦tt⌋                                                            |                                                         |
| Ruby (and friends)   |                                                                         | (?)                                                     |
| Div/span/font/center |                                                                         | (?)                                                     |
| Forced line break    |                                                                         | (?)                                                     |

[List of mediawiki markup](http://folk.uio.no/larsjsol/elements.ods)

For tags observed in collected html, see in
[WeSearch/DataCollection](WeSearch_DataCollection) (the only elements I
can see are missing are those related to tables - which won't be
included as they're outside of the scope of linguistic relevance?
([XHTML spec](http://www.w3schools.com/tags/default.asp).)

We might also want to consider the [Text Encoding
Initiative](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/REF-ELEMENTS.html)
-- though that's an awful lot of types!
