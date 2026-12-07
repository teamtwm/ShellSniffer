# ShellSniffer
> [!WARNING]
> im like 100% sure this script no longer works due to Blue Wizard Digital rewriting the game in Rust and compiling it to WASM.
>
> as of 12/7/2026, there currently isnt a publicly known way to bypass this yet.
>
> for more information regarding this change, refer to [this message](https://discord.com/channels/1395137772100129019/1395143631169650838/1578153274953957437) in the statefarmclient discord

- hooks directly into the game's global catalog and player account data (gameGlobal) to map your inventory in real-time <3
- features an auditCategory() command to instantly crossreference owned items against unowned ones to generate a precise list for completionists and hoarders (such as myself)


# catalog reference list

list of internal category string keys extracted from `gameGlobal.catalog` for use with the inventory auditing

* `"Hats"`
* `"Stamps"`
* `"Soldier Primary Weapons"`
* `"Ranger Primary Weapons"`
* `"Scrambler Primary Weapons"`
* `"Eggsploder Primary Weapons"`
* `"Whipper Primary Weapons"`
* `"Crackshot Primary Weapons"`
* `"TriHard Primary Weapons"`
* `"Shared Secondary Weapons"`
* `"Grenades"`
* `"Melee"`

## these are the EXACT item names searching anything else wont bring up a result
