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

## Food Skill activation

This repository contains the English localization of the original Saved Meals plugin. It does **not** force Food Skills to activate, change their activation chances, alter meal effects, or modify Voucher behavior. Food Skills continue to follow the game's original rules.

## Compatibility

The original project reports testing on **Windows**, with **MHGU Recomp 0.21.4** and game version **1.4.0**. Other Recomp versions and Android compatibility have not been verified.

## Credits and license

Based on [tsubami8/MHGU-Saved-Meals](https://github.com/tsubami8/MHGU-Saved-Meals). The original license and notices are preserved in [`source/LICENSE`](source/LICENSE).
