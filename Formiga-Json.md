### FormigaJson

`FormigaJson` is the format in which all data is stored in `Formiga`.  
It is divided in three parts: _languages_, _categories_ and _entries_.

    public int defaultLanguageIndex;
> The index of the language to be loaded by default (set through the _Editor_)

    public FormigaJsonLanguage[] languages;
> An array of the languages currently stored

    public FormigaJsonCategory[] categories;
> An array of the categories currently stored

    public FormigaJsonEntry[] entries;
> An array of all entries currently stored


***
### Formiga Json Language
`Formiga` needs three information for handling languages: the display name, english name and file name.

    public string language;
> This is the string used to display the available languages.  
> It is the string shown on top of each editor column and the string present in `FormigaManager.availableLanguages`.

    public string file;
> The name of the file these language's strings will be stored in to be read in runtime.

    public string englishName;
> The language's name in English, used for matching the language to the system's language.


***
### Formiga Json Category
A category is used to group your entries.  
There will always be at least one category: `FormigaText`. This is the base category, and it **cannot be deleted**.

The categories (as well as the entries) can be moved up and down on the Editor, for ease of use and better grouping.  
They will not be moved on the `_Complete` json, however. This is done to prevent big unnecessary modifications to the file, which makes merging much easier.

***
### Formiga Json Entry
An Entry is what actually stores the strings.  
It has a `key` -which is used to reference it- and an array of strings -which contains the localized string for that key in each language.

Like the categories, the entries do not move in any of the storage files when moved in the Editor.