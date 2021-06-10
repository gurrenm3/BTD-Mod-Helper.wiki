Explanations on Game.instance, InGame.instance, GameModel, the GameModel being cloned, Model vs Simulation, Models and their Behaviors, etc.


## Game.instance

From any of your .cs files, you can use `Game.instance` to access the BloonTD6 `Game`. This class contains many important references to the data structures that power the overall running of the game.

## The GameModel

Arguably the most important thing you'll find in `Game.instance` is `Game.instance.model` which is the main instance of the BloonsTD6 `GameModel` (but importantly not the only one). The `GameModel` isn't a model like a 3D display model, but rather a blueprint / collection of blueprints for playing a match of BloonsTD6.

For instance, for all the information about Towers, such as their behavior, cost, damage, etc are all held in `TowerModels` that you can find in `Game.instance.model.towers`. The `GameModel` contains various methods for finding `TowerModels` such as `GetTower()` and `GetTowerFromId()`.

Similarly all the information about upgrades are stored in the `UpgradeModel`s of `Game.instance.model.upgrades`, all the Bloons in `BloonModel`s of `Game.instance.model.bloons` and etc.

## InGame.instance

Similarly, you can use `InGame.instance` in any of your .cs files to access the `InGame` class which has a lot of important information and functions relating to 