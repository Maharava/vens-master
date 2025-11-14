# Game Features

This document details the core features and mechanics of the game.

## Core Gameplay
- Ven-catching style game.
- Player explores the world, battles, and catches Vens.
- **Quests:** The game features a mix of simple side quests (e.g., "fetch X," "defeat Y") and complex, branching main storylines.
- **Catching Vens:**
    - **The Magical Process:** Capturing a Ven is a magical process. When a "magical clay ball" successfully catches a Ven, it magically transforms the creature into a small, portable statue. This statue is then added to the player's team.
    - **Party and Bag:** The player has an active party (like a belt) that can hold up to 4 Ven statues. These are the Vens available for battle. If a Ven is caught when the party is full, its statue is sent to the player's bag (inventory).
    - **Follower Vens:** Vens in the active party can be released from their statue form to follow the player around in the world, exploring alongside them.
    - **Catch Chance:** The chance of a successful capture is determined by a few factors. While not required, weakening a Ven in battle first will improve the catch rate. The type of "magical clay ball" used also plays a significant role, with some being more effective than others. Finally, each Ven species has a base capture chance, making rarer or more powerful Vens inherently harder to catch. Status effects and friendship levels do not affect the catch rate.
    - **Inventory System:** The player has a simple slot-based inventory (bag), starting with 10 slots. This can be upgraded over time by purchasing bag upgrades in major cities, with 1-2 available for purchase in each. Some items (like food or catching items) can stack within a single slot, while others (like Ven statues) each occupy their own slot. The limited size makes inventory management a meaningful choice.
    - **Swapping:** Players can swap Vens between their active party and their bag inventory at any time outside of combat.
    - **Village Storage:** Vens can be deposited into a long-term storage system at any village. This system works via a magical network that links the storage boxes, allowing for instant transfer of Ven statues between any two points on the network. As a single-player game, this storage system is managed within the player's save file.
    - **Catching Failure:** A catch will automatically fail if the player's party and bag inventory are both full.
- Exploration mechanics.

## Battle System
- Battles are cooldown-based.
- Vens move independently in the world during battle (similar to Palworld).
- Player can give directions to their Ven during battle. This is a two-part system:
    - **Stances:** The player can set a general stance for their Ven.
        - **Aggressive:** Ven will actively chase the foe and use basic attacks automatically.
        - **Defensive:** Ven deals 25% less damage but also takes 25% less damage.
        - **Evasive:** The Ven receives a 15% additive boost to its Evasion stat and a 10% boost to its movement speed, but deals 20% less damage. It will actively try to stay out of melee range of enemy Vens and will not use melee-range attacks.
        - **Normal:** Default balanced stance.
    - **Direct Commands:** The player can order the Ven to use a specific attack on a target.
    - **Loss Condition:** If the player has no usable Vens left during a battle, it is considered a loss, and they will respawn at the last visited village.

### Technical Implementation
- **AI Logic:** Ven AI is managed by a **Behavior Tree**, which prioritizes direct player commands before falling back to the logic dictated by its current stance. This allows for complex and predictable behaviors.
- **AI Pathfinding:** Vens navigate the battle area using the **A\* (A-star) pathfinding algorithm**, allowing them to efficiently move around obstacles to reach their target.
- **Bounded Battle Area:** When a battle begins, a temporary, invisible boundary is created around the combatants. This ensures that Vens cannot run away indefinitely, keeping the action focused.

