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

# List of Element Types

|                   |                                                 |             |
|-------------------|-------------------------------------------------|-------------|
| **Name**          | **GML markup**                                  | **Comment** |
| Heading           |                                                 |             |
| Link              | do we need different types?                     |             |
| Template          |                                                 |             |
| Source code       |                                                 |             |
| List              | numbered and unnumbered; do we need parameters? |             |
| List item         |                                                 |             |
| Bold              |                                                 |             |
| Italics           |                                                 |             |
| Strike through    |                                                 |             |
| Quote             |                                                 |             |
| Abbrivation       | optional parameter for the extended term?       |             |
| Underline         |                                                 |             |
| Overline          |                                                 |             |
| Superscript       |                                                 |             |
| Subscript         |                                                 |             |
| Small text        |                                                 |             |
| Big text          |                                                 |             |
| Paragraph         | (?)                                             |             |
| Template          |                                                 |             |
| Definiton list    | (?)                                             |             |
| Definiton item    | (?)                                             |             |
| Variable          | Merge with source code ?                        |             |
| Math              | Merge with source code ?                        |             |
| Citation          |                                                 |             |
| Image             | what about captions?                            |             |
| Preformatted text |                                                 |             |
| Tele-typed        |                                                 |             |
| Ruby              | (?)                                             |             |
| Div/span          | (?)                                             |             |
