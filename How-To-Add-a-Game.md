# Lecturer Dashboard
## Steps:

### 1) Initial Game Creation:
* Add to the game-mapping.tsx file's enum, "GameMapping" with its game code in the following format:
> 'Game Code followed by Game Nam, Game Description, then game type and time in minutes for the average length of a game.'

> `"_<game_code>_" = "<game_name>|<game_description>|<game_type>|<duration(mins)>"`.

> This adds the new game to the game library, as shown in Figure 1.

![image](https://github.com/user-attachments/assets/f5f0c566-71e6-4520-b7ea-edb7f83f60ba)
> Figure 1: Showing a new game added to the library when properly set up

* To edit the styling to match that as shown in Figure 2, add to the following areas in the library.css file
> Base Stylings

> Hover Stylings

> Segment Stylings

> Modal Button Stylings

> Modal Title Stylings

- Use the following as an example of how you would add to the stylings for the Base Button

`._<game_code>_-button`

    background: linear-gradient(135deg, rgba(30, 58, 138, 0.2), rgba(147, 51, 234, 0.4));

    font-family: "Fontdiner Swanky";

    box-shadow: rgba(0, 0, 0, 0.2) 0px 12px 28px 0px, rgba(0, 0, 0, 0.1) 0px 2px 4px 0px, rgba(255, 255, 255, 0.05) 0px 0px 0px 1px inset;

    background-repeat: no-repeat;


***

- With all stylings set, the design can match Figure 2.

![image](https://github.com/user-attachments/assets/c2395374-1769-46a5-920d-abdeeeae3cde)
> Figure 2: Showing the completed stylings for the initial game creation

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
