## Wiki Structure

Everything goes on one page until it gets too big, then I'll split the page to topic pages.

## Building the Project Docs

* Source files live as markdown in **/docs-source**
* Build using **`mkdocs build`**, working in the root directory where the **mkdocs.yml** config file is kept
* The config as set will build the static site to **/docs** on Master. This obviates the need to create a gh-docs branch and mess around with branching. (I'm not good at git yet; I admit it.)