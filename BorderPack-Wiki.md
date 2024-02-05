# Welcome to the BorderPack Wiki!
In order to change the barrier offset parameters, you need to go to the root folder of the datapack and follow this path `data\minecraft\functions\border`

There will be two files here `border_create.mcfunction` and `border.mcfunction`

***

* In the file `border_create.mcfunction` you will see this code:
```
scoreboard objectives add border dummy
worldborder center 0 0
worldborder set 1000
```
Change parameter `1000` to set the initial size of the barrier. For example, if you set the value to `5000`, then the size of the barrier will be 2500 blocks in each direction.

***

* In the file `border.mcfunction` you will see this code:
```
scoreboard players add ticks border 1
execute if score ticks border matches 216000.. run worldborder add 50 60
execute if score ticks border matches 216000.. run scoreboard players reset ticks border
execute if score ticks border matches 215999.. run title @a actionbar {"text":"Barrier increased by 25 blocks","color":"red"}
execute if score ticks border matches 215999.. run playsound minecraft:entity.player.levelup player @a ~ ~ ~ 100 1
```
Change the values `216000` and `215999` to set the amount of time between the increase of the barrier. For example, you need to set the interval to 5 hours, for this we multiply `5*60*60*20=360000`, insert the resulting number instead of `216000`, and instead of `215999`, insert the resulting number only 1 point less. As a result we get `360000` and `359999`

Change the parameter `50` and `60` in the second line in order to set the number of blocks by which the barrier will increase and the time (in seconds) for which it will pass this path, respectively. For example, I will set the value to `400` instead of `50` and `30` instead of `60`, then the barrier will increase by 200 blocks in each direction, passing this path in 30 seconds.

Also, in the fourth line, you can set the text and its color to alert you when the barrier increases:

`{"text":"your text","color":"your color"}`

***

After you set your custom settings, input the command `/reload`