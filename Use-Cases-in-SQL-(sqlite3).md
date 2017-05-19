# Zettel Database Use Cases

## Overview

Because it will be an ongoing process to make all of the needed command-line tools for various scenarios, we are working to understand the use cases by working directly with our ephemeral database. The database is nothing more than a single table that indexes *all* of YAML fields. Hereafter, when we are working with the index of Zettels, we will use the term ZDB (Zettel database).

## Match the filename.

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