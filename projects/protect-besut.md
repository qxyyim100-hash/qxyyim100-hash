[← Muhammad Qayyim](../README.md)

# Protect BESUT · Can one sapling save a village?

**Game Director & Creative Lead** · Godot · GDScript · Android

For Category B of the 5th UMPSA × HUAWEI GameCenter Mobile App Competition 2026, our three-person team built a survival game set in a coastal village inspired by Besut, Malaysia.

![The coastal village with its residents, shops and mobile controls](../assets/besut.png)

I wrote the story and designed the mechanics, levels and progression. After a kraken destroys his boat, Adam has to find his friends while defending the village. I wanted players to have a reason to care about the forest even while they were away.

## The last tree

At night, fire monsters attack mature trees. Water keepers fight fires and planters replace fallen trees. A newly planted sapling counts towards the village’s survival immediately, but it takes 30 seconds to grow into a target.

![Water keepers and fire monsters in the forest at night](../assets/forest.png)

| If the last tree is… | Does the village survive? | Can monsters attack it? |
| --- | --- | --- |
| A growing sapling | Yes | No |
| A healthy mature tree | Yes | Yes |
| A fallen tree with no replacement | No | No |

Our team implemented these rules in the [tree logic](https://github.com/Thunderoar/godottgame/blob/main/scripts/world/forest_tree.gd) and [village logic](https://github.com/Thunderoar/godottgame/blob/main/scripts/world/lobby.gd). A useful test is to save with a single sapling left, reload, and check that it finishes its remaining growth time.

## Team credits

Ayiz led project coordination and documentation. Muhammad Farhan handled technical implementation, art, audio, Android builds and testing. I led the game’s creative direction and design.

[Read my design notes](https://github.com/qxyyim100-hash/gamegodot) · [Explore the player guide](https://yizzan1.github.io/protect-besut/) · [Team repository](https://github.com/Thunderoar/godottgame)
