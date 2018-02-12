StarQuest now uses a hp system instead of a blast protection system. This allows for ship fights that aren't decided by who gets shot first. In the old system it was all about dodging, and while dodging can still be done it is no longer such an essential part of the game the depends heavily on how good your internet is. This means that fights will last much longer and even the winner will likely suffer a bit of damage to their ship.

Each block is assigned a hp value. This value determines how good it is as armor for a ship. On the flip side, better armor also weighs more. This means that while a ship with a lot of armor would be tougher, it would also be much heavier and therefore slower. 

You can find a spreadsheet with all of the hps and weights here: https://goo.gl/Ej36fL

On a ship block hp works a bit differently. To promote better looking ships along with making it so you don't have to cover your ship in armor, all block hp is added together into an armor pool similar to shields. However, the health of the armor determines how many shot get through and attack blocks as normal. If the armor health percent is at 70%, 30% of the shots get through.

The max speed is calculated from both the number of thrusters and the total weight of all of the blocks on a ship in the formula below:

speed = 26 - ((total weight + 5000) / (800 * (speed thrusters) + 500 * (thrusters + 1) + 200 * (acceleration thrusters)))

The acceleration is calculated from both the number of thrusters and the total weight of all of the blocks on a ship in the formula below:

acceleration = (800 * (acceleration thrusters) + 500 * (thrusters + 1) + 200 * (speed thrusters)) / (total weight + 5000)

The shift flying speed is calculated by multiplying the acceleration by 40. For example, if you have an acceleration of .2, you go at 8 bps while shift flying.