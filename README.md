# MHGU Recomp — Saved Meals

Saved Meals is a quality-of-life plugin for **Monster Hunter Generations Ultimate (MHGU) Recomp**. It lets you save, organize, and quickly order meal combinations from the in-game canteen.

## Features

- Save up to **40 meal presets**.
- Choose a meal system: **Attack**, **Defense**, **Elemental Resistance**, or **No System**.
- Select a main dish, sauce, taste, and the Food Skills for random-skill slots.
- Manage presets in Forge: save, rename, update, reorder, and delete them.
- Order saved presets from the canteen's **Saved Meals** menu, which appears after **Order**.
- Use the game's normal payment, Voucher, and Gourmet Voucher flows.

Presets are stored in `saved_meal_presets.ini` in the game's save-data directory. Existing presets are retained when updating the plugin.

## Build and install

The prebuilt `saved_meals.nro` is intentionally not included: the original binary contains the untranslated Chinese interface. Build a fresh NRO from this English source.

From the `source` directory, run:

```sh
cargo forge build --release
```

Place the resulting `saved_meals.nro` at:

```
SavedMeals/romfs/nativeNX/plugins/saved_meals.nro
```

Then install the `SavedMeals` folder in the MHGU Recomp mods directory.

## Always Active Food Skills

After the game's normal meal-completion routine, the plugin writes all three resolved Food Skill IDs into the hunter's active Food Skill slots. This makes every selected Food Skill active on each completed meal, without requiring a Gourmet Voucher.

- Works with the exact fixed and random Food Skills selected for a Saved Meals preset, including **Daily Random** and **Wine Daily Random**.
- For ordinary canteen orders, it uses the resolved skill IDs in the selected kitchen combo. If the game still exposes a `Daily Random` / `Wine Daily Random` marker instead of a real skill ID at hook time, that unresolved slot is skipped rather than writing an invalid ID.
- Does not add unselected skills, change meal effects, alter quest-duration behavior, or modify the game's Voucher handling.

The direct character-slot layout is based on the MHGU 1.4.0 profile used by the [MHGU overlay](https://github.com/jinghaihan/mhgu-overlay). The hook and pointer are version-specific; other game/Recomp builds need compatibility verification.

## Compatibility

The original project reports testing on **Windows**, with **MHGU Recomp 0.21.4** and game version **1.4.0**. Other Recomp versions and Android compatibility have not been verified.

## Credits and license

Based on [tsubami8/MHGU-Saved-Meals](https://github.com/tsubami8/MHGU-Saved-Meals). The original license and notices are preserved in [`source/LICENSE`](source/LICENSE).
