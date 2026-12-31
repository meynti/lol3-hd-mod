# Bugs found and fixed

We collected old player reports about Lands of Lore III (version 1.07a) and checked each one. Only what we confirmed in the game is listed as fixed. **Warning: this list contains spoilers.**

## Fixed: quest bugs

| Report | Result |
|---|---|
| Sioned (Talamari quest) cannot be completed | The game never recorded the rescue. Dawn now recognises it, also in old savegames. |
| The blue gem can no longer be obtained | Searching a different nest first locked the right one. This no longer happens. |
| Clerics' guild: the five herbs cannot be handed in | After the third closed portal the game replaced Boris with a character who does not take the quest. Boris now stays while the quest is active. |
| The innkeeper of the Blue Deer Inn no longer accepts the rent | If the rent was unpaid when a portal was closed, the conversation got stuck. He now accepts the gold again. |
| Volcano world: the lift goes up without the player | Jumping off the lift as it started left you stranded at the bottom. The platform now comes back after about two seconds. We do not know whether the old reports describe exactly this case. |
| Victoria's shop stays closed | If you had not entered the shop between the second and the third portal, its shutters stayed closed afterwards. They now open once Victoria is back. |

The fixes do not change any game files. To switch them off, set `BugFixes=0` under `[Game]` in `LoL3HD.ini`.

## Fixed: crashes and graphics errors

- Several crashes when changing areas and when returning to an area already visited
- A widescreen crash with coloured boxes in the toolbar
- Dark squares with hard edges under creatures
- A crash when pointing at certain signs
- Fine gaps between walls
- Lamps flickered so strongly that whole rooms were flashing, for example in the sewers
- Vines, trees and fences were cut off vertically in some places
- Green streaks and holes flashed up in waterfalls
- Some textures were shifted or had blue holes, depending on which way you had come
- Doors had a gap you could see through, horizontal wall joints showed blue streaks
- Walls changed their look and stained glass its colour while walking
- New lighting on houses and doors suddenly switched on as you came closer
- The window with the latest conversations (right click on the spell book) was torn apart in widescreen and did not open in the English version
- Pillars that move up and down had a visible gap that moved along with them
- Lava walls flickered, and an edge was visible in the sky
- A blue box and white streaks were visible next to portals and glowing effects
- In widescreen a black vertical line sometimes appeared in the right part of the picture
- Pieces of hedge floated above a gate, and a wrong picture appeared in a niche

## Not a bug

| Report | Result |
|---|---|
| Leina gives no reward | Not a bug: she needs the letter of pardon. It lies with the three orcs in the forest. |
| Completed quests stay in the journal | Intended: they are crossed out. |
| The game asks for the CD in the forest | This only happens when a game file cannot be read. |
| A gate in the yard of Gladstone Keep never opens | Behind it is only an empty nook with no exit, probably cut content. You miss nothing, so it is unchanged. |

## Open or not changed

| Report | Result |
|---|---|
| Getting stuck at a wall in Draracle's cave | Unsolved: the exact spot is not known, and a search of the map found nothing conclusive. |
| A rare crash | Unsolved: it only occurred in our test setup, the cause is not known. |
| Rix's staff disappears | Could not be reproduced: it stayed when carried, swapped, taken to another area or after reloading. Only an extra entry in the ranged weapon slot disappears when you take it off. |
| Rhynn does not recognise the player | Only a cosmetic flaw in the dialogue, not changed. |
| Scavenger Eyes cannot be thrown | The text promises it, but the original program lacks the function. Not changed. |
| The perfumed scarf cannot be found | It is not placed on any map, probably cut content. Not changed. |
| The English game shows “Not enough available video RAM” while loading | Harmless: the message comes from the original program and has nothing to do with your graphics card. The game continues to load normally. Not changed. |
| Savegames from the German edition in the English game | The original game cannot load them. Trying to do so can crash the game. Please only use savegames from the same language. |
