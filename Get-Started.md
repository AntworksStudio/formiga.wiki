**1.** Download the Formiga package from the **Unity Asset store** and import it into your project  

**2.** On the top menu bar, click ```Window -> Formiga -> Formiga Editor``` to open the strings editor  
[[images/editor_window.png]]

**3.** Add the languages you will localize for and fill the list with your keys and strings  

**4.** Click the save button!  

**5.** Referencing:  
a. **Through the inspector**: just add the ```FormigaTextComponent``` to your Unity UI Text object and set the category and the key of the string you want to display  
[[images/text_component.png]]

b. **Through code**: all your keys can be accessed through ```FormigaText.<your_key>```, and your categories through ```FormigaText.<your_category>.<your_key>```  

**6.** **Initializing**: just call ```FormigaManager.Initialize(-1)``` on any script on either ```Start()``` or ```Awake()```

