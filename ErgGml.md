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

What about self closing tags (for instance images)? The following should
work okay:

      ⌊img⌋?

# List of Element Types

<table>
<colgroup>
<col style="width: 20%" />
<col style="width: 20%" />
<col style="width: 20%" />
<col style="width: 20%" />
<col style="width: 20%" />
</colgroup>
<tbody>
<tr class="odd">
<td><p><strong>Name</strong></p></td>
<td><p><strong>GML markup</strong></p></td>
<td><p><strong>Comment</strong></p></td>
<td><p><strong>Mediawiki markup</strong></p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Heading</p></td>
<td><p>⌊=¦text¦=⌋</p></td>
<td><p>level as an attribute or maybe use a html-style tag</p></td>
<td><p>= level1 =, == level2 ==, ... or &lt;h1&gt;level1&lt;/h1&gt;, &lt;h2&gt;level2&lt;/h2&gt;, ...</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Link</p></td>
<td><p>⌊&gt;¦text¦&gt;⌋</p></td>
<td><p>do we need different types? optional target attribute?</p></td>
<td><p>[[target|text]], &lt;a&gt;text&lt;/a&gt;, or a URL</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Template</p></td>
<td><p>⌊x¦text¦template-name¦par1¦par2¦x⌋</p></td>
<td><p>ditch the curly braces? normal or broken vertical bars?</p></td>
<td><p>{{name|arg1|arg2}}</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Source code</p></td>
<td><p>⌊code¦text¦code⌋</p></td>
<td></td>
<td><p>&lt;code&gt;public static void main&lt;/code&gt;</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>List</p></td>
<td><p>⌊1¦⌊#¦item1¦#⌋⌊#¦item2¦#⌋¦1⌋ and ⌊•¦⌊#¦foo¦#⌋⌊#¦bar¦#⌋¦•⌋ ?</p></td>
<td><p>numbered and unnumbered; do we need parameters?</p></td>
<td><p>&lt;ul&gt;...&lt;/ul&gt; or &lt;ol&gt;...&lt;/ol&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>List item</p></td>
<td><p>⌊#¦item¦#⌋</p></td>
<td></td>
<td><p>&lt;li&gt;item&lt;/li&gt; or # item or * item</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Bold</p></td>
<td><p>⌊*¦text¦*⌋</p></td>
<td></td>
<td><p>&lt;b&gt;text&lt;/b&gt;, '''text''', &lt;strong&gt;text&lt;/strong&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Strike through</p></td>
<td><p>⌊-¦text¦-⌋</p></td>
<td></td>
<td><p>&lt;del&gt;text&lt;/del&gt;, &lt;strike&gt;text&lt;/strike&gt;</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Tele-typed</p></td>
<td><p>⌊t¦text¦t⌋</p></td>
<td></td>
<td><p>&lt;tt&gt;text&lt;/tt&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Quote</p></td>
<td><p>⌊"¦text¦"⌋</p></td>
<td></td>
<td><p>&lt;blockqute&gt;text&lt;/blockquote&gt;</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Abbreviation</p></td>
<td><p>⌊.¦text¦extended term¦.⌋</p></td>
<td></td>
<td><p>&lt;abbr title="extended term"&gt;text&lt;/abbr&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Italics</p></td>
<td><p>⌊/¦text¦/⌋</p></td>
<td></td>
<td><p>&lt;i&gt;text&lt;/i&gt; ''text''</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Underline</p></td>
<td><p>⌊_¦text¦_⌋</p></td>
<td></td>
<td><p>&lt;u&gt;text&lt;/u&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Superscript</p></td>
<td><p>⌊^¦text¦^⌋</p></td>
<td></td>
<td><p>&lt;sup&gt;text&lt;/sup&gt;</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Subscript</p></td>
<td><p>⌊,¦text¦,⌋</p></td>
<td></td>
<td><p>&lt;sub&gt;text&lt;/sub&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Small text</p></td>
<td><p>⌊↓¦text¦↓⌋ ?</p></td>
<td></td>
<td><p>&lt;small&gt;text&lt;/small&gt;</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Big text</p></td>
<td><p>⌊↑¦text¦↑⌋ ?</p></td>
<td></td>
<td><p>&lt;big&gt;text&lt;/big&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Paragraph</p></td>
<td><p>⌊p¦text¦p⌋</p></td>
<td><p>(?)</p></td>
<td><p>&lt;p&gt;text&lt;/p&gt; or double newline</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Definiton list</p></td>
<td><p>⌊:¦term¦definition¦:⌋(???)</p></td>
<td><p>The term is not obligatory in mediawiki, the definition-description (:) is often used to indent text.</p></td>
<td><p>;term<br />
:definition</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Variable</p></td>
<td style="text-align: center;" colspan="2"><p>Merge with source code ?</p></td>
<td><p>&lt;var&gt;text&lt;/var&gt;</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Math</p></td>
<td style="text-align: center;" colspan="2"><p>Merge with source code ?</p></td>
<td></td>
<td><p>&lt;math&gt;LaTeX&lt;/math&gt;</p></td>
</tr>
<tr class="odd">
<td><p>Citation</p></td>
<td><p>⌊cite¦text¦cite⌋</p></td>
<td></td>
<td><p>&lt;cite&gt;text&lt;/cite&gt;</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Image</p></td>
<td><p>⌊img⌋</p></td>
<td><p>what about captions?</p></td>
<td><p>[[File:image.jpg]]</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Preformatted text</p></td>
<td><p>⌊pre¦text¦pre⌋</p></td>
<td></td>
<td><p>&lt;pre&gt;text&lt;/pre&gt;, &lt;poem&gt;text&lt;/poem&gt; or a line starting with whitespace</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>Ruby (and friends)</p></td>
<td></td>
<td><p>(?)</p></td>
<td><p>&lt;ruby&gt;Asian letters&lt;rp&gt;(&lt;/rp&gt;&lt;rt&gt;pronunciation hint&lt;/rt&gt;&lt;rp&gt;)&lt;/rp&gt;&lt;/ruby&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Div</p></td>
<td></td>
<td><p>Merge with Paragraph?</p></td>
<td><p>&lt;div&gt;text&lt;/div&gt;</p></td>
<td></td>
</tr>
<tr class="even">
<td><p>span/font/center</p></td>
<td></td>
<td><p>(?)</p></td>
<td><p>&lt;span&gt;text&lt;span&gt;, &lt;font&gt;text&lt;/font&gt;, &lt;center&gt;text&lt;/center&gt;</p></td>
<td></td>
</tr>
<tr class="odd">
<td><p>Forced line break</p></td>
<td></td>
<td><p>(?)</p></td>
<td><p>&lt;br /&gt;</p></td>
<td></td>
</tr>
</tbody>
</table>

[List of mediawiki markup](http://folk.uio.no/larsjsol/elements.ods)

For tags observed in collected html, see in
[WeSearch/DataCollection](WeSearch_DataCollection) (the only elements I
can see are missing are those related to tables - which won't be
included as they're outside of the scope of linguistic relevance?
([XHTML spec](http://www.w3schools.com/tags/default.asp).)

We might also want to consider the [Text Encoding
Initiative](http://www.tei-c.org/release/doc/tei-p5-doc/en/html/REF-ELEMENTS.html)
-- though that's an awful lot of types!
