<!-- Order: 0 -->

> [!IMPORTANT]
> This section assumes you completed [Getting started](https://github.com/Aurif/balatro-ABC/wiki)

Let's create an empty mod, without any content yet.

Navigate to the `Mods` folder, and create a new folder for your mod. Let's call it `your_mod` for now. In that folder, create two files, `main.lua` and `your_mod.json` (the name of the json file should match the name of the folder!). Open `your_mod.json` and fill it as follows:
```json
{
	"id": "your_mod",
	"prefix": "your_mod",
	"name": "Your mod",
	"description": "An example mod made with ABC",
	"author": ["You"],
	"badge_colour": "304657",
	"version": "0.0.1",
	"main_file": "main.lua",
	"dependencies": [
		"Steamodded (>=1.*)",
		"Lovely (>=0.6)",
		"ABC (>=0.1)"
	]
}
```
Remember that both `id` and `prefix` should be globally unique before publishing your mod. You can learn more about the metadata file [over here](https://github.com/Steamodded/smods/wiki/Mod-Metadata).\
You also probably want to further specify which version of ABC is needed for your mod. You can check the newest version [over here](https://github.com/Aurif/balatro-ABC/blob/main/ABC/ABC.json).

And that's it! You made your first (empty) mod!\
You can now launch Balatro, go into the `Mods` tab and, if everything went right, see that your mod is visible there.\
![screen from in-game mod list](.img/how_to__first_mod__ingame.png)