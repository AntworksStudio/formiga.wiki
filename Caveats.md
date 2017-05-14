Keep in mind that all _keys_ will be converted into class properties and all _categories_ will become classes, so:  
- Do not use C# reserved words for your _keys_ or _categories_, such as _class_, _public_ or float  
- You cannot add entries with an empty or invalid _key_  
- When editing a key, keep in mind that it will cause compilation errors on any scripts that reference it and _FormigaTextComponents_ will not update themselves  
- Undo and Redo is not currently supported on the Editor (it is on _FormigaTextComponent_)  

- Unity does not support Arabic correctly. Formiga does not handle character inversion required by Arabic language  
- Unity also does not regularly support writing in Japanese, although it displays it correctly. So keep in mind that you will not be able to edit your strings in the editor, but you can support Japanese  