# Lecturer Dashboard
## Steps:

### 1) Initial Game Creation:
* Add to the game-mapping.tsx file's enum, "GameMapping" with its game code in the following format:
> 'Game Code followed by Game Nam, Game Description, then game type and time in minutes for the average length of a game.'

> `"_<game_code>_" = "<game_name>|<game_description>|<game_type>|<duration(mins)>"`.

> This adds the new game to the game library, as shown in Figure 1.

![image](https://github.com/user-attachments/assets/f5f0c566-71e6-4520-b7ea-edb7f83f60ba)
* Figure 1
***


![image](https://github.com/user-attachments/assets/c2395374-1769-46a5-920d-abdeeeae3cde)


base stylings // card
hover stylings
segment stylings
modal button stylings
modal title stylings

### 2) Payload Setup
* Add the game to the payload-manager.tsx file based on the following criteria:
> Add the <game_code> the switch case with the payload being assigned to the result of your new payload handler function.

> To create the payload handler for the game, the following are required:

> > game_code - This refers to the new game code being added, Eg. "_jp_"

> > qrPayload - This refers to the data being transferred via QR Codes.

> > qrBuffer - This refers to the maximum length of characters per QR Code.

### 3) CSV File Import
In the csv-import-funct.tsx file, the gameOptions for the new game code and name are added.
Further, the game code is added to the switch in the reader.onload in the same file to process the given game file.

Components for the new game are to be added in a separate folder within the components folder.

The relevant game would also be added to the games folder where it will return the game design as a JSX Element.

A new interface must be added to the database folder
