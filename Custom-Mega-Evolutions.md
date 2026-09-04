# Custom Mega Evolutions

A walkthrough for adding a brand-new Mega Evolution that doesn't ship with GenesisForms — using **Mega Dragonite** (holding a new "Dragoninite" stone) as the running example throughout.

> [!IMPORTANT]
> Adding a custom Mega Evolution touches **four separate systems**, in this order. Skipping or mismatching a step is the #1 cause of "it doesn't work" — the checklist below is also your troubleshooting guide.

| # | System | What you're doing | Why |
|---|---|---|---|
| 1 | Pokémon Showdown (`items.js`) | Register the mega stone as a battle item | Drives the actual battle mechanics (stat boost, ability/type change) |
| 2 | Pokémon Showdown (`pokedex.js`) | Register the Mega form's species data | Base stats, ability, and typing while Mega Evolved |
| 3 | Cobblemon datapack | Register the form as a species aspect | Lets Cobblemon render/track it as a distinct form |
| 4 | GenesisForms (`mega_evolutions.json`) | Link the item to the form change | The actual trigger — GenesisForms won't touch a Pokémon it doesn't know about |

Optionally, a Cobblemon resource pack model/texture for step 3 if you want the Mega form to look different — without one, it'll use the base Pokémon's model.

---

## Step 1 — Showdown `items.js`

The easiest way to do this correctly is to copy an existing mega stone entry and change the values. Here's Absolite as a reference:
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

Adapted for Dragoninite:
```js
dragoninite: {                   // Showdown ID — this is what "showdown_id" points to in mega_evolutions.json (Step 4)
  name: "Dragoninite",           // Referenced by pokedex.js below. Case-sensitive.
  spritenum: 576,
  megaStone: "Dragonite-Mega",   // Must match the species key you'll add in pokedex.js
  megaEvolves: "Dragonite",
  itemUser: ["Dragonite"],
  onTakeItem(item, source) {
    if (item.megaEvolves === source.baseSpecies.baseSpecies)
      return false;
    return true;
  },
  num: 10000,     // Pick a number that isn't already used
  gen: 9,         
  isNonstandard: "Future"
}
```

> [!NOTE]
> `num` just needs to be unique within `items.js` — it isn't a Minecraft item ID and doesn't need to match anything in GenesisForms.

## Step 2 — Showdown `pokedex.js`

First, the base species needs to know it *has* a Mega form. Absol's base entry:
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
}
```

Dragonite's default entry is missing `otherFormes`/`formeOrder` entirely, so add them:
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
  otherFormes: ["Dragonite-Mega"],               // Matches items.js's megaStone value
  formeOrder: ["Dragonite", "Dragonite-Mega"]    // Base form always goes first
}
```

