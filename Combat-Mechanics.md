## Dice rolls
All dice rolls are open-ended. If the highest value on the dice is rolled the value is reduced by 1 and the dice rolled again, summing the total.

Characters have 2 combat related stats:
attack
Higher values make it easier to hit enemies.
defence
Higher values make it easier to avoid being hit.


## Combat calculations

### Check to see if the attack hits the target

The attack hits if (attacker's attack value + 1d6) > (target's defence value + 1d6)

### Determine which body part was hit.

Each body part has a different chance of being hit. For humanoid characters these stats are:

Head: 12%
neck: 3%
Chest: 30%
arm: 10%
hand: 5%
finger: 1%
leg: 5%
foot: 2.5%

The body part is chosen at random with the probability weighted according to the above stats.


### Check armour penetration

If the body part hit has armour equipped, we check if the attack penetrates the armour.

Armour has 3 stats which affect combat: protection, current durability and max durability.

The weapon used in the attack has an armour penetration roll value.


The calculation to check if the attack penetrates the armour is:

armour penetration roll > armour protection value * (armour durability / max armour durability)

The protection value of the armour is reduced as the armour's durability is reduced, such that at full durability the armour provides the full protection value. As the armour takes damage the protection is provides is reduced until 0 protection is provided at 0 durability.

### Damage roll

The weapon used in the attack has a damage roll value.

If the armour penetration roll succeeded, the health of the body part hit is reduced by this amount.
If the armour penetration roll failed, the durability of the armour is reduced by this amount.


##  Example stats:

Player character:
attack: 15
defence: 15

Goblin:
attack: 12
defence: 14

Skeleton:
attack: 15
defence: 13

Dagger
Attack roll: 2d4
Armour penetration roll: 1d6

Short Short
Attack roll: 2d8
Armour penetration roll: 1d8

Leather chest
Protection: 4
Durability: 40

Iron Helmet
Protection: 6
Durability: 50




