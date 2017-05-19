# Zettel Database Use Cases

## Overview

Because it will be an ongoing process to make all of the needed command-line tools for various scenarios, we are working to understand the use cases by working directly with our ephemeral database. The database is nothing more than a single table that indexes *all* of YAML fields. Hereafter, when we are working with the index of Zettels, we will use the term ZDB (Zettel database).

## Match the filename

This allows us to figure out what Zettels come from a given imported file. In this case, I had imported a file `01-Numeration.yaml` that contains about 30 or so entries.

```sql
sqlite> select rowid,title from zettels where filename match 'Numeration';
```

```text
2|Numbers
3|Readings
4|Symbols
5|Clay Tablet
6|Symbols
7|Numeration
8|Tally Stick
9|Tokens
10|Concept of Number
11|Hieroglyphic numbers
12|Two examples
13|12,425 Birds
14|Egyptians Hieroglyphics (pictographic symbols)
15|Hieroglyphics Addition
```

## Count number of Zettels in the database

(zenv) thirteen:zettelgeist gkt$ sqlite3 zettels.db

```sql
sqlite> select count(rowid) from zettels;
477
```

## Find context where a term is used

This query shows how to do a contextual search. The output is formatted such that it would be rendered in Markdown. When a term is found, we surround it with brackets and place emphasis on it.

```sql
sqlite> select filename, snippet(zettels, '*[', ']*', ' ... ', -25, 25) as context from zettels where text match "Castells";
```

20170411170205-01-Castels1-BIBnote.yaml|BibTex first note for *[Castells]*

201704171604-01-Syllabi--Sigsis-HPSS_S689.yaml| ... the Virtual Life: The Culture and Politics of Information (City
Lights, 1995)

*[Castells]*, Manual. The Information Age: Economy, Society and Culture, 3v. (Blackwell, 1996).

Dreyfus ...
201704171604-01-Syllabi--Sigsis-hssc515syllabus.yaml| ... Internet

Using Query at Command Line
-----------------------------

Any query can be done at the command line, too.

This example is a bit crazier. We are doing an FTS match on the *text* and *filename* fields (from our Zettels).
The output will be written in "line" mode. (Query results not shown here.)

```
sqlite3 -line zettels.db 'select filename from zettels where zettels match "text:Antikythera -filename:computing";'
```

