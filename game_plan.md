# Game Plan

This document tracks the major actions and development plan for the game.

## Phase 1: Core Mechanical Design

### Design Iteration 1
- Established game name: Vens.
- Clarified battle command system: Players set a general stance (Aggressive, Defensive, Evasive, Normal) and can also issue specific attack commands.
- Began brainstorming for the "tribal" aesthetic.

### Design Iteration 2
- Established a multi-regional world aesthetic, incorporating Mesoamerican, Polynesian, and Nordic/Shamanistic cultural themes.
- Defined type effectiveness calculation as multiplicative.
- Detailed friendship mechanics for both player-Ven and Ven-Ven interactions.

### Design Iteration 3
- Finalized the numerical scale (0-100) and specific percentage-based effects for player-Ven friendship.
- Defined the five-state temperature system (Very Cold, Cold, Neutral, Hot, Very Hot) and its impact on the player.

### Design Iteration 4
- Detailed Ven-to-Ven friendship mechanics: 0-100 scale, average calculation for allied Vens, and tiered stat boosts/reductions.
- Defined consequences for passing out from temperature exposure: wake up at the last visited village with no item loss.
- Decided to focus on defining Element types and their interactions before Creature types.

### Design Iteration 5
- Finalized the list of 9 core Element types: Fire, Water, Lightning, Ground, Spore, Crystal, Ice, Spirit, and Shadow.

### Design Iteration 6
- Approved the Element interaction chart.
- Finalized the list of 8 Creature types: Bird, Insect, Aquatic, Lizard, Mammal, Fungal, Amorphous, and Construct.

### Design Iteration 7
- Confirmed that there are no other game-over states; running out of usable Vens results in a standard battle loss.

### Design Iteration 8
- Approved the Creature Type interaction chart.
- Finalized the 5 core Ven stats: HP, Attack Power, Defense, Speed, and Evasion.

### Design Iteration 9
- Defined Speed as movement speed and Evasion as a reduction to enemy accuracy.
- Clarified the player character has no stats and progression is Ven-focused.
- Confirmed quest structure will include both simple and complex, branching storylines.
- Established a base 0.8s command delay, modified by friendship.
- Created `balance.cfg` for tunable game values.

### Design Iteration 10
- Detailed the Attack Point (AP) system for learning and upgrading Ven attacks.
- Clarified damage calculation: passive bonus from Creature Type, active bonus from attack's Element Type.
- Defined four status effects: Poison, Slow, Stun, and Shock.
- Categorized player inventory items (Catching, Healing, Curing, Clothing, Utility, Key, Combat Debuff).

### Design Iteration 11
- Detailed the Sustenance system, including food sources, cooking, and penalties for hunger and tiredness.
- Detailed the Ven catching and storage system, including party limits, inventory overflow, and shared village storage.

### Design Iteration 12
- Defined the high-level concept for the Shared Parent Class for all world entities.
- Established sources of currency (silver): winning battles, selling items, quests, and mining.

### Design Iteration 13
- Defined the player inventory as a simple slot-based system starting with 10 slots, with upgrade potential.
- Clarified that some items (e.g., food, clay balls) stack, while others (e.g., Ven statues) do not.

### Design Iteration 14
- Solidified that the origin of Vens will be kept intentionally mysterious.
- Established a guiding principle to ensure respectful portrayal of cultural inspirations.

### Design Iteration 15
- Clarified that the friendship-based percentage modifiers for "cooldowns and action timers" also apply to the command delay.
- Refined the Ven-Ven friendship calculation: each Ven's stat adjustment is based on its individual average friendship with other active allies.
- Specified that clothing provides a discrete "protection level" (e.g., 'Cold', 'Hot') rather than a numerical rating.

### Design Iteration 16
- Clarified that the AP cost for upgrading attacks follows the same increasing cost progression as purchasing new attacks.

### Design Iteration 17
- Set the depletion rate for both hunger and tiredness to be approximately 60 minutes of real time from full to empty.
- Expanded the use of silver to include purchasing items like food, combat items, key items, and even Vens in some locations.

### Design Iteration 18
- Established the central conflict: The awakening of ancient and powerful Titan Vens.
- Defined that silver awarded from battles will be based on difficulty, scaling with the level of defeated Vens.

### Design Iteration 19
- Defined the mechanics for gaining Ven-Ven friendship: passively in the party, with increased rates for traveling or battling together, subject to party size limits.
- Considered and rejected the idea of environmental/regional buffs/debuffs for Ven types due to complexity concerns.

### Design Iteration 20
- Proposed and added the 'Aether Sphere' to `ball_idea.md` to provide coverage for ethereal Ven types (Spirit, Shadow, Amorphous).

### Design Iteration 21
- Clarified Ven-Ven friendship stat adjustments: boosts are based on friendship at the start of battle, separate from in-combat friendship gain/loss.
- Added Ven-based temperature protection mechanic: Fire-type Vens provide 'Cold' protection, Ice-type Vens provide 'Hot' protection (non-stacking).

## Phase 2: Technical & World Design

### Design Iteration 22
- Defined how the player can upgrade their inventory: by purchasing bag upgrades in major cities.

### Design Iteration 23
- Clarified that attacks can have minimum level requirements to be purchasable.
- Confirmed that there will only be four status effects.
- Confirmed that clothing will only provide temperature protection.

### Design Iteration 24
- Added specific antagonists to the story: a Shaman seeking to destroy cities and Warlords seeking to use Titans as weapons.
- Clarified the end-game goals: stopping the antagonists and completing the Ven Compendium.

### Design Iteration 25
- Solidified three distinct, conflicting Ven creation myths for the major world cultures.
- Confirmed technical details for Ven AI: Behavior Trees for logic and A* for pathfinding.
- Added a bounded battle area mechanic to prevent combatants from fleeing.
- Defined the world structure as tile-based but with free, non-grid-locked movement.
- Decided that environmental temperature will be a map-level property.

## Future Decisions


