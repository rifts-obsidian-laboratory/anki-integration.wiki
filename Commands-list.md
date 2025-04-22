# Synchronize data with Anki
Synchronizes data from Anki to Obsidian.
Make sure Anki is running in the background, else, sync will fail.

# Create a new deck
Opens a modal where you can enter the name of the deck you want to create.
It supports nested decks by using `::` between the parent deck and the child deck (`deck::child`).

# Add a new note
Opens a modal in which you can select a deck for your note's flashcards, choose the model your note will use and fill in the fields with the data you want to inject into your note and its flashcards.

# Add a new note from metadata
Opens a modal in which you can select a deck for your note's flashcards, choose the model your note will use and fill in the fields with the data you want to inject into your note and its flashcards.

When triggering this command, Obsidian will parse the YAML frontmatter / metadata of the currently active file and perform these three actions :
- Pre-select a deck if a "deck" metadata exists.
- Pre-select a model if a "model" metadata exists.
- Pre-fill an input if a metadata exists and has the same name as the input (field of your Anki model).

# Add a new note from codeblock
Opens a modal in which you can select a deck for your note's flashcards, choose the model your note will use and fill in the fields with the data you want to inject into your note and its flashcards.

When triggering this command, Obsidian will parse the content of the first `AnkiIntegration` codeblock  of the currently active file and perform these three actions :
- Pre-select a deck if a "deck" tag exists.
- Pre-select a model if a "model" tag exists.
- Pre-fill an input if a tag exists and has the same name aas the input (field of your Anki model).