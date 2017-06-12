`Formiga` currently supports Importing and Exporting .csv files. These functionalities are still in early stages, so please read the following instructions.  

## Exporting
The exported csv file will be located in the `Assets/Formiga/Export & Import/` folder, with the name `Export.csv`  

An exported file will have the first line composed of a "keys" label and all languages' display name.  
The following lines will represent either en entry or a category in which all following the entries after it will be in. Categories are always preceded by a "**:**" mark _(See the **Format** section below)_.  
For example, the editor on the image bellow will be exported into the following csv: 
[[images/editor_window.png]]   
> keys, English, Português, Español  
> :FormigaText  
> SETTINGS_LABEL,Settings,Configurações,Ajustes  
> PLAYER_LABEL,Player,Jogador,Jugador  
> :Game  
> GAME_LABEL,Game,Jogo,Juego  
> :ExampleCategory  

## Importing
To import a csv file, place it in the folder: `Assets/Formiga/Export & Import/` and name it `Import.csv`  

The imported file shall have the exact same format as the exported file. Which means the first line shall contain the language's name and each of the following lines shall represent an entry or a category, which shall be preceded by a ":" mark _(See the **Format** section below)_.  
We recomend exporting your current strings and add your new strings or languages into that file. This way it should be easier to import correctly.  

Note that Imported languages don't come with all the information required by `Formiga`, which are its english name and Ietf tag. When importing, `Formiga` will try to match the imported language's name with one of the NativeNames available at C#'s Globalization.CultureInfo.  

## Format