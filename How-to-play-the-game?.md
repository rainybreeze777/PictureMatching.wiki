# Navigation and Dialogues
First step is to navigate the map and find enemies to battle in order to gain element essence and progress the story.
![Map](https://github.com/rainybreeze777/PictureMatching/blob/master/GitHubPages/map.jpg)
The buttons on the screen take player to places, and bottom right button takes player to Smeltery and Status screens. In scenes there are NPCs available for interaction on the right. Click on a NPC to talk to them, and possibly trigger combats. Click on the dialogue panel in order to continue talking.
![Dialogue](https://github.com/rainybreeze777/PictureMatching/blob/master/GitHubPages/dialogue.jpg)

# Smeltery and Status
The smeltery and status tab provides the player's status information, including health and damage player deals in battle, as well as Element Essence the player has collected so far. These information are available in the panel at the right. 
![Smeltery](https://github.com/rainybreeze777/PictureMatching/blob/master/GitHubPages/smeltery.jpg)
The text on the right from top to bottom translated in English is:
+ Health
+ Damage
+ Metal Essence
+ Wood Essence
+ Water Essence
+ Fire Essence
+ Earth Essence  

The elements are also present on the panel in the middle of the screen. The player can put a number of essence of each element in, and click "Smelt" button in the center in order to produce _Xian_ weapons. The player must put minimum of 1 Essence for each element in order to produce anything. The ratio and number of Essence player commits will influence the element and tier of the _Xian_ weapon produced.  

Clicking on the tab located top left will switch to equipment screen.
![Equipment](https://github.com/rainybreeze777/PictureMatching/blob/master/GitHubPages/equipment.jpg)
Player can check up to maximum 3 weapons and click the "Confirm" button in order to equip _Xian_ weapons. These weapons will grant the player different abilities that can be used in battle.

# Battle
In PictureMatching, battles are composed of two stages: **Cancellation** Stage and **Resolution** stage. The two stages will be explained by section.
### Cancellation Stage
![Cancellation](https://github.com/rainybreeze777/PictureMatching/blob/master/GitHubPages/cancellation.jpg)
  1. This is the main cancellation area. The player is presented with 5 different element tiles: Metal(Purple), Wood(Green), Water(Blue), Fire(Red), Earth(Brown). The player must find two matching element tiles, and cancel them. Cancelling tiles are only restricted to the two tiles that have a "path" connecting both tiles and no tiles lies on the path. The path can either be straight(i.e. two tiles lie on the same row/column), has one corner(turns left or right once), or two corners(make two turns in either direction). Any other ways of connecting the two tiles are considered invalid thus cannot be cancelled. When successfully cancelling two tiles, the player will gain one element of the cancelled tile, which will be consumed when the player uses skills granted by _Xian_ weapons.
  2. This tile shows the current element that the enemy has cancelled, which will appear in resolution stage.
  3. This panel shows the number of elements available for skill consumption. from top to bottom reads Metal, Wood, Water, Fire, Earth.
  4. These two tiles shows the suggestions provided by the game to cancel. By cancelling suggested elements, the player will be able to deal damage to the enemy at this particular cancellation during Resolution stage.
  5. This shows a list of skills the player is able to trigger. At bottom right is a button the player can use to finish Cancellation stage and enters Resolution stage.  
 
### Resolution Stage
![Resolution](https://github.com/rainybreeze777/PictureMatching/blob/master/GitHubPages/battle_resolution.jpg)
Resolution is the actual damage dealing stage. This stage will present the player with the sequence of elements that player has cancelled in the previous stage, as well as the sequence that enemy has cancelled. At every element, a comparison will be made(called one Exchange), and the outcome of this exchange will be determined. The outcome rule is similar to Rock, Paper and Scissors game:  
* Metal beats Wood and Water, but beaten by Fire and Earth
* Wood beats Earth and Water, but beaten by Fire and Metal
* Water beats Fire and Metal, but beaten by Earth and Wood
* Fire beats Wood and Metal, but beaten by Water and Earth
* Earth beats Water and Fire, but beaten by Metal and Wood  

When the player wins one exchange, damage will be dealt to the enemy, and _vice versa_. In case of a tie, no damage will be done to both player and enemy.  
Similarly, the player can use skills from _Xian_ weapons to change the course of battle.
  1. Enemy's remaining health
  2. Enemy's cancellation sequence
  3. The winner element
  4. Player's cancellation sequence
  5. Player's remaining health.  

### End Battle
After winning the battle, the player will gain element essence, which can be used to craft additional _Xian_ weapons, as well as progress through the story line. As more and more weapons are crafted, the player will be come stronger, and capable of defeating tougher foes.