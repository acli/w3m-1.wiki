## Upstream status
The SourceForge project is dead.
[Debian’s fork](/tats/w3m) is the project that’s still alive.

## Adding tags
>*This is a work in progress.*

Modifying TagMAP in html.c is not enough;
you need to also modify MyHashItem in tagtable.tab
(*not* tagtable.c, which is a generated file),
plus file.c,
plus table.c.

