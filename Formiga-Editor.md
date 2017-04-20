`FormigaEditor` always displays all keys currently stored.  

Each line represents an _entry_ and the entries are grouped into _categories_.  
It is through these categories and keys that you will be able to reference your strings both in code and in the Unity editor.

[[images/editor_window.png]]


***

## General
### Storage
As mentioned in [[How It Works]], `FormigaEditor` will read all the information from the `_Formiga` file.  

### Saving
The **Save button** will save any modifications and remake all files. (See [[How It Works]])  
> NOTE: This is the **ONLY WAY** to save your changes. Don't forget to click SAVE before closing the editor window!

### Cancel
The **Cancel button** will close the window without saving.

### Refreshing
The **Refresh button** will reload the __Formiga_ file, reseting all your changes.

***

## Entries
### Adding Entries
Every category will have an empty entry on the bottom. To add a new entry, simply fill the **key** field and **press enter**.
> NOTE: You cannot add an entry without entering its key.  
> NOTE: Watch out for naming! Check the [[Watch Out]] section.

### Editing Entries
Click the **"Edit Entries" button** on the top bar.  
Allows for **editing keys** and **deleting entries**.  
> NOTE: editing a key **WILL NOT** update the components that reference it. You'll need to manually update them.  
> NOTE: Watch out for naming! Check the [[Watch Out]] section.

### Moving Entries
The _arrow buttons_ before each entry allow you to move them up and down inside that category for organization purposes.

### Searching
The _search fields_ on the upper part of the editor window will search on their respective column. The editor will then only display the entries that contain the searched string.  
> NOTE: You cannot search multiple columns at once.

### Sorting
The **Sort Keys button** will sort the keys in each category.

***

## Categories
### Add Category
This button will pop a new field on the top of your entry list. Add the name of your new category and click _Create_. The new category will be added immediatelly to the bottom of the list.  
> NOTE: Watch out for naming! Check the [[Watch Out]] section.

### Edit Categories
This button allows for **deleting categories**, **moving categories** and **moving entries between categories**.  
Moving categories and entries is for organization only.  

***

## Languages
### Add Language
Choose the language you wish to add and a new column will appear.

### Delete Language
Lets you chose a language (a _column_) to remove.

### Set Default Language
Lets you choose your project's default language. It will be loaded when [[Formiga Manager]] can't match the user's system's language with one of the project's available languages.

### Editing Languages
Editing Languages is _not currently supported_.  
When a new language is chosen, _Formiga_ will get the language's display name, english name and two-letter abreviation (See [[Formiga Json]]). Because of this, editing a language is not as simple as editing a string or key.  
If you absolutely need to edit a language's information, open the `_Formiga` file and edit the "Languages" section on the top.
