# Lecturer Dashboard
## Steps:

### 1) Initial Game Creation:
* Add to the game-mapping.tsx file's enum, "GameMapping" with its game code in the following format:
    > 'Game Code followed by Game Nam, Game Description, then game type and time in minutes for the average length of a game.'

    > `"_<game_code>_" = "<game_name>|<game_description>|<game_type>|<duration(mins)>"`.

    > This adds the new game to the game library, as shown in Figure 1.

![image](https://github.com/user-attachments/assets/f5f0c566-71e6-4520-b7ea-edb7f83f60ba)
> _Figure 1: Showing a new game added to the library when properly set up_

* To edit the styling to match that as shown in Figure 2, add to the following areas in the library.css file
    > Base Stylings

    > Hover Stylings

    > Segment Stylings

    > Modal Button Stylings

    > Modal Title Stylings

- Use the following as an example of how you would add to the stylings for the Base Button

~~~
._<game_code>_-button {
    background: linear-gradient(135deg, rgba(30, 58, 138, 0.2), rgba(147, 51, 234, 0.4));
    font-family: "Fontdiner Swanky";
    box-shadow: rgba(0, 0, 0, 0.2) 0px 12px 28px 0px, rgba(0, 0, 0, 0.1) 0px 2px 4px 0px, rgba(255, 255, 255, 0.05) 0px 0px 0px 1px inset;
    background-repeat: no-repeat;
}
~~~

- With all stylings set, the design can match Figure 2.

![image](https://github.com/user-attachments/assets/c2395374-1769-46a5-920d-abdeeeae3cde)
> _Figure 2: Showing the completed stylings for the initial game creation_


***


### 2) Payload Setup
* Add the game to the payload-manager.tsx file based on the following criteria:
    > Add the <game_code> the switch case with the payload being assigned to the result of your new payload handler function.

    > To create the payload handler for the game, the following are required:

    - game_code - This refers to the new game code being added, Eg. `"_jp_"`.

    - qrPayload - This refers to the data being transferred via QR Codes.

    - qrBuffer - This refers to the maximum length of characters per QR Code.

***

### 3) CSV File Import
* Add a new game tag via the gameOptions const in the csv-import-funct.tsx
    > The format should be as follows: ```{id: "_jp_", name: "Jeopardy"}```

    > Create your process Game File function

    > Add to the created process game file function to the switch case in the processFile const

***

### 4) Final Setup
* Add a new interface folder in the database folder labelled with your game name.
    > Components for the new game are to be added in a separate folder called your game name within the components folder.

    > Add a new route for your game in the game-routes.tsx in the following format:

` <Route key = "<game_name>" path="<game_name>" element={< <game_name> />}/>`

- Create and setup your database tables

    > The snippet below shows how your tables would be set up    

~~~
export interface HMCategoryListIntf {
    id:number
    category:string
    game_id:string
    category_number:number
}
~~~

- The relevant game would also be added to the games folder where it will return the game design as a JSX Element.
    > This must be wrapped in the <motion.div> element to maintain animations.

    > Make certain that the Header wraps around the game component as seen in the below snippet:

        - Customize the Header element's CSS to attain your desired design.

~~~
export default function Hangman() {
  
    return(<motion.div
        initial = {{opacity:0}}
        animate = {{opacity:1}}
        exit = {{opacity:0}}>

        <Header headerText = "Hangman" gameClass = "hangman"/>
            <HMCategoryLists/>
        </motion.div>)
}
~~~

- Add your database tables to the db.ts file
    > **PLEASE ENSURE THAT YOU FOLLOW THE DEXIE DOCUMENTS LISTED BELOW**


# Notice:
## Under NO circumstances use localStorage.clear()
- Many components utilize localStorage for data persistence. Therefore, this will break many mechanisms.
- When upgrading the database tables, follow the given tutorials:
    > [Database Versioning](https://dexie.org/docs/Tutorial/Design#database-versioning)

    > [Database Upgrading](https://dexie.org/docs/Version/Version.upgrade())

    > [Dexie Version](https://dexie.org/docs/Dexie/Dexie.version())

