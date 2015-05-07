# Description of our game:
Welcome to our game Perkele! In Perkele you play as an unfornunate hero who had a run-in with the Finnish Devil, who took all your loot and left you (almost) naked with only a smelly stick to defend yourself. Now it is up to you to battle through the horde of dwarfs and elves(Perkele's allied), take their loot and take the fight to Perkele himself, to extract revenge for your missing loot!

##What our game took and didn't take from the original
###What we implemented: 
* Scaling Loot with different stats 
* Scaling enemies 
* Boss 
* Equipment


###What we did not implement:  
* Classes 
* Save game
* Quests
* Skills 
* Different areas
* Inventory

##What we added that was not in the original Game:
Enemies can pick up loot, you can destroy loot, wave format.

##The Goal/Win condition
The goal is to keep fighting through waves upon waves of enemies. Each 10th wave there will be a Boss(Perkele), that is an extremly strong enemy with special abilities. There is no limit waves, so you will be able to continue(getting better loot, killing more enemies) until you get killed.

##The Lose Condition
Enemies damages you all depending on their level, their weapon and your armor. When you health pool reaches zero, you will die and the game ends. At the end screen you will be informed at which you died.

##How to play/controls

Your movement is due to the form of the map, two dimensional. You control your characters movement with 'W'(Up)  'A'(Left)   'S'(Down)    'D'(Right)

You have two kind of attacks, melee(displayed with a Sword) and ranged(displayed with a Bow). The attack is initialised by pressing the LEFT MOUSE BUTTON. You can swap between melee and ranged attack by pressing 'Q'.
The ranged attack will fire a missle in the direction of the mouse position, which damage any enemy that it collides with. The melee attack will damage any target if they are within range and THE MOUSE HOVER over the target.

When enemies dies, there is a chance for them to drop an item(melee weapon, ranged weapon or armor). By holding LEFT-SHIFT down, you can see the level and the name of all items on the screen. When the mouse hover over items while LEFT-SHIFT is pressed down, details about the item(Damage, attack speed, armor etc.) will be displayed.

By pressing LEFT-MOUSEBUTTON, while LEFT-SHIFT is down and you are within melee range, your character will pick the item up, replacing the new item with the currently equiped one. The older item will be placed on the ground.

However, you are not the only one who can use loot. If an enemy collides with an item, that is better than their current one, they will pick it up and thereby become more dangerous. 
Melee enemies will only pick up melee weapons and armor, while ranged enemies only will pick ranged weapon and armor.

To counter this effect, you have the possibility of destroying items when they are on the ground. By hover the mouse over items WITHOUT PRESSING LEFT-SHIFT, and pressing LEFT-MOUSEBUTTON, you attack the item. All items require two attacks before they are destroyed, no matter the level.
 
###Overview of Controls:
Movement: WASD

Attacking: LEFT-MOUSEBUTTON

Swapping between melee and ranged attacks: Q

View loot names: LEFT-SHIFT

View loot details: LEFT-SHIFT+HOVER MOUSE OVER.

Pick up Loot: LEFT_SHIFT+HOVER MOUSE OVER+LEFT MOUSE BUTTON
