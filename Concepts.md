# Concepts
Slime Rancher is a complicated game under the hood, and there's a lot of things about its codebase that need to be understood before you can start creating mods. This page serves as a repository for common concepts needed for modding Slime Rancher.

# Contexts and Directors
Slime Rancher uses [singleton](https://en.wikipedia.org/wiki/Singleton_pattern) classes known as Contexts to store common data and behaviours the game needs to function. The two major contexts Slime Rancher has are the **GameContext** and the **SceneContext**.
These contexts contain many fields leading to Director classes, that each control a portion of the game.
Accessing these Directors through their respective Contexts is how we trigger and change behaviours for modding.

## GameContext
GameContext is a game-wide context that contains code that isn't specific to any particular gamestate (ie main menu vs in a game)
Can be accessed with `GameContext.Instance` after the preload step
Here is a list of some of the important Directors it contains:
### LookupDirector
The LookupDirector manages game assets and maps prefabs to their ID's. It contains methods for getting Identifiables, Gadgets, LandPlots, Toys, Vac Entries, Liquids, Gordos, and more.
Use this class if you want to access game assets and use **SRML.SR.LookupRegistry** to add new assets to it.
### SlimeDefinitions
SlimeDefinitions is a database of all slimes and their respective definitions.
Use this class if you want to access slimes and their definitions and change information such as diets.
Use **SRML.SR.SlimeRegistry** to add new SlimeDefinitions
### AutoSaveDirector
Handles saving and loading of saved games as well as game settings.
### MessageDirector
Handles localization and languages. You can register a bundle listener that gets called when the MessageDirector is ready, which is useful for anything that requires localization.
Use **SRML.SR.TranslationPatcher** to register new localizations.
### UITemplates
Used for generating common UI instances, such as purchasable UI's, error dialogs, and more.
Use this class for generating UI instances.
Use **SRML.SR.PurchasableUIRegistry** for adding new purchase buttons to existing UI's
### InputDirector
Handles game input.

## SceneContext
This context holds code and data specific to the scene, and not the whole game. Its state is reset every time the scene changes, which includes loading a game, and exiting from a game to the main menu.
It can be accessed with `SceneContext.Instance` but some things may not have a valid state depending on the current scene.