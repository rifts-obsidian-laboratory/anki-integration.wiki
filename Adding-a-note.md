This page is a quick guide on how to add a new note from Obsidian to Anki.

___
# Introduction
> [!IMPORTANT] 
> Make sure Anki is running !
>
> Anki must be running in the background for Anki Integration to work properly.

To add a note, you can open the command palette (CTRL + P by default) and search for the command called "Add a new note".

It will open a modal that looks like this :

![image](https://github.com/user-attachments/assets/a73347c0-aa84-4ebc-8b20-dc02d875f333)

Simply select the deck you want to create your note in, along with the model you want to use to create your note.

Selecting a model will generate all the input fields related to the chosen model. It should look like the image below.
From there, fill in each input with its corresponding value and click on the "Create note" button, congratulations, you added a note to Anki and all the flashcards that are related to it have been created.

![image](https://github.com/user-attachments/assets/44f8dacb-0f5d-4386-a3cc-f428121d5ebc)
# Add a new note by using current note's metadata
Anki Integration got you covered and introduced in v1.1.0 a feature that parses metadata and fill-in fields for you. This section is a detailed note about how the parsing is done.

When you create a note in Obsidian, you can add a Yaml frontmatter at the very top of it declared by "`---`" and closed by "`---`". When triggering the "Add a new note from metadata" command, Anki Integration will parse this frontmatter and use it to pre-select and pre-fill as many drop-downs and input fields as possible.

There are three different metadata you should consider implementing to use this feature efficiently.

- A `deck` metadata will be parsed to pre-select the deck in which the note will be added to and the flashcard generated.  It takes a string and works in a case sensitive way ("Pizza" is different from "pizza"). 
- A `model` metadata will be parsed to pre-select the model your note will follow to generate your flashcard. It takes a string and works in a case sensitive way ("Void" is different from "void").
- The last type of metadata is... Flexible. It concerns the fields of your model itself. Each metadata you want the value to fulfill an input field of the pop-up form **HAS** to be named in the exact lowercase equivalent to the field of your model (In Anki, my field is called "French translation", therefore, in Obsidian, my metadata will be named "french translation"). It handles special character (`|` works, for example).
# Add a new note by using current note's codeblock
Anki Integration introduced in v1.3.0 a feature that allows you to add a note to Anki using a custom codeblock in your Obsidian note. This section is a detailed note about how this feature behaves.

When you create a note in Obsidian, you can add a codeblock using three backticks, you can optionally add a language after the opening backticks. When triggering the "Add a new note from codeblock" command, Anki Integration will parse the content of the first codeblock having the "AnkiIntegration" language of your note. Just like the process that uses metadata, it will use these gathered data to pre-fill as many drop-downs and input fields as possible.

There are three different "tags" you should consider using if you want to use this feature efficiently.

- A `deck` tag will be parsed to pre-select the deck in which the note will be added and the flashcard generated. It takes a string and works in a case sensitive way ("Pizza" is different from "pizza").
- A `model` metadata will be parsed to pre-select the model your note will follow to generate your flashcard. It takes a string and works in a case sensitive way ("Void" is different from "void").
- The last type of metadata is flexible. It concerns the fields of your model itself. Each "tag" you want the value to fulfill an input field of the pop-up form should be named as it's named in Anki (In Anki, my field is called "French translation", therefore, in Obsidian, my tag will be named "French translation").

Here is an example of what a codeblock should like :
`````
```AnkiIntegration
deck: "myDeck";
model: "My Model";
field1: "Value of the first field";
field2: "Value of the second field";
```
````` 