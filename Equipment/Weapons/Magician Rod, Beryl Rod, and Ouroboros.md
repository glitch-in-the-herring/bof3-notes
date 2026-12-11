## Magician Rod
| ID     |
| ------ |
| `0x20` |
Magician Rod increases the user's INT by 3
```
80165810 addiu  $a0, $s1, 0x000a ; load address of INT
80165814 jal    0x801654f4 ; go to stat change function
80165818 li     $a1, 0x0003 ; load stat change amount
```
This code can be found at `SLUS_004.22: 000cf810`
## Beryl Rod
| ID     |
| ------ |
| `0x25` |
Beryl Rod increases the user's INT by 5
```
80165824 addiu  $a0, $s1, 0x000a ; load address of INT
80165828 jal    0x801654f4 ; go to stat change function
8016582c li     $a1, 0x0005 ; load stat change amount
```
This code can be found at `SLUS_004.22: 000cf824`
## Ouroboros

| ID     |
| ------ |
| `0x28` |
Ouroboros increases the user's INT by 10.
```
80165840 addiu  $a0, $s1, 0x000a ; load address of INT
80165844 jal    0x801654f4 ; go to stat change function
80165848 li     $a1, 0x000a ; load stat change amount
```
This code can be found at `SLUS_004.22: 000cf840`