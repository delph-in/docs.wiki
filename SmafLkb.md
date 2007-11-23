## SMAF XML Interface to the LKB

-   The function parse will take SMAF XML as input directly.

-   The function run-parse-server will cause the LKB to enter a socket
    server mode. Input: SMAF XML. Output: XML containing RMRS analyses.
    Input/output segment delimiter: CONTROL-Q.

-   Read the conf file with (lkb::read-smaf-conf "/path/to/smaf.conf").
