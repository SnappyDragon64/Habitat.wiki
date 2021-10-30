Rafflesia was added in the update 0.1.

## Generation
<img src="https://i.imgur.com/znVBj4R.png" width="200">
It is found in Jungle biomes, excluding Bamboo Jungles. It generates in patches of 1-2 and has a default chance per chunk of 1 in 3. Generation attempts may be obstructed by bushes and trees.
<br clear="left"/>


## Behavior
It drops itself as an item when broken.

It can be planted on blocks in the tag `habitat:rafflesia_plantable_on`. By default, it contains Grass Block and Overworld Wood Logs.

When Bone Meal is used on it, it can create more Rafflesia flowers on valid blocks in an area around it.

When any entity collides with it, it creates an area of effect cloud lasting 1 second that applies the Poison effect for 12 seconds. It goes on cooldown until it is randomly ticked.

<img src="https://i.imgur.com/vOxaCbC.png" width="200">

A Suspicious Stew can be used on it to change the effect of the cloud created and grants the advancement ***Suspicious...***. Only one Suspicious Stew can be used at a time. A Comparator outputs a value of 1 with a Rafflesia containing a Suspicious Stew.

<img src="https://i.imgur.com/ZftqctW.png" height="200" align="right">

<img src="https://i.imgur.com/bYHRxko.png" width="200">

It can be planted in a flower pot.

<img src="https://i.imgur.com/BQFsNM4.png" width="100">

## IDs and Data
| Block             | Item              |
|-------------------|-------------------|
| habitat:rafflesia | habitat:rafflesia |

| Blockstate  | Values     |
|-------------|------------|
| on_cooldown | true/false |
| has_stew    | true/false |

| Block Tag                      | Content                                          |
|--------------------------------|--------------------------------------------------|
| habitat:rafflesia_plantable_on | #minecraft:logs_that_burn, minecraft:grass_block |