- **Friendship System:** Friendship is tracked in two ways: between the player and their Vens, and between the Vens themselves.
    - **Gaining and Losing Friendship:** Player-Ven friendship is gained through positive interactions, such as winning battles together, using helpful items on them, feeding them, and even having them travel alongside the player while exploring or resting at a campfire. The more time a Ven spends with the player outside of its statue, the more their friendship will grow. However, this growth is impacted by how many Vens are active at once:
        - **One Ven:** Full friendship gain.
        - **Two Vens:** Friendship gain is split, resulting in one-third of the normal rate for each.
        - **Three Vens:** No friendship is gained or lost.
        - **Four Vens:** A penalty is incurred, slightly reducing friendship over time.

    Friendship is not lost from fainting in battle or from player choices in quests, as Vens have a more animalistic and less opinionated nature.
    - **Player-Ven Friendship:** Affects Ven performance and obedience, measured on a scale of 0 to 100.
        - There is a base **0.8 second delay** between a player issuing a command and the Ven reacting. This delay is considered an "action timer" and is reduced by high friendship and increased by low friendship according to the percentages below.
        - **Bonuses (50-100):** At 50, Vens receive a 5% reduction to cooldowns and action timers (including the command delay). This bonus increases by 5% for every 10 points, capping at a 30% reduction at 100 friendship.
        - **Neutral (31-49):** No bonuses or penalties.
        - **Penalties (0-30):** At 30, Vens receive a 10% increase to cooldowns and action timers. This penalty increases by 10% for every 10 points lower, capping at a 40% increase at 0 friendship.
    - **Ven-Ven Friendship:** Affects how Vens work together in battles where multiple are deployed, measured on a scale of 0 to 100.
        - **Gaining Ven-Ven Friendship:** Friendship between Vens is gained passively over time simply by being in the same party. The rate of gain is increased when Vens travel together outside of their statues or fight alongside each other in battle. This friendship gain is subject to the same party size rules as Player-Ven friendship; no friendship is gained if three Vens are active, and it is reduced if four are active.
        - **Calculation:** The stat adjustment for each Ven is calculated individually. For a given Ven, the game takes the average of its friendship scores with all other allied Vens currently on the field. That average score then determines the bonus or penalty that Ven receives. For example, Ven 1's adjustment is based on the average of its friendship with Ven 2 and Ven 3. It is important to note that these stat adjustments are calculated at the start of a battle based on the Vens' friendship levels at that moment. They are separate from the friendship *gain or loss* that occurs over time, meaning the stat boosts/penalties will still apply even when three Vens are active (a state where friendship values themselves do not change).
        - **Bonuses (50-100 average):** At an average of 50, allied Vens receive a 5% stat boost. This bonus increases by 5% for every 10 points, capping at a 25% stat boost at 100 average friendship.
        - **Neutral (31-49 average):** No bonuses or penalties.
        - **Penalties (0-30 average):** At an average of 30, allied Vens receive a 5% stat reduction. This penalty increases by 5% for every 10 points lower, capping at a 20% stat reduction at 0 average friendship.
        - **Solo Ven:** A Ven fighting alone receives no stat adjustments from Ven-to-Ven friendship.
        - **Friendship Cues:** The player can gauge the friendship level between their Vens outside of combat through various cues.
            - **Idle Animations:** Vens with high friendship will interact playfully when idle (e.g., nuzzling, chasing), while those with low friendship will keep their distance or act aggressively.
            - **Sound Design:** Friendly Vens will emit happy sounds when near each other, while unfriendly ones will make disgruntled noises.
            - **Player Character:** The player character may have contextual thoughts or comments about how well their Vens are getting along.

## Attack System

### Learning & Progression
Vens learn and improve attacks through a flexible system based on Attack Points (AP). Vens can reach a maximum level of 50.
- **Earning AP:** Vens gain a set number of AP each time they level up. This gain is inversely proportional to their level, starting at 5 AP per level and decreasing to 1 AP per level at higher levels.
    - **Spending AP:** AP can be spent in the Ven's status screen to:
        - **Buy New Attacks:** Purchase new attacks from a predefined list unique to that Ven's species. Attacks may have a minimum level requirement to become available for purchase.
        - **Upgrade Existing Attacks:** Attacks can be upgraded through tiers (e.g., I, II, III). Upgrading an attack is functionally the same as buying a new, more powerful version of that attack.
        - **AP Cost:** The AP cost for both new attacks and upgrades increases with each purchase a Ven makes. The cost follows an exponential formula (e.g., `Cost = BaseCost * (Multiplier ^ NumAttacksPurchased)`), making early purchases cheaper than later ones. The exact values for `BaseCost` and `Multiplier` will be stored in `balance.cfg` to allow for easy testing and balancing.- **Pacing:** The system is designed so that it takes approximately 4-8 levels worth of AP to afford a new attack, encouraging strategic choices.
    - **Tutors:** Special trainer NPCs can teach a Ven a new move in exchange for silver (the in-game currency). This provides an alternative to spending AP.
