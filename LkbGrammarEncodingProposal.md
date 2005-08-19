\* in grammar's global.lsp ()

**\#+:allegro (defparameter excl:\*locale\* (excl::find-locale
"el\_GR.utf8"))**

\* in .emacs

**(set-default-coding-systems 'mule-utf-8)**

And EITHER

\* in .emacs

**(set-language-environment “utf-8”)**

\- OR in every grammar file

**;;; -\*- Mode: TDL; Coding: utf8 -\*-**
