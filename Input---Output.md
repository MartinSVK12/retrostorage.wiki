RetroStorage provides 4 blocks to interface with other inventories.

The machines below should work on any block with an inventory (any Block that extends IInventory).

## Importer
![importerui](https://user-images.githubusercontent.com/37455793/201993421-68df19fa-e6b6-4e90-ab4a-4cfcecf7df64.png)

Connect it to any supported block and it will import its contents into the network. Opening it will allow to define from which slot the importing will happen.

**Setting the Slot value to -1 will automatically import items from any slot!**

## Exporter
![exporterui](https://user-images.githubusercontent.com/37455793/201995258-be53d828-46d3-425a-9a54-3086d9b7641a.png)


Will export whitelisted items from the network into an inventory touching this block. Opening it allows you to set 9 items to the whitelist.

Like the Importer you can define a slot to where items will be exported.

**Will export any items if there aren't any in the whitelist. Setting the Slot value to -1 will export items to the first available slot.**

## Interface
An advanced exporter that allows you to define 9 items that will appear in a [Request Terminal](https://github.com/MartinSVK12/retrostorage/wiki/Terminals#request-terminal) connected to the network and that will be exported on demand to the connected inventory.

Can be used to automate smelting for example.

Learn more about Interfaces at the [Processing](https://github.com/MartinSVK12/retrostorage/wiki/Processing) page.