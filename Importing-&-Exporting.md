Formiga currently supports Importing and Exporting .csv files. These functionalities are still in early stages, so please read the following instructions.  

## Exporting
The exported csv file will be located in the `Assets/Formiga/Export & Import/` folder, with the name `Export.csv`  

An exported file will have the first line composed of a "keys" label and all languages' display name. The following lines will each represent an entry. For example, the editor on the image bellow will be exported into the following csv: 
[[images/editor_window.png]]   
> keys, English, Português, Espanol  
> PLAYER_LABEL,Player,Jogador,Jugador  
> GAME_LABEL,Game,Jogo,Juego  
> SETTINGS_LABEL,Settings,Configurações,Ajustes  

Note that the exported file mantains the entries' order, but _categories_ are lost.  

## Importing
To import a csv file, place it in the folder: `Assets/Formiga/Export & Import/` and name it `Import.csv`  

The imported file shall have the exact same format as the exported file. Which means the first line shall contain the language's name and each of the following lines shall represent an entry.  
We recomend exporting your current strings and add your new strings or languages into that file. This way it should be easier to import correctly.