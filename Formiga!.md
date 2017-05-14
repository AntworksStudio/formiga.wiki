## What is Formiga?
`Formiga` is a _Text Localization Tool for Unity_, developed by [Antworks Studio](antworks.itch.io) out of the necessity of having a tool that was **powerfull, yet easy to use**.  

## What does it do?
### Editor
**Add**, **Remove**, **Search**, **Update** and **Organize** all your strings through the Editor window.  
- Divide your strings into **categories** for easy access and better organization  
- **Search** your strings to avoid adding duplicates and to not need to memorize your _keys_
[[images/editor_window.png]]

***

### Reference it through the Inpector!
Reference your strings in the hierarchy through `FormigaTextComponent`.  
Use the _key_ and _category_ **you** defined to access your string. Whenever you change languages in runtime, these objects will **update themselves**!  
[[images/text_component.png]]

***

### Reference it through Code!
All your _keys_ become C# class properties, so you can count on your Text Editor to auto-complete your _keys_ for you!  
[[images/auto_complete.png]]