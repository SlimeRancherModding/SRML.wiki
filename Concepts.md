# Concepts
Slime Rancher is a complicated game under the hood, and there's a lot of things about its codebase that need to be understood before you can start creating mods. This page serves as a repository for common concepts needed for modding Slime Rancher.

# Important classes
These are miscellaneous classes that are important to know for modding
## Identifiable.Id
An Enum containing the ID's of every [actor](#actors-data-models-and-you) in the game, suAch as slimes, food, toys, plorts, and slime science resources.
### Other Id Enums
Other notable Id classes that serve a similar purpose to Identifiable.Id include **Gadget.Id**, **LandPlot.Id**, **PediaDirector.Id** and **SpawnResource.Id**
## Ammo
Instead of inventories, Slime Rancher uses **Ammo**, which serves the exact same purpose as inventories.
Whenever Ammo is referred to, it is synonymous with inventory. See **SRML.SR.AmmoRegistry**

# Actors, Data Models, and You
Every object that moves and persists between game loads is known as an **Actor**. Each actor has an Identifiable.Id and an actor id, and gets saved to your saved game. Different types of actors store different types of data. Actor objects in the game interact with the save system indirectly, through objects known as **Data Models**. Different actors have different data models. For example, Slimes have `SlimeModel` and food has `ProduceModel`, these models are chosen based on the Identifiable.Id. `SlimeModel` and `ProduceModel` both extend from ActorModel. Non special actors get a BasicActorModel by default. Actors are instantiated with `SRBehaviour.InstantiateActor` instead of normal `GameObject.Instantiate` due to the fact that every actor needs a proper model. InstantiateActor takes care of that requirement.
Not only actors have models, but so do gadgets, landplots, and everything else that has a **persistent state**.
They are an essential part of the Slime Rancher save system.
In summary:
* All actors have Identifiable.Id's
* All actors have ActorModels
* Models are used for interacting with the savesystem
* Many things have models, not only Actors
* Models are very important

# Zones, cells, and region sets
**TODO**

# Contexts and Directors
Slime Rancher uses [singleton](https://en.wikipedia.org/wiki/Singleton_pattern) classes known as Contexts to store common data and behaviours the game needs to function. The two major contexts Slime Rancher has are the **GameContext** and the **SceneContext**.
These contexts contain many fields leading to Director classes, that each control a portion of the game.
Accessing these Directors through their respective Contexts is how we trigger and change behaviours for modding.

## GameContext
GameContext is a game-wide context that contains code that isn't specific to any particular gamestate (ie main menu vs in a game)
Can be accessed with `GameContext.Instance` after the preload step
Here is a list of some of the important Directors it contains:
### LookupDirector
The LookupDirector manages game assets and maps prefabs to their ID's. It contains methods for getting Actors, Gadgets, LandPlots, Toys, Vac Entries, Liquids, Gordos, and more.
Use this class if you want to access game assets and use **SRML.SR.LookupRegistry** to add new assets to it.
### SlimeDefinitions
SlimeDefinitions is a database of all slimes and their respective definitions.
Use this class if you want to access slimes and their definitions and change information such as diets.
Use **SRML.SR.SlimeRegistry** to add new SlimeDefinitions
### AutoSaveDirector
Handles saving and loading of saved games as well as game settings.
### MessageDirector
Handles localization and languages. You can register a bundle listener that gets called when the MessageDirector is ready, which is useful for anything that requires localization.
Use **SRML.SR.TranslationPatcher** to register new localizations in addition to classes in the **SRML.SR.Translations** namespace.
### UITemplates
Used for generating common UI instances, such as purchasable UI's, error dialogs, and more.
Use this class for generating UI instances.
Use **SRML.SR.PurchasableUIRegistry** for adding new purchase buttons to existing UI's
### InputDirector
Handles game input.

## SceneContext
This context holds code and data specific to the scene, and not the whole game. Its state is reset every time the scene changes, which includes loading a game, and exiting from a game to the main menu.
It can be accessed with `SceneContext.Instance` but some things may not have a valid state depending on the current scene. 
For a guaranteed valid SceneContext add a callback to SRCallbacks.OnSavedGameLoaded 

### PlayerState
Holds all data about the player, such as their ammo/inventory, health, upgrades, and more
### EconomyDirector
Handles the plort market and calculates plort values as time progresses
### TimeDirector
Handles fast forwarding and game time, as well as pausing and unpausing.
### ExchangeDirector
Handles generation and upkeep for Ranch Exchanges
### PediaDirector
Handles the slimepedia. Use it to get information about what's unlocked and what isn't, as well as other pedia related tasks.
Adding new pedia entries can be done through the **SRML.SR.PediaRegistry** class
### TutorialDirector
Handles and generates the tutorials that you see ingame.
### MailDirector
Handles Starmail.
Can add new mail entries with **SRML.SR.MailRegistry** class
### ProgressDirector
Handles progress tracking.
### GadgetDirector
Handles gadgets and blueprints, as well as most slime science related things.
Can add new Gadgets through **SRML.SR.GadgetRegistry**
### RegionRegistry
Handles loading and unloading of regions and zones.
### GameModel
Holds all [Data Models](#actors-data-models-and-you) in use by the current save.
Registers and unregisters actors and other things with persistent data, and can be used to access game state in certain situations

