Items are elements spawned reandomly on the map or on death of an enemy. Each Item has its unique effect triggered when the player walks over it. They can be categorized in two categories: Weapons and effects. The first one changes the weapon of the player the later does everything else.
Currently Implemented:
# Weapons
* See the [Weapons](https://github.com/hepfnepf/Blutfest/wiki/Weapons) page

# Effects
## Player
* [Health](https://github.com/hepfnepf/TopDownShooter/wiki/Effects#health)
* [Invincility](https://github.com/hepfnepf/TopDownShooter/wiki/Effects#invincility)
* [Ammo Infinity](https://github.com/hepfnepf/TopDownShooter/wiki/Effects#bullet-rain)
* [Runner](https://github.com/hepfnepf/Blutfest/wiki/Effects#runner)
* [Points](https://github.com/hepfnepf/Blutfest/wiki/Effects#point)
* [Drop Spike Balls](https://github.com/hepfnepf/Blutfest/wiki/Effects#drop-spike-balls)
## Enviroment
* [Bullet Time](https://github.com/hepfnepf/TopDownShooter/wiki/Effects#bullet-time)
* [Bullet Spiral](https://github.com/hepfnepf/Blutfest/wiki/Effects#bullet-spiral)
* [Ice](https://github.com/hepfnepf/Blutfest/wiki/Effects#ice)
* [Add time to item](https://github.com/hepfnepf/Blutfest/wiki/Effects#add-time-to-items)

# Code
Items are usally split in 2 nodes: The item as an object placed in the world, that can be picked up. And its effect. There are superclasses for both to be inherited from, when creating a new Item.