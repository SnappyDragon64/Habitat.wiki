**Habitat** allows a fair amount of configurability to allow it to fit smoothly with other mods and modpacks. The config is detailed below.

## MISC
* The effect pools of suspicious stews crafted with Fairy Ring Mushrooms and the Pooka can be configured. Effects are entered in the format (effectID:duration) where duration is in seconds. Multiple effects are separated using commas.
    * suspicious_stew_effects: Effects for Suspicious Stews crafted with a Fairy Ring Mushroom. One of these is randomly picked when it is crafted or obtained by milking a Brown Mooshroom after feeding it a Fairy Ring Mushroom.
    * pooka_positive_effects: Effects that a Pooka grants itself when hurt or to the player while they are following them.
    * pooka_negative_effects: Effects that a Pooka grants to the entity that causes it damage.

## WORLDGEN
* The generation chances of worldgen features can be configured. Features have a 1 in X chance of generating per chunk where X is the config value.
* Average and minimum spacing of structures can be configured. Average spacing is the average distance in chunks between structures. Minimum spacing is the closest distance in chunks that two structures of the same type can generate.
* Biome whitelists and blacklists for worldgen features and structures can be configured. This can be used to add features to biomes not included in the checks done in code or to prevent them from generating in biomes where they would.