# Getting Started
To create your first handy straw golem (or any straw golem) you have to place a `Pumpkin` on top of a `Hay Bale`, or vice-versa you have to place a `Hay Bale` below a `Pumpkin`.

Then your fresh-spawned straw golem, after a moment of reflexion about the life, the universe, and everything, will start to harvest the nearest full grown crop for you. But be aware, because your handy straw golem is unable to pick up any drop, so you have to create an alternative method to collect the harvested crop. (Did someone say `Minecart`?)

# Optional Features
In the configuration page of this mod, you may found some optional feature.

## Auto Replant
The `Auto Replant` flag (false by default) allow your straw golem to turn any harvested crop into its fresh-planted (age set to zero) state. So, you just need a 5x5 field of potatoes, a drop-collector system and a straw golem and then **UNLIMITED POTATOES**. In my humble opinion, this feature is too game-breaking, that's why it's deactivated by default.

## Lifespan
The `Lifespan` key is used to set after how many ticks a straw golem will die by old age. By default is set to 168000 ticks, that's a Minecraft's week. If this key is set to -1 (the minimum possible value), then the straw golem will have an infinite lifespan.
One last thing, this key is not retroactive or if you set this key from 168000 to -1 for example, only new created straw golems will have an infinite lifespan.