### Attack Properties
Every attack is defined by the following properties:
- **Damage:** The base power of the attack. The final damage dealt will have a slight random variance, so it is not a fixed number.
- **Status Effect:** Any additional effect the attack may apply (e.g., Poison, Stun).
- **Element Type:** The elemental type of the attack, used for damage calculation.
- **Accuracy:** The base chance for the attack to hit.
- **Cooldown:** The time required before the attack can be used again.

### Status Effects
The game will feature four status effects. Moves that only adjust stats are not included; stat adjustments come from items.
- **Poison:** Target takes damage over time.
- **Slow:** Target's movement speed is reduced and their attack cooldowns are increased.
- **Stun:** Target is temporarily unable to move or act.
- **Shock:** Target takes damage whenever they attempt to move.

## Ven Stats & Progression
- **XP and Leveling:** Vens gain experience and level up, earning Attack Points (AP).
- **Attacks:** Vens have a set of attacks, each with a base Accuracy stat.
- **Core Stats:** Each Ven has five core attributes that determine its performance in battle.
    - **Health (HP):** The amount of damage a Ven can sustain before being knocked out.
    - **Attack Power:** Determines the base damage dealt by a Ven's attacks.
    - **Defense:** Reduces the amount of damage received from enemy attacks.
    - **Speed:** Directly affects the Ven's movement speed in the battle area.
    - **Evasion:** Reduces the accuracy of incoming attacks.
    - **Types:** Vens have two types, representing their dual nature of body and soul. Each has its own effectiveness chart.
        - **Creature Type (Body):** Represents a Ven's physical lineage and biological traits. (Types: Bird, Insect, Aquatic, Lizard, Mammal, Fungal, Amorphous, Construct).
        - **Element Type (Soul):** Represents a Ven's spiritual attunement and the magical energy they channel. (Types: Fire, Water, Lightning, Ground, Spore, Crystal, Ice, Spirit, Shadow).- **Type Effectiveness:** Damage calculation involves two separate multiplicative bonuses.
    - **Passive Creature Bonus:** The inherent matchup between two Vens' Creature Types provides a constant damage multiplier. For example, a Bird type will always deal bonus damage against an Insect type, regardless of the attack used.
    - **Active Element Bonus:** The Element Type of the attack used is compared against the defending Ven's Element Type to provide a second damage multiplier.
    - **Final Calculation:** The final damage multiplier is the product of the passive Creature bonus and the active Element bonus. The full damage calculation is as follows:
        1.  **Base Damage Calculation:** `Base Damage = (Attack's Damage) * (Attacker's Attack Power / Defender's Defense)`
        2.  **Final Damage:** `Final Damage = Base Damage * Creature Bonus * Element Bonus`
    - **Element Interaction Chart:**

| Attacking Type | Super Effective (x2) Against | Not Very Effective (x0.5) Against | Immune (x0) Against |
| :--- | :--- | :--- | :--- |
| **Fire** | Ice, Spore, Crystal | Water, Ground, Fire | |
| **Water** | Fire, Ground | Spore, Water | |
| **Lightning** | Water, Crystal | Ground, Lightning | **Ground** |
| **Ground** | Fire, Lightning, Crystal | Spore, Ice, Ground | |
| **Spore** | Water, Ground, Spirit | Fire, Ice, Crystal, Spore | |
| **Crystal** | Lightning, Ice | Fire, Ground, Crystal | |
| **Ice** | Spore, Ground | Fire, Water, Ice | |
| **Spirit** | Shadow | Spore, Spirit | |
| **Shadow** | Spirit | Shadow | |

    - **Creature Interaction Chart:**

| Attacking Type | Super Effective (x2) Against | Not Very Effective (x0.5) Against |
| :--- | :--- | :--- |
| **Bird** | Insect, Fungal | Construct, Lizard |
| **Insect** | Fungal, Lizard | Bird, Mammal |
| **Aquatic**| Bird, Mammal | Lizard, Fungal |
| **Lizard** | Insect, Aquatic | Bird, Mammal |
| **Mammal** | Lizard, Insect | Aquatic, Construct |
| **Fungal** | Aquatic, Amorphous | Bird, Insect |
| **Amorphous**| Construct, Mammal, Amorphous | Bird |
| **Construct**| Bird, Mammal | Amorphous, Fungal |


