
# Flow Proposal

## Game Style

* The winner is the last player left. At the beginning of the game, players start with a random assortment of items (clothes and food) and pick one numbered location from a graph. 

* The game is set to have players submit their action to the bot on intervals. For example, every hour during work hours or once a day at noon. Actions include: Attack, scavenge, run. Actions are described below.

## Actions

### Attack

* A player can attack any number of players in their location. Each player after the first reduces accuracy of the attack.
* Accuracy = random number between min accuracy and min accuracy + variance / 100 (Banana may be 20 minimum with a 50 variance so 20-70 accuracy)
* Attack Damage = Base Damage * accuracy
* Return Attack Damage = ((Base - Attack) * accuracy (this is them throwing the food you threw back))/2
	* There's only one return attack. The original attacker doesnt get to re-return attack
* Damage delt to the opposing player = Attack Damage * (1 - Protection) (Value from worn clothes)
* Damage delt to clothes = Attack Damage * Protection
* After an attack, all items used are randomly redistributed.

```
Combat example:
I throw jello at Brock (he deserves it)

Jello:
10 damage
10 min accuracy
70 variance

Attack damage = 10 * (0.80) = 8

Brock is wearing a Sweatshirt

Sweatshirt:
Protection: 20%
Health: 10

Brock takes 8 * .80 = 6 damage
Brock's Sweatshirt takes 8 * .20 = 2 damage
```
### Support Attack
* Choose a player in your room to support, a target in your room, and a food in your inventory. If the selected player attacks the target, add your minimum accuracy to their accuracy. Selected food is always lost even if the attack doesn't happen


### Scavenge Action
* This is done to find more food in the part of the cafeteria you are in.
* This action will give you a random number of items from the pool of items in each location.
	* Whenever an item is spent, it is returned to a random active location
	* It's possible to not find anything

### Run
* This is the action used to change to a connected location.
*  When running, attacks against you have an increased accuracy (+20%)?

## Gameplay Notes
* Players are defeated when they reach 0 health.
* When an attack defeats a player, their items are added to the room pool
* After a certain number of rounds, a number of locations become in danger. If a player does not leave this location the lunch ladies will catch them and send them to detention (player loses).
	* The location(s) chosen are random but will never cause the graph to break into two. Eventually there will be one location left for players to battle to the last in. 
	* When a location is removed, the items from its pool are redistributed.
	* Players can only have 1 piece of clothing on at a time.
	* When a piece of clothing is picked up it is equipped. When it is destroyed (has taken its health in damage) the player can pick another piece of clothing to equip. When scavenging, a player can change their equip piece of clothing.
	
