# Concepts
Slime Rancher is a complicated game under the hood, and there's a lot of things about its codebase that need to be understood before you can start creating mods. This page serves as a repository for common concepts needed for modding Slime Rancher.

# Contexts and Directors
Slime Rancher uses [singleton](https://en.wikipedia.org/wiki/Singleton_pattern) classes known as Contexts to store common data and behaviours the game needs to function. The two major contexts Slime Rancher has are the **GameContext** and the **SceneContext**.
These contexts contain many fields leading to Director classes, that each control a portion of the game.
Accessing these Directors through their respective Contexts is how we trigger and change behaviours for modding.

## GameContext
GameContext is a game-wide context that contains code that isn't specific to any particular gamestate (ie main menu vs in a game)
Here is a list of some of the important Directors it contains:
### LookupDirector
The LookupDirector manages game assets and maps prefabs to their ID's. It contains methods for getting Identifiables, Gadgets, LandPlots, Toys, Vac Entries, Liquids, Gordos, and more.
Use this class if you want to access game assets.