## Player & World

### World & Movement
- **Tile-Based World:** The game world is constructed on a tile-based grid, which simplifies map creation and logic.
- **Free Movement:** Despite the tile-based nature of the world, entities (the player, Vens, NPCs) are not locked to the grid. They can move freely in any direction, allowing for more fluid and natural-looking motion.

- **Player Character:** The player character has no personal stats or skills. Progression is achieved purely through catching, training, and befriending Vens. The player is responsible for world navigation, inventory management, and directing their Ven team.
- **Shared Parent Class:** All entities in the world (Player, Vens, NPCs) will inherit from a shared parent class. This class will handle common attributes and functions like name, world position, movement, and rendering. The specific implementation will be explored during development.
- **Economy:** The primary currency is **silver**. It is used to purchase a wide variety of goods from shops and NPCs, including catching items (clay balls), food, single-use combat items, and even some key items for quests. In some rare locations, it may even be possible to purchase Vens directly. Silver can be obtained by selling items, completing quests, mining, and winning battles. The amount of silver awarded from a battle is based on its difficulty, scaling with the level of the defeated Ven(s).
- **Player Inventory:** The player has an inventory for a wide variety of items, categorized as follows:
    - **Catching Items:** Used to capture wild Vens.
    - **Healing Items:** Used to restore a Ven's HP.
    - **Curing Items:** Used to remove negative status effects from Vens.
    - **Clothing:** Apparel for the player whose only function is to provide protection against environmental temperature effects.
    - **Utility Items:** Reusable items that grant the player new abilities in the world, such as climbing, swimming, or fishing.
    - **Key Items:** Unique items required for quest progression.
    - **Combat Debuff Items:** Items used during battle to inflict negative effects or stat reductions on enemy Vens.
- **Survival Mechanics:**
    - **Temperature:** The player must manage their temperature against the environment. Instead of being defined by small, overlapping zones, temperature is a property of the entire map or area. For example, one map might be designated 'Cold', while another is 'Hot'.
        - **States:** There are five temperature states: Very Cold, Cold, Neutral, Hot, and Very Hot.
        - **Protection Level:** The player has a "protection level" which is determined by the clothing they are wearing. Rather than numerical ratings, outfits or specific clothing items grant a protection level that corresponds to a temperature state (e.g., an outfit might provide 'Cold' protection).
        - **Penalties:** If the player's protection level does not match the environment's temperature state (e.g., being in a 'Cold' zone with 'Neutral' gear), they will suffer from slower movement and longer cooldowns in battle.
        - **Passing Out:** If the player is two or more temperature states away from their protection level (e.g., 'Very Hot' zone with 'Neutral' gear), they will pass out.
        - **Consequence of Passing Out:** The player wakes up at the last visited village, with no item loss. This is the same consequence as losing a battle.
        - **Mitigation:** Temperature effects can be countered by wearing appropriate clothing or having a Ven with a relevant passive ability accompanying the player. A Ven's Element type can provide a degree of passive temperature protection while it is in the active party. For example, a Fire-type Ven provides the equivalent of 'Cold' protection, and an Ice-type Ven provides 'Hot' protection. This effect does not stack; having multiple Vens of the same protective type grants no extra benefit.
    - **Sustenance:** The player must manage their hunger and tiredness levels.
        - **Food & Hunger:** The player has a hunger meter that depletes over time, going from full to empty in approximately 60 minutes of real time. Food can be gathered, purchased, or looted from defeated Vens. Some food (like raw meat) must be cooked, while other food (vegetables) provides better benefits when cooked. Fruit can be eaten raw. Low hunger reduces player speed and increases Ven cooldowns. If the hunger meter is at zero for too long, the player passes out.
        - **Tiredness:** A separate tiredness meter also depletes over time, going from full to empty in approximately 60 minutes of real time and requiring the player to sleep. It has similar penalties to hunger (reduced speed, increased cooldowns). The meter can be refilled by sleeping in a bed at an inn or by using a player-placeable campfire item.

## Game Balance
- Many core values for mechanics like friendship are stored in `balance.cfg` to allow for easy tweaking and testing.
