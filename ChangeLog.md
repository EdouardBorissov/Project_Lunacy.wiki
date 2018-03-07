Iteration 1
-Got the camera and basic player movement working.
-Basic sword swings can destroy enemy object but have no enemy ai.
-Need to find out how to animate things better.


Iteration 2
-Basic animations using the Unity animator have been implemented.
-Very rough enemy AI has been implemented, although currently attacking the player seems to not work.
-Sword collisions do not parry like they are supposed to, need to look into parrying alternatives.

Iteration 3
-Animation overhaul using multiple attacks based on how high the players mouse is. There is now an upper, middle, and lower attack, with the hopes of making future enemies invincible or resilient in some of those areas, forcing the player to learn enemy sweet spots.
-Player UI works now, showing stamina and health, even though stamina doesn't really do much at the current moment.

Iteration 4
-Animation overhaul using multiple idle stances to show which attack the player is about to do instead of a UI element. ---Attacks now flow from that idle animation.
-Dodge is now implemented, although the animation and execution is a little rough.
-Both dodge and attacks expend and require stamina, stamina regeneration has been increased from 1 to 5 per second to improve the flow of game.
-Code has been significantly cleaned up, improving function and readability.