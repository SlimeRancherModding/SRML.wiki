# Introduction
SRML contains a class called **SRCallbacks** in **SRML.SR.SRCallbacks** that provides events for various common Slime Rancher events. This page documents it.

### OnSaveGameLoaded
`SRCallbacks.OnSaveGameLoaded(SceneContext context)`

Called whenever a saved game is loaded. Provides the SceneContext currently in use

### OnMainMenuLoaded
`SRCallbacks.OnMainMenuLoaded(MainMenuUI mainMenu)`

Called whenever the main menu is loaded

### OnActorSpawn
`SRCallbacks.OnActorSpawn(Identifiable.Id id, GameObject obj, ActorModel model)`

Called whenever an actor is spawned


## And many more to come!