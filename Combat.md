# General
* For this game, only the player character has a haki
* Once player character gets haki they have a finite amount of haki points
* Using special attack uses up haki points
* Defending against special attacks uses haki points
* How much haki points you have at the moment affects the damage you take/give

***

* Turn based combat
* player starts first 
* combat continues until either all enemies health is 0 or less, or players health is 0 or less
* create array of of characters called enemies, call startCombat(enemies) function in script code to run combat 
* (while playerHealth > 0 AND Any(enemy.health >= 0 for enemy in enemies)):
