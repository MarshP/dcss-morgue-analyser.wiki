Everything goes on one page until it gets too big, then I'll split the page to topic pages.

## Building the Project Docs

* Source files live as markdown in **/docs-source**
* Build using **`mkdocs build`**, working in the root directory where the **mkdocs.yml** config file is kept
* The config as set will build the static site to **/docs** on Master. This obviates the need to create a gh-docs branch and mess around with branching. (I'm not good at git yet; I admit it.)

## Standards

* PEP8
* Every function, module gets a ReST docstring (https://www.python.org/dev/peps/pep-0257/)
* Every function is covered by at least one unit test

## Helping

Yes, please. Especially if you can improve my code and give me pointers on how you improved it. Just fix what you want and make a pull request.

## Project To-Do

(Code to-do are listed in the code as `# TODO ...` comments.)
 
1. Unit tests
2. Docstrings
3. CL args for where to run
4. Much later... package