Then define the Mega form itself as a new entry, using Absol-Mega as a reference:
```js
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

And for Dragonite:
```js
dragonitemega: {
  num: 149,
  name: "Dragonite-Mega",            // Must match items.js's megaStone and the base form's otherFormes entry
  baseSpecies: "Dragonite",
  forme: "Mega",
  types: ["Dragon", "Flying"],       // Changeable
  baseStats: { hp: 91, atk: 134, def: 95, spa: 100, spd: 100, spe: 80 },    // Changeable
  abilities: { 0: "Multiscale" },    // Changeable
  heightm: 2.2,                      // Changeable
  weightkg: 210,                     // Changeable
  color: "Brown",                    // Changeable
  eggGroups: ["Water 1", "Dragon"],  // Probably changeable
  requiredItem: "Dragoninite"        // The item's display Name from items.js — not its Showdown ID
}
```

That's the entire Showdown side — this alone would make Mega Dragonite work correctly in battle if you already had a way to apply the form. The remaining steps are what actually let a player hold an item and trigger it in-game.

## Step 3 — Cobblemon datapack (species aspect)

Cobblemon needs to know `Dragonite-Mega` exists as a distinct form/aspect so it can render and track it independently of base Dragonite — this is Cobblemon's own species/species-feature/pose system, not something GenesisForms defines.

> [!NOTE]
> This is genuinely Cobblemon datapack territory, so the exact JSON schema (species aspects, species-features, posers/animations) is best followed from Cobblemon's own reference material rather than reproduced here secondhand — see the links below. Broadly, you're giving Dragonite an `otherForms`-style entry and defining a species-feature so the aspect string GenesisForms sets in Step 4 (`feature_value`, e.g. `"mega"`) is something Cobblemon actually recognizes as a valid form on that species.

Helpful references:
- [Pokedex entries for mega forms](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/data/cobblemon/dex_entries/pokemon/hoenn/absol.json)
- [Species file that includes a mega form](https://gitlab.com/cable-mc/cobblemon/-/blob/main/common/src/main/resources/data/cobblemon/species/generation3/absol.json)
- The [official Cobblemon documentation](https://cobblemon.com/) for adding custom species forms/aspects in a datapack

## Step 4 — Optional: resource pack model/texture

If you don't add a custom model, the Mega form will use Dragonite's base model — perfectly fine if you're not changing its appearance. If you do want a distinct look, that's a Cobblemon resource pack model/pose/texture, tied to the same aspect from Step 3.

## Step 5 — Register it in GenesisForms (`mega_evolutions.json`)

This is the step that actually connects everything above to a Minecraft item a player can hold. Add a new entry to [Mega_Evolutions.json](Mega_Evolutions.json):
```json
"mega_dragonite": {
  "required": {
    "species": "dragonite",
    "aspects": [],
    "moves": []
  },
  "feature_name": "mega_evolution",
  "feature_value": "mega",
  "has_item": true,
  "item_information": {
    "showdown_id": "dragoninite",
    "item_id": "dragoninite",
    "lore": [
      "<gray>A stone that lets Dragonite Mega Evolve in battle."
    ]
  }
}
```

| Field | Must match |
|---|---|
| `required.species` | Dragonite's species name (lowercase). If you're gating the mega behind a regional form or a known move, `aspects`/`moves` go here too — see [Mega_Evolutions.json](Mega_Evolutions.json) for details. |
| `feature_name` / `feature_value` | The species feature and value set on the Pokémon when Mega Evolved. Leave as `mega_evolution`/`mega` unless Step 3's datapack work used something else. |
| `item_information.showdown_id` | **Must exactly match** the item key you created in `items.js` (Step 1) — this is what actually links the Minecraft item to Showdown's battle logic. A typo here is the single most common reason a mega stone "does nothing" in battle. |
| `item_information.item_id` | The Minecraft item ID GenesisForms will register for you (e.g. `genesisforms:dragoninite`). Pick something unique — this becomes a real registered item. |

> [!WARNING]
> **Registering a brand-new item requires a full server restart, not `/genesis reload`.** Minecraft/Fabric items can only be registered once, during mod startup — `/genesis reload` (see [Commands](Commands)) reloads config *values* live, but it can't create a new item mid-session. If you add a new `mega_evolutions.json` entry with a new `item_id`, restart the server before testing.

## Step 6 — Test it

After restarting, give yourself the new item — see [Commands](Commands) for the exact give-command syntax — hold it on a Dragonite, and Mega Evolve in battle the same way any other mega stone works (equip a Mega accessory, then battle — see [How-It-Works](How-It-Works)).

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Item exists, but holding it does nothing in battle | `showdown_id` in `mega_evolutions.json` doesn't exactly match the `items.js` key. |
| Battle mechanics work, but the Pokémon doesn't visually change / Cobblemon doesn't recognize the form | Step 3 (Cobblemon species aspect) is missing or the aspect name doesn't match `feature_value`. |
| New item never shows up at all | The server wasn't restarted after adding a new `item_id` (see the warning above). |
| Mega Evolution triggers on the wrong Pokémon, or won't trigger at all | `required.species`/`aspects`/`moves` in `mega_evolutions.json` don't match the actual Pokémon — remember `aspects` must ALL be present (regional forms, gender, etc. from Cobblemon's own aspect list), and `moves` must ALL be known. |

## See Also
- [Mega_Evolutions.json](Mega_Evolutions.json) — the full config schema referenced in Step 5.
- [How-It-Works](How-It-Works) — how Mega Evolution actually triggers in-game (accessory + held item, in battle).
- [Commands](Commands) — giving yourself the new mega stone, and `/genesis reload`.
- [Events](Events) — adding a custom particle/glow effect to your new Mega Evolution.
