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
sqlite> select filename, snippet(zettels, '*[', ']*', ' ... ', -25, 25) as context from zettels where text match "Antikythera mechanism";
```

This results in a "page" that can be rendered with your favorite Markdown renderer (including a GitHub page as done here).

context =  ... http://history.nasa.gov/computers/[Computing].html
Secrets of the [Antikythera] Mechanism: Session 1 (today ...

context =  ... •
Computer Science portal
 • [Antikythera] mechanism
 • History of [computing]
 • Information Age
 • ...

context =  ... [computing] is longer than the history of [computing] ... [Antikythera] wreck off the Greek island of [Antikythera] ...

context =  ... [computing] machinery, including an account of analogue [computing] ... on the astrolabe and [Antikythera] device (discussed in ...
