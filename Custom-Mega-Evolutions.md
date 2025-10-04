The key to custom mega evolutions lies in 2 core files, `../showdown/data/items.js` and `../showdown/data/pokedex.js`. Additionally, you have to define the custom form in your Cobblemon datapack, optionally the custom model in your resource pack, and the custom item in the Genesis config files.  

Now, let's say you'd like to create mega dragonite, using dragoninite as its held item. Let's go step by step through this process  

Items.js
---
Let's start with `items.js`. In this file, we need to define a new mega stone held item.  
The easiest way to ensure you're doing this section properly is to copy and paste an existing mega stone item. Let's take `absolite` for example:
```js
absolite: {
  name: "Absolite",
  spritenum: 576,
  megaStone: "Absol-Mega",
  megaEvolves: "Absol",
  itemUser: ["Absol"],
  onTakeItem(item, source) {
    if (item.megaEvolves === source.baseSpecies.baseSpecies)
      return false;
    return true;
  },
  num: 677,
  gen: 6,
  isNonstandard: "Past"
}
```  
Now, let's change this up for our dragoninite:
```js
dragoninite: {                   // Our showdown ID. This will be referenced in the Genesis config files
  name: "Dragoninite",           // This is referenced in pokedex.js, it is case sensitive
  spritenum: 576,
  megaStone: "Dragonite-Mega",   // This points to the species in pokedex.js
  megaEvolves: "Dragonite",      // Change who it mega evolves
  itemUser: ["Dragonite"],       // Change the user
  onTakeItem(item, source) {
    if (item.megaEvolves === source.baseSpecies.baseSpecies)
      return false;
    return true;
  },
  num: 10000,     // Set this to something that doesn't exist
  gen: 1,         // Dragonite is from gen 1, not gen 6, so we change this
  isNonstandard: "Past"
}
```  
That's all we need to do in `items.js`, so let's move on to `pokedex.js`.  

Pokedex.js
---
Again, let's take a look at absol as an example:
```js
absol: {
  num: 359,
  name: "Absol",
  types: ["Dark"],
  baseStats: { hp: 65, atk: 130, def: 60, spa: 75, spd: 60, spe: 75 },
  abilities: { 0: "Pressure", 1: "Super Luck", H: "Justified" },
  heightm: 1.2,
  weightkg: 47,
  color: "White",
  eggGroups: ["Field"],
  otherFormes: ["Absol-Mega"],
  formeOrder: ["Absol", "Absol-Mega"]
},
absolmega: {
  num: 359,
  name: "Absol-Mega",
  baseSpecies: "Absol",
  forme: "Mega",
  types: ["Dark"],
  baseStats: { hp: 65, atk: 150, def: 60, spa: 115, spd: 60, spe: 115 },
  abilities: { 0: "Magic Bounce" },
  heightm: 1.2,
  weightkg: 49,
  color: "White",
  eggGroups: ["Field"],
  requiredItem: "Absolite"
}
```  
Now to transfer this information to Dragonite..  

This is Dragonite's default Pokedex definition:
```js
dragonite: {
  num: 149,
  name: "Dragonite",
  types: ["Dragon", "Flying"],
  baseStats: { hp: 91, atk: 134, def: 95, spa: 100, spd: 100, spe: 80 },
  abilities: { 0: "Inner Focus", H: "Multiscale" },
  heightm: 2.2,
  weightkg: 210,
  color: "Brown",
  prevo: "Dragonair",
  evoLevel: 55,
  eggGroups: ["Water 1", "Dragon"]
}
```  
It's missing a couple of sections and a bit of information to enable it to mega evolve; Namely, `otherFormes: []`, and `formeOrder: []`. So let's add what we're missing:
```js
dragonite: {
  num: 149,
  name: "Dragonite",
  types: ["Dragon", "Flying"],
  baseStats: { hp: 91, atk: 134, def: 95, spa: 100, spd: 100, spe: 80 },
  abilities: { 0: "Inner Focus", H: "Multiscale" },
  heightm: 2.2,
  weightkg: 210,
  color: "Brown",
  prevo: "Dragonair",
  evoLevel: 55,
  eggGroups: ["Water 1", "Dragon"],
  otherFormes: ["Dragonite-Mega"],               // This name matches what we put in items.js
  formeOrder: ["Dragonite", "Dragonite-Mega"]    // Base forme goes first
}
```  
Now we need to define our new pokedex definition for Mega Dragonite:
```js
dragonitemega: {
  num: 149,
  name: "Dragonite-Mega",            // Matches items.js and what we added to the base forme
  baseSpecies: "Dragonite",
  forme: "Mega",
  types: ["Dragon", "Flying"],       // Changeable
  baseStats: { hp: 91, atk: 134, def: 95, spa: 100, spd: 100, spe: 80 },    // Changeable
  abilities: { 0: "Multiscale" },    // Changeable
  heightm: 2.2,                      // Changeable
  weightkg: 210,                     // Changeable
  color: "Brown",                    // Changeable
  eggGroups: ["Water 1", "Dragon"],  // Probably Changeable
  requiredItem: "Dragoninite"        // Matches what we named the item in items.js. Not the showdown ID, the Name.
}
```  
And that's all for the showdown code!  

---

More information will be added in the future. You can copy pre-existing megas from Cobblemon's species files and the existing megastone definitions in the Genesis Configs to finish creating your custom mega. Here are some helpful links:
- [Pokedex entries for mega forms](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/data/cobblemon/dex_entries/pokemon/hoenn/absol.json)
- [Species file that includes a mega form](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/data/cobblemon/species/generation3/absol.json)
- [Existing megastone item definitions](https://github.com/Unariginal/GenesisForms/blob/Release/src/main/resources/genesis_configs/items/held_items/megastones.json)