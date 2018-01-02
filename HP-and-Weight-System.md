StarQuest now uses a hp system instead of a blast protection system. This allows for ship fights that aren't decided by who gets shot first. In the old system it was all about dodging, and while dodging can still be done it is no longer such an essential part of the game the depends heavily on how good your internet is. This means that fights will last much longer and even the winner will likely suffer a bit of damage to their ship.

Each block is assigned a hp value. This value determines how good it is as armor for a ship. On the flip side, better armor also weighs more. This means that while a ship with a lot of armor would be tougher, it would also be much heavier and therefore slower. 

You can find a spreadsheet with all of the hps and weights here: https://docs.google.com/spreadsheets/d/1TVoQJNEJDg_IemLu_Ob9IsdLiKhJJvDYBhhXdwmjW0w/edit#gid=0

On a ship block hp works a bit differently. To promote better looking ships along with making it so you don't have to cover your ship in armor, all block hp is averaged on a ship and distributed between the blocks. For example, if 9 blocks on a ship have a hp of 1 and 1 block on the ship has a hp of 11, then while the ship is being flown each block will act like it has 2 hp because (9 * 1) + (1 * 11) = 20 and 20 / (9 + 1) = 2. This means that armor placed anywhere on a ship will increase the toughness of the entire ship.

The speed is calculated from both the number of thrusters and the total weight of all of the blocks on a ship in the formula below:

speed = 15 - ((total weight + 1000) / (750 * (thrusters + 1)))

Here we have provided a tool to do this calculation for you:
<fieldset>
  <legend>Input</legend>
  <p>
    <label>Total Weight</label>
    <input type = "text" id = "totalWeight" value = "" />
  </p>
</fieldset>

<script>

</script>