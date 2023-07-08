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

In order to understand how these scripts are utilized, we first must understand what data is assigned to moves. The following struct definition outlines the data contract:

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