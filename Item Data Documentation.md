# Item Data Documentation

Item data in Platinum is composed of a sequence of data points stored in a binary format. This data is packaged into an archive located at `/data/itemtool/itemdata/pl_item_data.narc`. Each file within this archive corresponds to an item within the game, and each file adheres to the following byte-order schema:

1. Price (2-bytes in length)
2. Effect when held in battle
3. Power when its hold-effect triggers
4. Stolen effect when Plucked by an opponent
5. Effect when an attacker holding the item uses Fling
6. Power assigned to Fling when the attacker is holding this item
7. Power assigned to Natural Gift when the attacker is holding this item
8. A composite byte-pair (2-bytes in length):
   1. Bits 1 - 5: the type assigned to Natural Gift when the attacker is holding this item
   2. Bit 6: 1 if the item is important (cannot be Tossed), else 0
   3. Bit 7: 1 if the item can be registered to the Y button
   4. Bits 8 - 11: the bag pocket that the item is stored to in the field
   5. Bits 12 - 16: the bag pocket(s) that the item is stored to in battle
9. The function of the item in the field
10. The function of the item in battle
11. 1 if the item can be Used from the bag, 0 otherwise
12. Padding (always 0)
13. Either:
    1.  Raw data pertaining to an item which cannot be Used from the bag, or
    2.  Additional parameters pertaining to what effects occur when the item is Used

