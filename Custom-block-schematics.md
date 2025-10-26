# Custom Block Schematics

Cannons allows since version 3.5.0 to make schematics with custom blocks, however there are some limitations and you need to create them in a specific way.

While WorldEdit schematics are still supported, they can't handle custom blocks, and never will, so you need to use our own schematic commands:

- `/cannons schematic tool` : Will give you the wand to select stuff
- `/cannons schematic save <extensionlessName>` : Will save the schematic as `<extensionlessName>.vschem` in the design directory


## Supported custom blocks

- [Slimefun](https://github.com/Slimefun/Slimefun4)

- [ItemAdder](https://polymart.org/product/1851/itemsadder)

- [Nexo](https://polymart.org/product/6901/nexo) : Only blocks are supported and will be supported, furniture won't work

## Planned to support

- [Pylon](https://github.com/pylonmc/)