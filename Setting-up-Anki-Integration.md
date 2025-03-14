This page is a quick guide to how to install Anki Integration and AnkiConnect, it also shows you how to synchronize Anki data in Obsidian.

## How to install Anki Integration ?
### Using a downloaded release
- Head to the `Releases` section of the GitHub Repository ;
- Choose a version of Anki Integration and download its `.zip` archive ;
- Open Obsidian ;
- Go to `Options > Community Plugins` ;
- Click the folder icon on the right of the `Installed plugins` section ;
- Extract the `.zip` archive in the folder that Obsidian opened in your file explorer ;
- Go back to Obsidian and click the `Reload plugins` icon on the left of the folder icon ;
- Search for Anki Integration in the list of your installed plugins and enable it.

### Using the Obsidian Community Plugins Marketplace
- Open Obsidian ;
- Go to `Options > Community Plugins` ;
- Click the `Browse` button and search for Anki Integration ;
- Click the Anki Integration thumbnail, made by Noah Boos ;
- Finally, click on the `Install` button. If the plugin is not enabled by default, click the `Enable` button.

## How to install AnkiConnect ?
Anki Integration use AnkiConnect to convert sent data into clear instructions for Anki. Here is a quick installation guide for AnkiConnect.
- Open Anki ;
- Go to `Tools > Add-Ons`, in the toolbar at the top of Anki ;
- Click on the `Get Add-ons...` button ;
- Enter the code of the AnkiConnect add-on : `2055492159` ;
- Restart Anki.

If you're meeting any issues with AnkiConnect, please [check the documentation](https://git.sr.ht/~foosoft/anki-connect) of the add-on.

## How to synchronize Anki to Obsidian ?

> [!IMPORTANT] 
> Make sure Anki is running !
>
> To synchronize data and for any actions Anki Integration allows you perform, Anki must be running in the background.

First of all, it's useful to know that Anki Integration attempts to synchronize data every time Obsidian starts. Therefore, if Anki is already running when Obsidian starts, your data will be automatically synchronized, and you can start creating decks, for example.

If the data failed to sync when Obsidian started, no worries, no panic ! You can still synchronize manually. For this, you have two options.

- First option, you can open the command palette (CTRL + P by default) and search for "Synchronize data with Anki", press enter and, if Anki is running in the background... Poof, your data is synced.
  - *Keep in mind that you can add a keyboard shortcut to this command !*
- Second option, you can open Anki Integration's settings tab, where you'll find a "Synchronize" button that works just like the command.