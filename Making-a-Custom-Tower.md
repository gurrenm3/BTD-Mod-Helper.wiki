Guide on using the new ModTower system to make a custom tower

Using custom models might be its own page 

This page will serve as a tutorial for creating a custom Tower. Having at least a partial understanding of the (ModContent)[https://github.com/gurrenm3/BTD-Mod-Helper/wiki/ModContent] system is recommended if you want a better understanding of what exactly these steps do.


# ModTower

The first and most important part of making a custom Tower is to create a new class in your project that extends from `ModTower`. As soon as you add in ` : ModTower` to your class, your IDE should prompt you to override a number of required Properties and one required method. The explanations for those are as follows:

## Required Properties

`TowerSet`: The family of Monkeys that your Tower should be put in. For now, just use one of the default constants provided of `PRIMRAY`, `MILITARY`, `MAGIC, or `SUPPORT`.

`BaseTower`: The id of the default BTD Tower that your Tower is going to be copied from by default. So, if your Tower is most similar to a Dart Monkey, for instance, you should do `public override string BaseTower => TowerType.DartMonkey;`

`Cost`: The base cost that your Tower should be on Medium difficulty.

`TopPathUpgrades`: The number of Upgrades your Tower has / will have in its Top path.

`MiddlePathUpgrades`: The number of Upgrades your Tower has / will have in its Middle path.

`BottomPathUpgrades`: The number of Upgrades your Tower has / will have in its Bottom path.

`Description`: The text description to use for this Tower, as seen in the Upgrade menu and stuff.

## ModifyBaseTowerModel

`ModifyBaseTowerModel(TowerModel towerModel)` is the only required method for you to override, and it's the most important. Here you will handle actually making your Tower different from the one you defined in `BaseTower`. 

The `towerModel` variable represents a `TowerModel` object that has already been prepared by the Mod Helper for you to edit. Basically all of the simple things like `name`, `id`, `tiers`, `appliedUpgrades`, `display` have already been taken care of at this point, so the main thing you need to do here is change the Tower's `behaviors`.

All this method actually needs to do is set up the 0-0-0 version of your Tower, because the `ModUpgrade` system will be doing the rest.
