&lt;?xml version="1.0" encoding="ISO-8859-1"?&gt;

&lt;?xml-stylesheet href="XsltVersion" type="text/xml"?&gt;

&lt;xsl:stylesheet version="1.0"
xmlns:xsl="<http://www.w3.org/1999/XSL/Transform%22%3E>

-   &lt;xsl:output method="html" omit-xml-declaration="yes"
    indent="no"/&gt;

    &lt;xsl:template match="/"&gt;

    -   This Wiki is running an XSLT engine by

        &lt;xsl:value-of select="system-property('xsl:vendor')"/&gt;
        (&lt;a
        href="{system-property('xsl:vendor-url')}"&gt;&lt;xsl:value-of
        select="system-property('xsl:vendor-url')"/&gt;&lt;/a&gt;)
        implementing XSLT v&lt;xsl:value-of
        select="system-property('xsl:version')"/&gt;

    &lt;/xsl:template&gt;

&lt;/xsl:stylesheet&gt;
