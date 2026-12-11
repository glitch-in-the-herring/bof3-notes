| Spell ID    | Targeting                           | Power | AP  | Element | Battle Spell Call |
| ----------- | ----------------------------------- | ----- | --- | ------- | ----------------- |
| `0xc`<br>12 | `0x3a`<br>All<br>Always enemy party | 0     | 0   | None    | `0x1f`            |
Blitz deals repeated melee damage to a target while also draining half of the user's HP.
```
801eeef8 lhu    $v0, 0x5f18(at) ; load current HP
801eeefc nop    
801eef00 srl    $v0, 0x01 ; divide HP by 2
801eef04 lui    $at, 0x8014
801eef08 addu   $at, $v1
801eef0c sh     $v0, 0x5f18(at) ; store new HP
```
This code can be found at `out/BIN/BMAGIC/MAGIC012.EMI: 00000af8`.