RetroStorage provides 3 blocks to interface with other inventories.
Currently supports only vanilla chests and furnaces.

## Importer
Connect it to a chest or furnace and it will import any items from them into the network. (For furnaces, the importer only collects from the output slot)

## Exporter
Will export whitelisted items from the network into an inventory touching this block. Opening it allows you to set 9 items to the whitelist.

Will export any items if there aren't any in the whitelist.

## Interface
An advanced exporter that allows you to define 9 items that will appear in a [Request Terminal](https://github.com/MartinSVK12/retrostorage/wiki/Terminals#request-terminal) connected to the network and that will be exported on demand to the connected inventory.

Can be used to automate smelting for example.