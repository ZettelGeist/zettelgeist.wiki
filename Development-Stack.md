The initial idea is to build a command line interface for ALL of the Zettelkasten ideas. The hope is to build something, primarily, from existing open source tools. There would be some scaffolding that comes in the form of Python scripts, but there are many existing tools that can reduce the amount of code we need to write--substantially.

Here are a few:

- sqlite3 + fts4/fts5. This embedded database software can be used to support indexing of all of the notes. With the fts extensions, we can get full-text search, so we can search the plaintext to identify patterns in the data that may not have been directly classified when a note was created.

- Markdown - This is a great format that preserves the advantages of minimal formatting but allows for the occasional emphasis that might be desired when creating a note. Much as Evernote and others allow simple formatting, there is no reason for us to stop folks from having some formatting, especially if we want to render somewhat “pretty” summary pages or present the notes via the web.

- Pandoc - Pandoc is an amazing tool that can convert from one format to another. We’ll especially want this for rendering various output formats. For example, we can transform a collection of notes into a Word document (or HTML, or whatever) from the command line.

- Jekyll - Although not directly related, Jekyll is a tool for creating web sites from plaintext, Markdown or HTML page fragments. You can use this to generate an entire web site that looks like someone spent years preparing it. My own web site uses it, and the format is similar to what we’ll use for our own notes. Jekyll also has a “data” framework that could allow us to build a web viewer for our collection of Zettels without too much pain.

- YAML - Is a great way to represent metadata. It is what XML could have been, if only the creators had thought more about the things people need to do with markup. We’ll use this format for metadata at the beginning of a document.

