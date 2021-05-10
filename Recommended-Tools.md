# Preamble

ZettelGeist makes use of many tools to do its job. We embrace the Unix philosophy by using the best available tools to make a full notetaking, outlining, and writing system come to full realization. We are grateful to these projects, without which our own efforts would not be possible.

# Prerequisites

Please [Install ZettelGeist](Installing-the-Tools) before spending any more time reading this page.

# Install these Tools

## Pandoc

[Pandoc](https://pandoc.org/) is among our favorite tools at Team ZettelGeist. We embrace the Markdown format for writing and use it for Zettels that have ZettelGeist metadata and Markdown documents as the document body.

[Installing Pandoc](https://pandoc.org/installing.html) is easy:
- For OS X, just `brew install pandoc`.
- For Linux, go to the [Linux installation page](https://pandoc.org/installing.html#linux) and just download the `.deb` file and install with `dpkg`.
- For Windows/WSL2, you should follow the Linux instructions as well. ZettelGeist is only supported on Windows via WSL 2.

## yq

Beyond the native capabilities ZettelGeist offers for working with our zettel format, there are times when we want to inspect the raw YAML metadata and extract it for other purposes. The [yq](http://mikefarah.github.io/yq/) (YAML Query) project is a go-to project for achieving this.
- For OS X, just `brew install yq`
- For Ubuntu Linux, you can use `sudo snap install yq`.  
- For Windows/WSL2, you should follow the instructions on the `yq` pages above. You will want to follow the instructions for [installing from PPA](http://mikefarah.github.io/yq/#on-ubuntu-1604-or-higher-from-debian-package).  Unfortunately, the `snap` install does not work on WSL 2.


