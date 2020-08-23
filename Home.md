## Upstream status
The SourceForge project is dead.
[Debian’s fork](/tats/w3m) is the project that’s still alive.

## Adding tags
>*This is a work in progress.*

Modifying TagMAP in html.c is not enough;
you need to also modify MyHashItem in tagtable.tab
(*not* tagtable.c, which is a generated file),
plus file.c,
plus possibly table.c.

## DEL tag
>*This is a work in progress.*

file.c case HTML_DEL.

Investigate using U+0338

## Tag scanning
How this is done needs to be worked out because it’s not recognizing <!doctype> which *is* an actual tag in HTML5.

Investigating:
- HTMLlineproc2body (in file.c)
- loadGeneralFile → loadHTMLBuffer → loadHTMLstream → HTMLlineproc2 → HTMLlineproc2body
- proc_again: label
- looks like by the time it gets to HTMLlineproc2body() the <!doctype> tag is already gone
- HTMLlineproc0 claims it’s “first pass”
- even HTMLlineproc0 isn’t seeing the <!doctype>. something is wrong
- HTMLlineproc0 ← loadHTMLstream