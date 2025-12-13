I created files in localizations. One for Russian, the other for English. In them, I wrote the following:
```hjson
Mods: {
	Discraria: {
		Configs: {
			Config: {
				DisplayName: Rich Presence

				ApplicationID: {
					Label: Discord Application ID
					Tooltip: Discord Rich Presence application ID.
				}
			}
		}

		RichPresence: {
			Menu: In main menu
			Died: Died
			Fighting: Fighting
			in: in
			Explores: Explores the
		}
	}
}
```
The configuration translation works, but RichPresence does not. I call the text using this function.
```csharp
Language.GetTextValue("Mods.Discraria.RichPresence.Menu")
```
When called, it writes the key (`Mods.Discraria.RichPresence.Menu`) itself instead of what is specified in the localization. Please help, what is wrong and why is the text not being picked up by the specified key? The localization files are located in the Localization folder.