Allows you to **manipulate redstone signal** according to a set **condition**.

![emitter](https://user-images.githubusercontent.com/37455793/209699406-ee616fb5-5c25-476d-bae0-6911b1e92759.png)

The Emitter has **5** comparison modes: **[=] EQUAL, [!=] NOT EQUAL, [>] MORE, [<] LESS, [>=] MORE OR EQUAL, [<=] LESS OR EQUAL**

The item on the left is what will be checked for in the network.

The number on the right controls how much of a specified item should be in the network for the Emitter to activate.

The **[M]** button controls whether item metadata will be considered. **[!M]** means metadata will be ignored.

***

Provided that the item is found in the network and the set condition is true, the Emitter will emit a constant redstone signal of strength 15!

***
Connecting an Emitter to an Assembler **allows you to auto-stock craftable items.**

It reveals an option for setting the slot of the assembler and therefore the recipe that will be used for stockpiling.

![image](https://user-images.githubusercontent.com/37455793/212987769-b6e25e49-f1a0-44c2-a4e7-d76cf399d584.png)

An active, properly configured Emitter will send a crafting request to the network every 5 seconds until the configured condition is no longer true.

***
_The Emitter only works when connected to a valid & powered network._
