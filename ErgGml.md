# Background

Work in progress: definition of the Grammar Markup Language (GML).

# General Syntax

To not steel 'common' characters, GML utilizes three graphic characters,
the left and right floor symbols and the broken vertical bar. The left
and right delimiters always need to be paired with a one-character
‘element’ name, e.g. ‘/’ for italics; in case To not only allow nesting
but partially overlapping spans (as we expect might be seen in HTML or
LaTeX sources, for example), there is both an opening and matching
closing tag; both carry their name, e.g

      ⌊/text/⌋

These can be embedded in GML text, using the following escape
conventions

      ⌊⌋⌋
      ⌊⌊⌋
      ⌊¦⌋

These conventions mean that there cannot be empty tags, nor can there be
no content between the opening or closing bracket (⌊ and ⌋) and the
separator (¦).

What about self closing tags (for instance images)? The following should
work okay:

      ⌊img⌋?

# List of Element Types

|                                        |                                                                     |                                                                                                       |                                                                                                                           |
|----------------------------------------|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| **Name**                               | **GML markup**                                                      | **Comment**                                                                                           | **Mediawiki markup**                                                                                                      |
| Document                               | ⌊document¦title¦document⌋                                           | root node                                                                                             |                                                                                                                           |
| Heading                                | ⌊=¦text¦=⌋                                                          | level attribute                                                                                       | = level1 =, == level2 ==, ... or &lt;h1&gt;level1&lt;/h1&gt;, &lt;h2&gt;level2&lt;/h2&gt;, ...                            |
| Link                                   | ⌊&gt;¦text¦&gt;⌋                                                    | do we need different types? optional target attribute?                                                | \[\[target\|text\]\], &lt;a&gt;text&lt;/a&gt;, or a URL                                                                   |
| Template                               | ⌊x¦text¦template-name¦par1¦par2¦x⌋                                  |                                                                                                       | {{name\|arg1\|arg2}}                                                                                                      |
| Source code                            | ⌊ƒ¦text¦ƒ⌋                                                          |                                                                                                       | &lt;code&gt;public static void main&lt;/code&gt;                                                                          |
| List                                   | ⌊1¦⌊\#¦item1¦\#⌋⌊\#¦item2¦\#⌋¦1⌋ and ⌊•¦⌊\#¦foo¦\#⌋⌊\#¦bar¦\#⌋¦•⌋ ? | numbered and unnumbered; do we need parameters?                                                       | &lt;ul&gt;...&lt;/ul&gt; or &lt;ol&gt;...&lt;/ol&gt;                                                                      |
| List item                              | ⌊\#¦item¦\#⌋                                                        |                                                                                                       | &lt;li&gt;item&lt;/li&gt; or \# item or \* item                                                                           |
| Bold                                   | ⌊\*¦text¦\*⌋                                                        |                                                                                                       | &lt;b&gt;text&lt;/b&gt;, '''text''', &lt;strong&gt;text&lt;/strong&gt;                                                    |
| Strike through                         | ⌊-¦text¦-⌋                                                          |                                                                                                       | &lt;del&gt;text&lt;/del&gt;, &lt;strike&gt;text&lt;/strike&gt;                                                            |
| Tele-typed                             | ⌊t¦text¦t⌋                                                          |                                                                                                       | &lt;tt&gt;text&lt;/tt&gt;                                                                                                 |
| Quote                                  | ⌊"¦text¦"⌋                                                          |                                                                                                       | &lt;blockqute&gt;text&lt;/blockquote&gt;                                                                                  |
| Abbreviation                           | ⌊.¦text¦extended term¦.⌋                                            |                                                                                                       | &lt;abbr title="extended term"&gt;text&lt;/abbr&gt;                                                                       |
| Italics                                | ⌊/¦text¦/⌋                                                          |                                                                                                       | &lt;i&gt;text&lt;/i&gt; ''text''                                                                                          |
| Underline                              | ⌊\_¦text¦\_⌋                                                        |                                                                                                       | &lt;u&gt;text&lt;/u&gt; or &lt;ins&gt;text&lt;/ins&gt;                                                                    |
| Superscript                            | ⌊^¦text¦^⌋                                                          |                                                                                                       | &lt;sup&gt;text&lt;/sup&gt;                                                                                               |
| Subscript                              | ⌊,¦text¦,⌋                                                          |                                                                                                       | &lt;sub&gt;text&lt;/sub&gt;                                                                                               |
| Small text                             | ⌊↓¦text¦↓⌋ ?                                                        |                                                                                                       | &lt;small&gt;text&lt;/small&gt;                                                                                           |
| Big text                               | ⌊↑¦text¦↑⌋ ?                                                        |                                                                                                       | &lt;big&gt;text&lt;/big&gt;                                                                                               |
| Paragraph                              | ⌊p¦text¦p⌋                                                          | &lt;p&gt;text&lt;/p&gt; or double newline                                                             |                                                                                                                           |
| Definiton term                         | ⌊:¦term¦:⌋                                                          | The term is not obligatory in mediawiki, the definition-description (:) is often used to indent text. | ;term or &lt;dt&gt;term&lt;/dt&gt;                                                                                        |
| Definition Description (indented text) | ⌊⇥¦description¦⇥⌋                                                   |                                                                                                       | :description                                                                                                              |
| Variable                               | ⌊ƒ¦text¦ƒ⌋                                                          | Merge with source code ?                                                                              | &lt;var&gt;text&lt;/var&gt;                                                                                               |
| Math                                   | ⌊ƒ¦text¦ƒ⌋                                                          | Merge with source code ?                                                                              | &lt;math&gt;LaTeX&lt;/math&gt;                                                                                            |
| Citation                               | ⌊'¦text¦'⌋                                                          |                                                                                                       | &lt;cite&gt;text&lt;/cite&gt;                                                                                             |
| Image                                  | ⌊i⌋                                                                 | what about captions?                                                                                  | \[\[File:image.jpg\]\]                                                                                                    |
| Preformatted text                      | ⌊ptextp⌋                                                            |                                                                                                       | &lt;pre&gt;text&lt;/pre&gt;, &lt;poem&gt;text&lt;/poem&gt; or a line starting with whitespace                             |
| Ruby (and friends)                     |                                                                     | (?)                                                                                                   | &lt;ruby&gt;Asian letters&lt;rp&gt;(&lt;/rp&gt;&lt;rt&gt;pronunciation hint&lt;/rt&gt;&lt;rp&gt;)&lt;/rp&gt;&lt;/ruby&gt; |
| Div                                    | ⌊p¦text¦p⌋                                                          | Merge with Paragraph?                                                                                 | &lt;div&gt;text&lt;/div&gt;                                                                                               |
| span/font/center                       |                                                                     | (?)                                                                                                   | &lt;span&gt;text&lt;span&gt;, &lt;font&gt;text&lt;/font&gt;, &lt;center&gt;text&lt;/center&gt;                            |
| Forced line break                      |                                                                     | (?)                                                                                                   | &lt;br /&gt;                                                                                                              |

[List of mediawiki markup](http://folk.uio.no/larsjsol/elements.ods)

For tags observed in collected html, see in
[WeSearch/DataCollection](WeSearch_DataCollection) (the only elements I
can see are missing are those related to tables - which won't be
included as they're outside of the scope of linguistic relevance?
([XHTML spec](http://www.w3schools.com/tags/default.asp).)

We might also want to consider the [Text Encoding
Initiative](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/REF-ELEMENTS.html)
-- though that's an awful lot of types!