To ease the process of editing items, a dump of the item files has been provided in `data/items`; each file in this directory is in [JSON format](https://en.wikipedia.org/wiki/JSON), and edits to these files will be compiled as part of the standard build routine to reconstruct the item data archive.

## The Item Data JSON Files

Files in the data directory can be split into a few classifications:

- [Item Data Documentation](#item-data-documentation)
  - [The Item Data JSON Files](#the-item-data-json-files)
    - [Extra Raw Data](#extra-raw-data)
    - [Recovery Items](#recovery-items)
      - [HP and Status Recovery](#hp-and-status-recovery)
      - [PP Recovery](#pp-recovery)
    - [EV and Friendship Items](#ev-and-friendship-items)
    - [Key Items](#key-items)
  - [Editing an Existing Item](#editing-an-existing-item)

We'll go through an example of each to elaborate on the structure.

If you are unfamiliar with JSON as a structure, I recommend reading up on the basics [here](https://learnxinyminutes.com/docs/json/).

### Extra Raw Data

Example file: [`data/items/002.json`](https://github.com/lhearachel/plat-engine/blob/main/data/items/002.json) (Ultra Ball)

```json
{
    "name": "Ultra Ball",
    "price": 1200,
    "battle_effects": {
        "hold": {
            "effect": "NONE",
            "power": 0
        },
        "move": {
            "pluck": "NONE",
            "fling": {
                "effect": "NONE",
                "power": 0
            },
            "natural_gift": {
                "type": "NONE",
                "power": 0
            }
        }
    },
    "can_discard": true,
    "can_register": false,
    "field_pocket": "POKEBALLS",
    "field_function": "NONE",
    "battle_pocket": "POKEBALLS",
    "battle_function": "POKEBALLS",
    "is_usable": false,
    "extra_raw_data": [
        1,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0,
        0
    ]
}
```

This outlines much of the basic structure. Note that there are a few strings provided in all-caps; each of these maps to a defined constant used by the compilation routine which will translate value back to its appropriate byte-code value for you. The constants which are listed in this particular file are not typically ones that you will make any edits to (you should never have to add a new field pocket, for example).

As a general rule, any data that you see listed by `extra_raw_data` should ***not*** be modified.

### Recovery Items

We'll go through two separate examples here to cover the specific cases.

#### HP and Status Recovery

Example file: [`data/items/023.json`](https://github.com/lhearachel/plat-engine/blob/main/data/items/023.json) (Full Restore)

```json
{
    "name": "Full Restore",
    "price": 3000,
    "battle_effects": {
        "hold": {
            "effect": "NONE",
            "power": 255
        },
        "move": {
            "pluck": "NONE",
            "fling": {
                "effect": "NONE",
                "power": 30
            },
            "natural_gift": {
                "type": "NONE",
                "power": 0
            }
        }
    },
    "can_discard": true,
    "can_register": false,
    "field_pocket": "MEDICINE",
    "field_function": "RECOVERY",
    "battle_pocket": "STATUS_HP_RECOVERY",
    "battle_function": "RECOVERY",
    "is_usable": true,
    "on_use": {
        "recover": {
            "sleep": true,
            "poison": true,
            "burn": true,
            "freeze": true,
            "paralysis": true,
            "confusion": true,
            "hp": 255
        }
    }
}
```

Here is our first instance of an item that can be used from the bag. Notice how the pockets and functions change from the prior example. Additionally, note the `is_usable` field, which is now `true` rather than `false`; this is important for how the compilation routine processes your item data.

There's a new field here, as well: `on_use`. This field will be seen in future examples, and its exact structure varies. In essence, this will control what exactly your item does when it is used out of the bag in the field or in battle. This specific example is noteworthy in that it shows all of the specific values that pertain to HP and status recovery. Many of these are self-explanatory, but notice that `hp` is set to `255`; this is the value recognized by the game engine as pertaining to a maximum heal for HP.

#### PP Recovery

Example file: [`data/items/039.json`](https://github.com/lhearachel/plat-engine/blob/main/data/items/039.json) (Max Ether)

```json
{
    "name": "Max Ether",
    "price": 2000,
    "battle_effects": {
        "hold": {
            "effect": "NONE",
            "power": 255
        },
        "move": {
            "pluck": "NONE",
            "fling": {
                "effect": "NONE",
                "power": 30
            },
            "natural_gift": {
                "type": "NONE",
                "power": 0
            }
        }
    },
    "can_discard": true,
    "can_register": false,
    "field_pocket": "MEDICINE",
    "field_function": "RECOVERY",
    "battle_pocket": "PP_RECOVERY",
    "battle_function": "RECOVERY",
    "is_usable": true,
    "on_use": {
        "recover": {
            "pp": 127
        }
    }
}
```

Example file: [`data/items/040.json`](https://github.com/lhearachel/plat-engine/blob/main/data/items/040.json) (Elixir)

```json
{
    "name": "Elixir",
    "price": 3000,
    "battle_effects": {
        "hold": {
            "effect": "NONE",
            "power": 10
        },
        "move": {
            "pluck": "NONE",
            "fling": {
                "effect": "NONE",
                "power": 30
            },
            "natural_gift": {
                "type": "NONE",
                "power": 0
            }
        }
    },
    "can_discard": true,
    "can_register": false,
    "field_pocket": "MEDICINE",
    "field_function": "RECOVERY",
    "battle_pocket": "PP_RECOVERY",
    "battle_function": "RECOVERY",
    "is_usable": true,
    "on_use": {
        "recover": {
            "pp_all_moves": 10
        }
    }
}
```

Two new fields within these two files, both nested beneath `on_use > recover`: `pp` and `pp_all_moves`. The exact behavior for these values should be self-explanatory. Notice the use of `127` on the Max Ether, which is the value used by the game engine to mean a full PP restoration.

### EV and Friendship Items

Example file: [`data/items/048.json`](https://github.com/lhearachel/plat-engine/blob/main/data/items/048.json) (Carbos)

```json
{
    "name": "Carbos",
    "price": 9800,
    "battle_effects": {
        "hold": {
            "effect": "NONE",
            "power": 0
        },
        "move": {
            "pluck": "NONE",
            "fling": {
                "effect": "NONE",
                "power": 30
            },
            "natural_gift": {
                "type": "NONE",
                "power": 0
            }
        }
    },
    "can_discard": true,
    "can_register": false,
    "field_pocket": "MEDICINE",
    "field_function": "RECOVERY",
    "battle_pocket": "NONE",
    "battle_function": "NONE",
    "is_usable": true,
    "on_use": {
        "evs": {
            "speed": 10
        },
        "friendship": {
            "below_100": 5,
            "100_to_200": 3,
            "200_or_more": 2
        }
    }
}
```

Example file: [`data/items/049.json`](https://github.com/lhearachel/plat-engine/blob/main/data/items/049.json) (Calcium)

```json
{
    "name": "Calcium",
    "price": 9800,
    "battle_effects": {
        "hold": {
            "effect": "NONE",
            "power": 0
        },
        "move": {
            "pluck": "NONE",
            "fling": {
                "effect": "NONE",
                "power": 30
            },
            "natural_gift": {
                "type": "NONE",
                "power": 0
            }
        }
    },
    "can_discard": true,
    "can_register": false,
    "field_pocket": "MEDICINE",
    "field_function": "RECOVERY",
    "battle_pocket": "NONE",
    "battle_function": "NONE",
    "is_usable": true,
    "on_use": {
        "evs": {
            "sp_attack": 10
        },
        "friendship": {
            "below_100": 5,
            "100_to_200": 3,
            "200_or_more": 2
        }
    }
}
```

Example file: [`data/items/147.json`](https://github.com/lhearachel/plat-engine/blob/main/data/items/147.json) (Pomeg Berry)

```json
{
    "name": "Pomeg Berry",
    "price": 20,
    "battle_effects": {
        "hold": {
            "effect": "NONE",
            "power": 0
        },
        "move": {
            "pluck": "NONE",
            "fling": {
                "effect": "NONE",
                "power": 10
            },
            "natural_gift": {
                "type": "ICE",
                "power": 70
            }
        }
    },
    "can_discard": true,
    "can_register": false,
    "field_pocket": "BERRIES",
    "field_function": "BERRY",
    "battle_pocket": "NONE",
    "battle_function": "NONE",
    "is_usable": true,
    "on_use": {
        "evs": {
            "hp": -10
        },
        "friendship": {
            "below_100": 10,
            "100_to_200": 5,
            "200_or_more": 2
        }
    }
}
```

New fields here: `evs` and `friendship`. These values, like PP and HP, are relatively self-explanatory. Notice that these fields support signed values.

### Key Items

Example file: [`data/items/428.json`](https://github.com/lhearachel/plat-engine/blob/main/data/items/428.json) (Bicycle)

```json
{
    "name": "Bicycle",
    "price": 0,
    "battle_effects": {
        "hold": {
            "effect": "NONE",
            "power": 0
        },
        "move": {
            "pluck": "NONE",
            "fling": {
                "effect": "NONE",
                "power": 0
            },
            "natural_gift": {
                "type": "NONE",
                "power": 0
            }
        }
    },
    "can_discard": false,
    "can_register": true,
    "field_pocket": "KEY_ITEMS",
    "field_function": "BICYCLE",
    "battle_pocket": "NONE",
    "battle_function": "NONE",
    "is_usable": false
}
```

One of the key differences here is the value of `can_discard`, which is set to `false`. This is important for ensuring that a Key Item can't be thrown away by the player once they have acquired it.

## Editing an Existing Item

TODO
