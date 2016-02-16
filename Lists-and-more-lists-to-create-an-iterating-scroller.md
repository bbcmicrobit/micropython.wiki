This uses two lists to display some Minecraft blockId's followed by the block name. It does this by using two lists and it prints out the values of each lists after each loop/iteration through the list.

Code
```
import microbit



BlockIdsList = [0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19]



BlockNamesList = [

"Air",

"Stone",

"Grass",

"Dirt",

"Cobblestone",

"Wood Planks",

"Sapling",

"Bedrock",

"Water",

"Water Stationary",

"Lava flowing",

"Lava stationary",

"Sand",

"Gravel",

"Gold Ore",

"Iron Ore",

"Coal Ore",

"Wood",

"Leaves",]



Count = 0



while True:

    microbit.display.scroll(str(BlockIdsList[Count]))

    microbit.sleep(1000)

    microbit.display.scroll(str(BlockNamesList[Count]))

    Count = Count +1

    

    if Count == 19:

        Count = 0

    
```