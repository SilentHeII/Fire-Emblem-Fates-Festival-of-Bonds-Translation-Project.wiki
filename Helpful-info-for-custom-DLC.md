## ContentInfoArchive

In order to edit a specific slot quickly in the ContentInfoArchive, here's the equation to find out the offset for a slot.

Decimal `200(X-1)+208` 

Hexadecimal `C8(X-1)+D0`

Where X is the slot number you want. The resulting number is the offset for your slot. The offset for the icon is 192 (C0) bytes ahead.

Here is a general structure of each slot provided by DeathChaos on gbatemp:
> 0x0-0x3F: DLC title

> 0x40-0xBF: DLC description

> 0xC0-0xC3:Icon index

> 0xC4-0xC7: unknown

## DLC content (North American Version)
|Slot occupied|NCCH Container|Contents of DLC|
|---|---|---|
|0|`0000008d.app`|Icons and info for Dragon's Gate|
|1|`00000001.app`|Fire Emblem Fates:Birthright|
|2|`00000002.app`|Fire Emblem Fates:Conquest|
|3|`00000035.app`|Fire Emblem Fates:Revelations|
|9|`0000006a.app`|Ghostly Gold|
|10|`00000067.app`|Boo Camp|
|11|`0000006b.app`|Museum Melee|
|12|`00000068.app`|Beach Brawl|
|13|`0000006d.app`|Royal Royale|
|14|`00000040.app`|Before Awakening|
|15|`0000006f.app`|Hidden Truths 1|
|16|`00000070.app`|Hidden Truths 2|
|39|`00000072.app`|Vanguard Dawn|
|40|`00000074.app`|Anna on the Run|
|49|`00000076.app`|Ballistician Blitz|
|50|`00000079.app`|Witches' Trial|
|51|`00000077.app`|A Gift From Anna|
|53|`0000007c.app`|Another Gift from Anna|
|56|`0000007f.app`|I: In Endless Dreams|
|57|`00000086.app`|II: Realms Collide|
|58|`00000088.app`|III: The Changing Tide|
|59|`0000008a.app`|IV: Light's Sacrifice|
|60|`0000008c.app`|V: Endless Dawn|
|61|`0000008e.app`|End: Lost in the Waves|

