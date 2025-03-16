## Base Character Class
* name: String
* base_health: Int/Float
* base_attack: Int/Float
* special_attack: Int/Float (fruit attack, 0 if character has leopard fruit)
* defense: Int/Float
* speed: Int/Float
* fruit_ability: String (leopard, acid, or salt) 
* haki_points: Int (1 - 10)
* weapon: Weapon class (will take an enum of either sword, gun, or fists) 

## Player Character
* Derived from base character class

## Normal Enemy 1 
### (Marine in 1st fight of pirate intro)
* Derived from base character class

## Normal Enemy 2
### (Pirate in 1st fight of marine intro)
* Derived from base character class

## Final Boss 
### (logia user: while transformed is true, they can only be hurt if the player has haki points)
* Derived from base character class
* transformed: Int (determines if they are vulnerable at that time, starts at 100 at initial transformation, goes down 20 each successful hit)