## Sage's Frock

| ID     |
| ------ |
| `0x16` |

Sage's Frock increases the wearer's INT by 3:
```
80165810 addiu  $a0, $s1, 0x000a ; load address of INT
80165814 jal    0x801654f4 ; go to stat change function
80165818 li     $a1, 0x0003 ; load stat change amount
```
This code can be found at `SLUS_004.22: 000cf810`
## Mind Shield
| ID     |
| ------ |
| `0x40` |

Mind Shield increases the wearer's INT by 5:
```
80165adc addiu  $a0, $s0, 0x000a ; load address of INT
80165ae0 j      0x80165b04
80165ae4 li     $a1, 0x0005 ; load stat change amount
80165b04 jal    0x801654f4 ; go to stat change function
```
This code can be found at `SLUS_004.22: 000cfa24`