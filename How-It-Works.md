**Formiga** is composed of the following essencial elements: **Formiga Editor**, **Formiga Manager** and **Formiga Text**.

Bellow, we explain briefly the general idea behind each of them.

### Formiga Editor
The Editor allows for managing entries, categories and languages. This includes adding, deleting, updating and organizing everything.
[[images/editor_window.png]]  

Basically, each editor line is an **entry**, which is composed of a *key* and *localized strings*.  
The **categories** serve as entry groups, to improve organization.

When the **save button** is clicked, a number of _json_ files are generated and stored at your project's `/Resources/Formiga` folder.  
The `FormigaText.cs` file is also generated.

#### _Formiga.json
All entries, categories and languages are stored in the `_Formiga` file.  
When the Formiga Editor opens, it will read from this file, where all the information is stored.  
`_Formiga` is the most important file for _Formiga_. All other files can be generated from this file, so please be careful when moving or merging projects.

#### String files
Apart from `_Formiga`, `Formiga Editor` will also generate a _json_ file for each language. These files contain all the strings for that specific language, and are used on runtime only by **Formiga Manager**.  

#### _Languages.json
Finally, the `_Languages` file contains the information about all the languages supported on the project, and is also used on runtime only by **Formiga Manager**.

### Editing
all strings are stored in a json file
generate formiga text from keys
generates additional json files for use in runtime

### Runtime
only the strings of the sleected language are loaded
accessed through a simple array