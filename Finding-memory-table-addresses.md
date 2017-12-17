# Creating memory tables

Here the some various techniques can be found to aid towards creating a new memory table for an unsupported version of Diablo II.

(This section was copied and slightly edited from Zutatenzuppe's comments in a commit).

## Base addresses

When using a debugger to find the memory addresses you might need to convert the address by adding or subtracting the base address. The base address will be added by the application so all addresses found in a debugger should be subtracted by the base addresses before being written into a memory table.

## Memory address fields

Here you can find some information about how to get values for the `GameMemoryAddressTable` fields.

### `GameMemoryAddressTable.World`

// new
- find address of GameId
- set a memory read breakpoint on the found address (see [screenshot](https://imgur.com/X3ERTIb))
- step out of the function ([screenshot](https://imgur.com/ZcEl2tN))
- go into the next function
- in there, go into the function between critical section ([screenshot](https://imgur.com/t5m26HQ))
- note EDX value, this is where `World` is at the moment ([screenshot](https://imgur.com/CXrw9uL))
- in cheat engine make a pointer scan for that address ([screenshot](https://imgur.com/5ld0hc5))
- use the found address (should be in D2Game.dll in Diablo 1.13) ([screenshot](https://imgur.com/tyVRHjA))

// old
- Launch Diablo II.
- Scan for `0`.
- Start a game .
- Scan for changed value.
- Relaunch Diablo II and start a game.
- Scan for unchanged value.
- Leave game.
- Scan for `0`.
- Do that until about 200 addresses are left. While in game, some addresses change, but when clicking outside of game, they are unchanged again. Remove those addresses.
- Remove all addresses that are not static.
- Remove all addresses where the values do not look like addresses.
- There should be about 11 remaining addresses, browse memory of those.
- The one you are looking for has:
  - Lots of 0000000 before it.
  - Another address close afterwards.
  - A counter of some sort a bit after that (or loop variable or something).
  - A value field whose value is changing every some seconds.
- To verify, go to that found address +24 and check if there is a int (= 3) there.

### `GameMemoryAddressTable.GameId`

- Launch Diablo II.
- Scan for int unknown value.
- Start a game (wait until ingame, not character generation).
- Scan for changed value.
- Start a game with another character (maybe even with same character, not verified)
- Scan for increased value by 1.
  - Repeat until satisfied.
- The address you are looking for contains a big number (like 4375318)!!
- There should be one static address left which is our GameId address.  

for 1.13c the found address should be in D2Net.dll

### `GameMemoryAddressTable.PlayerUnit`

Tricky... Might not always work.

- Go to town and stand still.
- Scan for int `5`.
- Start running.
- Scan for int `3`.
- Start walking.
- Scan for int `6`.
- Stand still.
- Scan for int `5`.
- There should be some addresses (e.g. `$05DF8B10` and `$05E02710`).
- Unpause the game if needed.
- Watch for both addresses + 34 (`$05DF8B44` and `$05E02744`). Discard the address where the value stays 0.
- Note that address - 44 (e.g. `$05DF8B00`).
- Make a scan for that address.
- It is the first static address (see [example 1.14b](https://imgur.com/a/OZ7tf), [example 1.13c](https://imgur.com/a/IiiRd))

### `GameMemoryAddressTable.Area`

- Go to an area (e.g. rouge camp).
- Scan for unknown value.
- Wait a bit.
  - Repeat from here if needed.
- Scan for unchanged value.
- Go to another area (e.g. cold plains).
- Scan for changed value.
- Wait a bit.
- Scan for unchanged value.
  - Repeat above if needed.
- There should be some addresses. Browse all.
- It should be the one address that has lots of `000000` before and lots of `FFFFFFF` afterwards

### `GameMemoryAddressTable.GlobalData`

- Launch Diablo II.
- Start a game.
- Search `0000170300001703` (hex, 8 bytes).
- That address - 0x44.
- Make a pointer scan for that address.
- Choose the one address that has 0 offset.
- address should be in:
  - 1.14: Game.exe
  - 1.13: D2Common.dll (the address is the found address + D2Common.dll offset - Game.exe base address)

### `GameMemoryAddressTable.LowQualityItems`

- Search `43 72 75 64 65 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 AE 51 43 72 61 63 6B 65 64 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 BD 06 44 61 6D 61 67 65 64`
  (value type: array of byte)
- Note the address (e.g. `$066FC2F0`).
- Search for the found address (hex, value type: 4 bytes).
- Note the address, should be only one static (e.g. `$0096CC5C`).
- That address - 4.

### `GameMemoryAddressTable.ItemDescriptions`

Tricky... Might not work!

- Search `66 6C 70 68 61 78 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 69 6E 76 68 61 78 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 69 6E 76 68 61 78 75 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 69 6E 76 68 61 78 75`.
- Note the first address (e.g. `$0566D00C`).
- Search for the found address duplicated (hex, value type: 8 bytes, e.g. `0566D00C0566D00C`).
- The found address - 4.

### `GameMemoryAddressTable.MagicModifierTable`

- Search `6F 66 20 48 65 61 6C 74 68 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 2D 07 00 00 03 00 00 00 00 00 00 00 01 00 00 00 01 00 00 00 FF FF FF FF 00 00 00 00 00 00 00 00 00 00 00 00 FF FF FF FF 00 00 00 00 00 00 00 00 00 00 00 00 01 00 FF 00 07 00 00 00 01 00 00 00 00 00 00 00 01 05 FF FF 00 00 03 00 25 00 33`
- Note the address (e.g. `$0599CE8C`).
- Search for the found address duplicated (hex, value type: 8 bytes, e.g. `0599CE8C0599CE8C`).
- The found address - 4.

### `GameMemoryAddressTable.RareModifierTable`

- Search `00 00 00 00 00 00 00 00 00 00 00 00 15 09 00 00 1E 00 20 00 21 00 22 00 1C 00 43 00 00 00 00 00 00 00 00 00 00 00 62 69 74 65 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 16 09 00 00 1E 00 20 00 21 00 22 00 43 00 00 00 00 00 00 00 00 00 00 00 00 00 73 63 72 61 74 63 68`.
- Note the address (e.g. `$066364BC`).
- Search for the found address duplicated (hex, value type: 8 bytes, e.g. `066364BC066364BC`).
- The found address - 4.

### Indexer Tables

#### generic (can be used for all below, more accurate and easy to find correct values)
- Go ingame. Hover over an item an note its name (i use "Kurzstab" in this example. starting item of sorc)
- Unhover the item
- In Cheat engine, search for the item string name ([screenshot](https://imgur.com/gUmFRNV))
- There may be more than one address, if unsure which to chose, browse memory for the address. There one you are looking for should look like [this](https://imgur.com/1rk2Qyi).
- Set a memory breakpoint on the address.
- Switch back to game and hover the item. Breakpoint should be hit([screenshot](https://imgur.com/TYDF5Bc))
- step out of the function ([screenshot](https://imgur.com/nzVHKIg))

*so, somehow diablo2 already knew where to look for that string. but how? the answer is some lines above. it has to use the correct index/address tables, and this gets determined in another function some lines above.*
- follow that call ([screenshot](https://imgur.com/V34u6XB))
- and follow the jump... ([screenshot](https://imgur.com/WgC5nP9))
- you then see a function that compares something with 0x4E20 first, and then with 0x2710 ([screenshot](https://imgur.com/sdgih7h))

*this function returns the correct index and address table pointers for the given identifier. it puts the index table in EAX and the address table in EDX*
- you can step through this function, or just trust the values from in the [screenshot](https://imgur.com/rHl3YEq)
- use those addresses, eg `0x1E0AA4`, `0x1E0A90` etc.
At least in 1.13 the addresses are relative to D2Lang.dll. You may need to look what the base address is of D2Lang.dll and substract this. ([screenshot](https://imgur.com/xfaYu3L))


#### `GameMemoryAddressTable.StringIndexerTable`

- See `GameMemoryAddressTable.StringAddressTable`.
- That address - 4.

#### `GameMemoryAddressTable.StringAddressTable`

Finding this address may be language dependent, but the address should be the same.

- Open a game.
- For German (search in Unicode mode):
  - Search `Kampfstab` and go back to the [ms]. Use that address.
- For English:
  - Search `Quarterstaff` and use that address.
- Browsing the found address should give something like in the [Screenshot](https://imgur.com/1AuC11w)
- Note the address (e.g. `$00C56024`).
- Search for the found address (hex, value type: 4 bytes).
- Note the non-static address (e.g. `$05A03C24`).
- Search for the found address (hex, value type: 4 bytes).
- The found address is the `StringAddressTable`.

#### `GameMemoryAddressTable.PatchStringIndexerTable`

- See `GameMemoryAddressTable.PatchStringAddressTable`.
- Take that address + 14.

#### `GameMemoryAddressTable.PatchStringAddressTable`

Finding this address may be language dependent, but the address should be the same.

- Open a game
- For German:
  - Search `Party-Schaden` unicode string.
- For English:
  - Search `Party Damage` unicode string.
- Look before that address, there should be some `20 00 00 00`. The first of those is the address. (it should be the found address -14).
- Note the address (e.g. `$05A14A8C`).
- Search for the found address (hex, value type: 4 bytes).
- Note the non-green address (e.g. `$059990E4`).
- Search for the found address (hex, value type: 4 bytes).
- The found address is the `PatchStringAddressTable`.

#### `GameMemoryAddressTable.ExpansionStringIndexerTable`

- See `GameMemoryAddressTable.ExpansionStringAddressTable`.
- That address + 14.

#### `GameMemoryAddressTable.ExpansionStringAddressTable`

- Open a game.
- For German or English:
  - Search `Trang` unicode string.
- There are many addresses. The one we are looking for is at the beginning of a block and before it is a block of ????????
- Note the address (e.g. `$0599CE8C`).
- Search for the found address (hex, value type: 4 bytes)
- Note the non-green address (e.g. `$05A09074`).
- Search for the found address (hex, value type: 4 bytes)
- The found address is the `StringAddressTable`.



