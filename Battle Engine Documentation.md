# Move Scripting Documentation

Moves in vanilla Platinum are composed using two core components:

1. Effect scripting, which controls the sequence of actions that are applied to the underlying battle engine in order to do what the move does.
2. Animation scripting, which controls the sequence of actions taken by the graphics engine to provide visual flair to the move.

Each of these components makes use of its own custom byte-code translation sequence to minimize as much duplicate code as possible. This document aims to provide a high-level view at how moves are scripted using these byte-code sequences and how such sequences are translated into actual effects on the battle engine.

## Effect Scripting

At present, this repository exposes a translated version of the byte-code sequences applied to various moves from the three following archives:

* `/battle/skill/be_seq.narc`
* `/battle/skil/sub_seq.narc`
* `/battle/skill/waza_seq.narc`

Respectively, these translations are split into files provided in:

* `plat-engine/armips/asm/battle/effscr`
* `plat-engine/armips/asm/battle/subscr`
* `plat-engine/armips/asm/battle/movscr`

The files provided by this repository are further deconstructed to be human-readable for ease of use. The commands available to the scripting engine are documented in `plat-engine/armips/include/battle_scrcmd.s`.

The starting point for any move's execution sequence is `waza_seq.narc`. Every move has an entry in this NARC. The vast majority of them are very simple, downright identical to the following:

```
movscr_000:
    JumpToMoveEffectScript
```

All this script does, then, is jump to the effect script used by the move. How is that determined? In order to answer that question, we first must understand what data is assigned to moves. The following struct definition outlines the data contract:

```c
struct MoveData {
    u16 effect;
    u8  category;
    u8  power;
    u8  type;
    u8  accuracy;
    u8  pp;
    u8  effectChance;   // as a percentage
    u16 target;
    s8  priority;

    // move flags mask, each of these is a single bit in the mask
    u8  makesContact        :1,
        blockedByProtect    :1,
        bouncedByMagicCoat  :1,
        stolenBySnatch      :1,
        canBeMirrorMoved    :1,
        triggerKingsRock    :1,
        animationHidesHPBar :1,
        animationHidesShadow:1;
};
```

The data point of interest for effect scripting is the first: `effect`. When a move is executed, the battle engine uses this value as an offset into `be_seq.narc` to load the effect utilized by the move. For example, consider a simple case with Rolling Kick (move ID 27, effect ID 31); the following `movscr` will be loaded (dumped as `movscr_027.s`):

```asm
movscr_027:
    JumpToMoveEffectScript
```

which will, in turn, load the following `effscr` (dumped as `effscr_031.s`):

```asm
effscr_031:
    SetVar OP_SET, VAR_ADD_STATUS_INDIRECT, ADDL_EFFECT_DEFENDER | ADDL_EFFECT_FLINCH
    CriticalCalc
    DamageCalc
    End
```

This effect script is very simple, only setting a flag... where, then, is the effect itself for a flinch actually applied?

Notice the `VAR_ADD_STATUS_INDIRECT`. This is where an additional effect is applied to a move. Deeper in the engine, after damage has been done, the battle engine will determine if any effect is attached to the move (in this case, there is: effect 31), if the effect applies (which may be susceptible to random chance), and then which sequence to load from `sub_seq.narc`. That determination is made using a direct mapping table for each additional effect type to an extra sequence to be run, which is located at `0x33CE4` in overlay 16.

> ⚠ NOTE ⚠ - At present, the engine makes use of the default table, which cannot be expanded. For move expansion, we will need to make new mappings, which will mandate an expansion (and, likely, a complete relocation) of the table.

For this effect in particular, the mapping leads us to the following `subscr` (dumped as `subscr_014.s`, trimmed here for presentation):

```asm
// SUBSCR_TRY_FLINCH
subscr_014:
    @ If the move missed, then there's no point trying to flinch; quit out.
    CheckMoveMissed BATTLER_EFFECT_TARGET, subscr_014_End
    @ Substitutes are immune to flinching.
    CheckSubstitute BATTLER_EFFECT_TARGET, subscr_014_NoFlinchingAllowed
    @ Check for Inner Focus.
    MoldBreakerAbilityCheck MODE_HAVE, BATTLER_EFFECT_TARGET, ABILITY_INNER_FOCUS, subscr_014_InnerFocus
    @ Check for Shield Dust. No special output handling.
    If NOT_EQUAL, VAR_EFFECT_TYPE, ADDL_EFFECT_INDIRECT, subscr_014_ApplyFlinch
    MoldBreakerAbilityCheck MODE_HAVE, BATTLER_EFFECT_TARGET, ABILITY_SHIELD_DUST, subscr_014_End
subscr_014_ApplyFlinch:
    SetMonData OP_SET_FLAG, BATTLER_EFFECT_TARGET, BATTLE_MON_CONDITION_2, CONDITION_V_FLINCHED
subscr_014_End:
    End
```

And here is where the sequences for checking for the various effects that interact with flinch are located!

A number of script commands have been shown here so far; for a complete reference, documentation is provided at `plat-engine/armips/include/battle_scrcmd.s`.

## Animation Scripting

> ⚠ TODO ⚠
