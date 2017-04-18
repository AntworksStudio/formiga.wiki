`FormigaTextComponent` is the easiest way to use `Formiga`.  
Add it to any **Unity UI Text** object to get something like this:

[[images/text_component.png]]

You can set the desired string through the _category_ and _key_ fields.  

The _Language to Set_ and the _Set button_ are **Editor Only**. Clicking _Set_ will apply the currrent string (with append  and prepend) in the chosen language to the Text component, so you can visualize it.
> OBS: FormigaManager will initialize itself and provide the string. For more, check [[Formiga Manager]]

`FormigaTextComponent` subscribes itself to `FormigaManager.OnLanguageSet` action, so it will update itself whenever a new language is loaded.