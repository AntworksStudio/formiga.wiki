**Formiga** is composed of the following essencial elements: **Formiga Editor**, **Formiga Manager** and **Formiga Text**.

Bellow, we explain briefly the general idea behind each of them.

### Formiga Editor
The Editor allows for managing entries, categories and languages. This includes adding, deleting, updating and organizing everything.
[[images/editor_window.png]]

In the Editor, you can add, delete and update your categories, entries and languages.  
The Editor than generates a number of .json files and the FormigaText class.

Every entry is composed of a key -which is your entry's id-, and localized strings, one for each language your project supports.


### Editing
all strings are stored in a json file
generate formiga text from keys
generates additional json files for use in runtime

### Runtime
only the strings of the sleected language are loaded
accessed through a simple array