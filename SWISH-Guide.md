# SWISH Notebook
To create a notebook, open [swish.phil.hhu.de](https://swish.phil.hhu.de/) and select _"Create a **Notebook** here, based on **Empty** profile"_.

A notebook is a list of cells. Notebooks are different from a program with examples because they can tell a story, mixing properly formatted text with programs and queries. The story is interactive. The reader can edit program fragments and/or queries and see the result. This makes notebooks particularly interesting for writing tutorials as well as writing cookbooks that document data analysis and transformation steps. A Prolog notebook supports four types of cells:

* **Markdown** cells allow you to write text in the SWI-Prolog PlDoc variation of markdown. _(Aufgabe, Anleitung)_
* **HTML** cells allow you to write custom style web pages as well as interative web applications. See the HTML cell demo. _(Aufgabe, Anleitung)_
* **Program** cells contain a Prolog program. _(Wissensdatenbank, Prädikate)_
* **Query** cells contain a Prolog query, operating on the nearest program above it. _(Test-Suites)_

## Adding a cell
To add a new cell, click the add button and select the desired cell type. The other buttons allow for deleting, copy/paste and moving cells.
To link to another notebook, create a markdown cell and use the markdown notation `[label](reference)`, e.g., `[All about lists](lists.swinb)`
To link to file in the store, create a markdown cell and use the markdown notation `[label](myfile.pl)`, e.g., `[Basic predicates](basics.pl)`

## Notebook queries and programs
A notebook query cell is executed against the program cell above it and all program cells marked as background using the run button. Click the  button to turn a normal program cell into a background cell.

Longer fragments of code that are required throughout a notebook and possibly on multiple notebooks are defined in a program tab, saved and included using, e.g., `:- include(mybasics).` in a background program kept at the bottom of the notebook.

If you want to have multiple related queries in a notebook you can add a background program at the end of the notebook and above this program pairs of a normal program and query where the normal program provides data and/or parameters by defining predicates that are missing from the background program.

src: [swi-prolog.org](https://swish.swi-prolog.org)