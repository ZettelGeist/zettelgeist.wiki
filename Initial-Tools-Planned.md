In this section, we’ll describe the tools that are needed to implement a Zettelkasten system (fully)

Please note that this is subject to change (and needs some edits to reflect the current state of the system).

zcreate
-------

Perhaps one of the simplest tools, this does nothing more than create an empty index.

Status: Completed

zimport
--------

This tool is also fairly simple. Imports a folder of zettels. Will also import individual ones. 

Status: Completed (for folder import only)

zfind
-------

Search the index using simple conjunctive (and) queries or search operators, reminiscent of Gmail.

Status: In progress. Working on some Query Use Cases.



zmodify
--------

build (searchable) index of notes
batch operations on notes (Dave will help to identify most useful)
create note from existing notes that match a search

Before going into this, I want to explain to Dave certain aspects of programming. When writing command line, Unix-like programs, the idea is to create a program that does what it supposed to do--and does it well. It is considered good practice to write lean and mean programs that are general and don’t try to do everything under the sun. There are many good examples that I will be adding here, but for historical reasons, it is good to look at the basic tools found in Unix and see how they adhere to this philosophy.

Another aspect of Unix thinking is to think in terms of pipelines. A pipeline is formed by connecting one tool to another to achieve a result. We’ll be exploring this idea when it comes to to our tool.

A good example of where we might use it is as follows:
Find notes matching a certain search condition
This results in a list of filenames
Then you can create a summary page from these filenames

Ordinary users can remain comfortably oblivious to these details. But internally, there will be what seems like impossible magic to make this happen!

Ok, back to the tools. This is a great chance to contribute to the requirements (Dave).

find-note (find-note.py)
synopsis - Finds a note based on search criteria.

Search criteria will be described below. 


batch operations
Dave will help to define this, but I can think of quite a few:

replace-mention @gkt @gkthiruvathukal

replace-hashtag #babbage #”Charles Babbage”


replace-...


create summary page
Create a summary page from the results of a search. It could be that this is integrated with find-note, but I think it will be much more elegant to keep it separate.

generate index
This is a tool that will be used to udpate the index. An index is needed to support a Zettel system. By having a tool for it, we also prevent unwanted indexing while we are doing writing.

The indexing tool can run in the background with an indexing interval. It can also monitor notes that change to add them to the index.

If this tool does what it is supposed to do, you’ll never notice it is doing its work, and searches will always be correct (unlike GDocs and OneNote).





Search criteria

We want to have two types of search: simple and complex.

Simple search follows the Google lead and was demonstrated above. In Google search, it is an example of conjunctive Boolean queries and has this syntax:

Term1 Term2 Term3 ... TermN

This implies Term1 & Term2 & Term3 & TermN

These are designed to be used by typical users. In fact, most people want simple searches where all of the terms are present.

a term can be
word (as we’ve seen, having a precise definition of what a word is or isn’t is important) 
mention (e.g. @gkt)
hashtag #Babbage
bib entry
etc.

We will grow the search language organically to allow for specific note-related objects to be found easily.

We also need complex queries. This requires us to look beyond the conjunctive search.

@dbdennis | @gkt means that the note is found if either @gkt or @dbdennis.
We can also use parentheses for grouping:
(@dbdennis | @gkt) & #babbage

This means that either of us are mentioned AND #babbage is used.

This follows what happens in mathematics. For example, you would want the ability to group subexpressions to apply math in the desired order of operations::

(1 + 2) x 3 = 9
1 + 2 x 3 = 7

Our language will allow ANY desired nesting of terms in advanced queries.

