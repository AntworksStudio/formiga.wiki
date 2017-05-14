`FormigaManager` is responsible for accessing the string files in runtime.

### Initialization
Initialization consists of reading the `_Languages.txt` file (which is a json), which will make `FormigaManager` aware of the available languages, their string files and their English names (necessary for comparing with the system's language).  
You can also call initialization so it already loads a language (it will call `SetLanguage()`).

    public static void InitializeEmpty();
> Reads the language file. Does **NOT** set a language  
> Use this if you want to check the available languages before setting a language

    public static void Initialize(int languageIndex = -1);
> Reads the language file and sets the language passed as parameter
> The default -1 will try to load the System's Language. If it doesn't correspond to any available language, the default language will be loaded

### Setting a language
Setting a language consists of loading its strings from its file. When a language is set, `FormigaManager` will call `OnLanguageSet` action, which will update all `FormigaTextComponents` on the scene.

    public static event Action OnLanguageSet;
> Called when a language is set and tells all subscribed `FormigaTextComponents` to update themselves to the new language.  
> All `FormigaTextComponents` subscribe themselves on `OnEnable`

    public static void SetLanguage(int languageIndex);
> Sets the language to the desired one.  
> If *languageIndex* is smaller than 0 or bigger than the number of languages available, it will try to load a language that matches the system's language. If that is not possible, it will load the default language set through the editor

#### Others
    public static string[] availableLanguages;
> Returns an array of all languages available.  
> Use this array's indexes for setting a language.