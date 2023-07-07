`mhfdat.bin` is a large file. Despite containing no textures, models, or sound, it still amounts to 27.4MB when decompressed. With all this data to parse, it can help to know what everything is.

# Primary Structure
Most of `mhfdat.bin` is read from pointers. As such, only some top-level pointers must be in specific positions in the file. The rest of the information in the file is read relative to these pointers, so there's no definitive order different elements must be in.

## Header
The header of `mhfdat.bin` consists first of a file signature, followed by the top-level pointer array. 

When encrypted, the first four bytes of the file must be `65 63 64 1A` or `0x1A646365`, or else Monster Hunter Frontier will error out. Once decrypted, the file will be compressed, and will have a signature in the first four bytes of `4A 4B 52 1A`, or `0x1A524B4A`. ReFrontier's default settings will both decrypt and decompress any files you give it, so you don't need to worry about most of these details, just that these magic bytes mean certain things to Frontier.

Finally, when decrypted and decompressed, `mhfdat.bin` has three file signatures in the first 16 bytes. The first four bytes must be `6D 68 66 1A`, or `0x1A66686D`. The next four bytes must be `59 00 00 00`, or `0x00000059`, there is a four byte gap, and then the last four bytes must be `C8 0B 00 00`, or `0x00000BC8`. If any of these bytes are different, Frontier will crash. The four byte gap between the second and third signature is modified in memory after the file is read.

## Top-level Pointer array
After the sixteen byte signature, `mhfdat.bin` has a pointer array, which is used by Frontier to read the rest of the file. Many of these pointers aren't well understood, but what is known will be listed.

<details>

<summary> Details </summary>

### Top-level Pointer array details

There are a lot of pointers and I'm writing this table by hand so this is going to take a while, sit tight.

* Position: The location of the pointer in the file
* Address of discovery: Where this pointer was discovered when decompiling Frontier. This location is the offset of the instruction from the file's start. Ghidra names it the "Byte Source Offset"
* Aliases: More friendly names these pointers are given in patterns.
* Comments: Self-explanatory

|Position|Address of discovery|Aliases|Comments|
|--------|--------------------|-------|--------|
| `0x010` | `[mhfo-hd.dll + 0xaf46a3]` | | Seems to point to an array of important constants, such as the number of items in the game |
| `0x014` - `0x030` | N/A | | Empty, perhaps remnants of an older structure |
| `0x034` | `[mhfo-hd.dll + 0xaf47cc]` | `soArmorForging` | Points to an array of armor forging data structs |
| `0x038` | `[mhfo-hd.dll + 0xaf47cf]` | `soForging5` | Array of miscellaneous weapon forging data |
| `0x03c` | `[mhfo-hd.dll + 0xaf47d2]` | `soWUpgradePath` | Data of which weapons upgrade to which other weapons |
| `0x040` | `[mhfo-hd.dll + 0xaf47d5]` | | Currently unknown |
| `0x044` | `[mhfo-hd.dll + 0xaf47d8]` | | Currently unknown |
| `0x048` | `[mhfo-hd.dll + 0xaf47e1]` | | Currently unknown |
| `0x04c` | `[mhfo-hd.dll + 0xaf47c9]` | | Array of materials required to upgrade armor |
| `0x050` | `[mhfo-hd.dll + 0xaf480f]` | `soHead` | Head Armor Data |
| `0x054` | `[mhfo-hd.dll + 0xaf4852]` | `soBody` | Body Armor Data |
| `0x058` | `[mhfo-hd.dll + 0xaf4893]` | `soArm` | Arm Armor Data |
| `0x05c` | `[mhfo-hd.dll + 0xaf48d4]` | `soWaist` | Waist Armor Data |
| `0x060` | `[mhfo-hd.dll + 0xaf4922]` | `soLeg` | Leg Armor Data |
| `0x064` | `[mhfo-hd.dll + 0xaf482e]` | `soStringHead` | Array of Head Armor Names |
| `0x068` | `[mhfo-hd.dll + 0xaf4871]` | `soStringBody` | Array of Body Armor Names |
| `0x06c` | `[mhfo-hd.dll + 0xaf48b2]` | `soStringArm` | Array of Arm Armor Names |
| `0x070` | `[mhfo-hd.dll + 0xaf48fd]` | `soStringWaist` | Array of Waist Armor Names |
| `0x074` | `[mhfo-hd.dll + 0xaf4941]` | `soStringLeg` | Array of Leg Armor Names |
| `0x078` | `[mhfo-hd.dll + 0xaf4963]` | | Array of Equipment Description Strings |
| `0x07c` | `[mhfo-hd.dll + 0xaf49a6]` | `soMelee` | Melee Weapon Data |
| `0x080` | `[mhfo-hd.dll + 0xaf4a34]` | `soRanged` | Ranged Weapon Data |
| `0x084` | `[mhfo-hd.dll + 0xaf4a5d]` | `soStringRanged` | Array Ranged Weapon Names |
| `0x088` | `[mhfo-hd.dll + 0xaf49cd]` | `soStringMelee` | Array of Melee Weapon Names |
| `0x08c` | `[mhfo-hd.dll + 0xaf49d3]` | | Array of Melee Weapon Descriptions |
| `0x090` | `[mhfo-hd.dll + 0xaf4a63]` | | Array of Ranged Weapon Descriptions |
| `0x094` |
| `0x098` |
| `0x09c` |
| `0x0a0` |
| `0x0a4` |
| `0x0a8` |
| `0x0ac` |
| `0x0b0` |
| `0x0b4` |
| `0x0b8` |
| `0x0bc` |
| `0x0c0` |
| `0x0c4` |
| `0x0c8` |
| `0x0cc` |
| `0x0d0` |
| `0x0d4` |
| `0x0d8` |
| `0x0dc` |
| `0x0e0` |
| `0x0e4` |
| `0x0e8` |
| `0x0ec` |
| `0x0f0` |
| `0x0f4` |
| `0x0f8` |
| `0x0fc` | `[mhfo-hd.dll + 0xaf4db5]` | `soItemData` | Item Data |
| `0x100` | `[mhfo-hd.dll + 0xaf4da3]` | `soStringItem` | Item Names |
| `0x104` |
| `0x108` |
| `0x10c` |
| `0x110` |
| `0x114` |
| `0x118` |
| `0x11c` |
| `0x120` | `[mhfo-hd.dll + 0xaf4e5a]` | `soCarves` | Carve Drop Data |
| `0x124` | `[mhfo-hd.dll + 0xaf4e82]` | `soPartBreaks` | Part Break Data |
| `0x128` | 
| `0x12c` | `[mhfo-hd.dll + 0xaf4eb8]` | `soStrItemDesc` | Item Descriptions |
 
</details>