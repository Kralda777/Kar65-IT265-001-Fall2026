# Game Design Document
## Game title:  ROAD RACE 
## Course: IT265 - Game Architecture Design

### Overview
## Game Concept
Road Race is a two-player competitive racing board game where players race cars from the starting area to the finish line. Players choose a route, roll dice to determine their movement, and encounter different colored spaces that can help or hurt them during the race.
The red car represents Player 1 and the yellow car represents Player 2. Each player begins with three lives. The main goal is to reach the finish before the other player while using boosts, repairs, attacks, and avoiding hazards.
## Genre
Road Race is a two player racing and strategy board game.
It combines racing with chance based dice movement and simple strategic decisions.

## Target Audience
The target audience is players who enjoy racing games, board games, and competitive local multiplayer games.
The rules are designed to be simple enough for new players to understand quickly while the different routes and special spaces create unpredictability between races.

## Game Flow Summary
When the game begins, instructions appear explaining the controls and the meaning of the different colored spaces.
The Red car is Player 1 and the yellow car is Player 2.
Before movement begins, each player selects a route.
- Player 1 chooses a route using keys 1,2,3,4, or 5.
- Player 2 chooses a route using keys 6,7,8,9, or 0.

Each player then presses their Roll button. Once both players have rolled, the cars autimatically move according to their dice results.
When a car lands on a special colored space, its effect activates.
Players continue rolling and moving until one player reaches the finish or a player loses all three lives.
## How does the player move through the game. Both through framing interface and the game itself.
# Look and Feel
Road Race uses a simple top-down digital board game style.

The board uses a dark green backround with white spaces forming the racing routes. Colored spaces stand out from the normal white spaces and represent different gameplay effects.

The two players are represented by red and yellow top down racing cars.
The visual design is intentionally simple and colorful so players can easily identify their cars, routes, and important spaces.



### Gameplay and Mechanics
## Gameplay
Road Race is played by two players on the same computer.
Each round consists of both players rolling their dice. After both players have rolled, the game moves both cars according to their results.
When movement finishes, the game checks the space where each player landed and applies any special effect.
The process repeats until a win condition is reached.
##Game progression
Both players begin at the starting side of the board with 3 lives.
Before the race begins, players select one of the available routes.
After route selection, players begin rolling and progressing toward the finish.
During the race, players may encounter spaces that:

Move them farther ahead

Restore a life

Remove a life

Cause their opponent to skip a turn

The race becomes more unpredictable as these effects change the players position and advantages.

## Mission/challenge Structure
The main challenge is reaching the finish before the opponent.
Players must deal with random dice rolls and the special spaces located along the racing routes.
Different routes and random rolls mean that a player who is currently behind can still gain an advantage through a boost or attack.
## Puzzle Structure
Road Race does not contain traditional puzzles.
Its strategy comes from route selection, managing lives, and dealing with the unpredictable results of dice rolls and special spaces.
## Objectives
The primary objective is to win the race.
A player can win by:
Reaching the finish line before the opponent, or
Remaining in the race if the opponent loses all of their lives.

## Play Flow
How does the game flow for the game player?
The main gameplay loop is:
Read instructions -> Choose Route -> Roll Dice -> Move -> Activate Space Effect -> Check Lives -> Finish -> Repeat
The loop continues until the game determines a winner.

## Mechanics
What are the rules to the game, both implicit and explicit. This is the model of the universe that the game works under. Think of it as a simulation of a world, how do all the pieces interact? This actually can be a very large section.
Road Race uses dice-based movement and predetermined routes. Both players begin with three lives and race toward the finish. Players select their routes before movement begins. Each player rolls separately, and once both players have rolled, both cars move according to their dice results.
Special colored spaces affect the race when a player lands on them:
- Green: Move forward 2 additional spaces.
- Yellow: Gain 1 life, up to a maximum of 3 lives.
- Red: The opponent skips their next turn.
- Blue: Lose 1 life.
- White: Normal space with no additional effect.
- The first player to reach the finish wins. A player can also win if their opponent loses all three lives.

## Physics
## How does the physical universe work?
Road Race does not use realistic car physics. The cars move automatically between predetermined spaces on the board. This makes the game function more like a digital board game than a traditional driving simulator.
## Movement
Movement is determined by a random dice roll from 1 to 6.
After both players roll, their cars automatically move the number of spaces they rolled along their selected routes.
## Objects
The important objects in the game include:
- Red Player 1 car
- Yellow Player 2 car
- White normal spaces
- Green boost spaces
- Yellow repair spaces
- Red attack spaces
- Blue hazard spaces
- Start area
- Finish area
- Player 1 Roll button
- Player 2 Roll button
- Players do not manually pick up objects. Interaction happens when their car lands on a special board space.


## Actions
Players perform two main actions: selecting a route and rolling.

Player 1
Keys 1–5 select a route.
Player 1 Roll button rolls the dice.

Player 2
Keys 6–0 select a route.
Player 2 Roll button rolls the dice.

After both players roll, movement happens automatically.


## Combat
# If there is combat or even conflict, how is this specifically modeled?
Road Race does not use traditional combat. Conflict happens through the red attack spaces. Landing on a red space causes the opposing player to skip their next turn, giving the attacking player an advantage.


## Economy
# What is the economy of the game? How does it work?
Road Race does not have money or a traditional economy. Lives act as a limited resource during the race. Players begin with three lives, can lose lives by landing on blue spaces, and can recover lives by landing on yellow spaces.

## Screen Flow
# A graphical description of how each screen is related to every other and a description of the purpose of each screen.
The game primarily takes place on one gameplay screen.
Game Starts → Instructions → Route Selection → Dice Rolls → Cars Move → Space Effects → Check Lives/Finish → Next Turn → Winner Announcement
The board, cars, Roll buttons, and player lives are displayed during gameplay.

## Game Options
# What are the options and how do they affect gameplay and mechanics?
The main gameplay option is route selection. Each player can select from five routes before the race begins.

## Replaying and Saving.
The current version does not have a save system because Road Race is designed as a short individual race. Players can replay by restarting the game and beginning a new race.

## Cheats and Easter Eggs
There are currently no cheats or Easter Eggs.
## The Story, Setting, and Character
## Story and Narrative
## Includes back story, plot elements, game progression, and cut scenes. Cut scenes descriptions include the actors, the setting, and the storyboard or script.
Story and Narrative
Road Race has a simple competitive premise rather than a detailed story. Two racers compete to reach the finish first while encountering boosts, repairs, attacks, and hazards.
The current version does not contain cutscenes. The main focus is the competition between the two players.


### Game World
## General look and feel of the World
The game world is represented as a simple top-down racing board. It uses a dark green background, white racing spaces, colored special spaces, and red and yellow racing cars.
The bright colors make important gameplay elements easy to identify.
### Game Design Document
## Game title:  ROAD RACE 
## Course: IT265 - Game Architecture Design

### Overview
## Game Concept
Road Race is a two-player competitive racing board game where players race cars from the starting area to the finish line. Players choose a route, roll dice to determine their movement, and encounter different colored spaces that can help or hurt them during the race.
The red car represents Player 1 and the yellow car represents Player 2. Each player begins with three lives. The main goal is to reach the finish before the other player while using boosts, repairs, attacks, and avoiding hazards.
## Genre
Road Race is a two player racing and strategy board game.
It combines racing with chance based dice movement and simple strategic decisions.

## Target Audience
The target audience is players who enjoy racing games, board games, and competitive local multiplayer games.
The rules are designed to be simple enough for new players to understand quickly while the different routes and special spaces create unpredictability between races.

## Game Flow Summary
When the game begins, instructions appear explaining the controls and the meaning of the different colored spaces.
The Red car is Player 1 and the yellow car is Player 2.
Before movement begins, each player selects a route.
Player 1 chooses a route using keys 1,2,3,4, or 5.
Player 2 chooses a route using keys 6,7,8,9, or 0.

Each player then presses their Roll button. Once both players have rolled, the cars autimatically move according to their dice results.
When a car lands on a special colored space, its effect activates.
Players continue rolling and moving until one player reaches the finish or a player loses all three lives.
## How does the player move through the game. Both through framing interface and the game itself.
# Look and Feel
Road Race uses a simple top-down digital board game style.
The board uses a dark green backround with white spaces forming the racing routes. Colored spaces stand out from the normal white spaces and represent different gameplay effects.
The two players are represented by red and yellow top down racing cars.
The visual design is intentionally simple and colorful so players can easily identify their cars, routes, and important spaces.



### Gameplay and Mechanics
## Gameplay
Road Race is played by two players on the same computer.
Each round consists of both players rolling their dice. After both players have rolled, the game moves both cars according to their results.
When movement finishes, the game checks the space where each player landed and applies any special effect.
The process repeats until a win condition is reached.
## Game progression
Both players begin at the starting side of the board with 3 lives.
Before the race begins, players select one of the available routes.
After route selection, players begin rolling and progressing toward the finish.
During the race, players may encounter spaces that:

- Move them farther ahead
- Restore a life
- Remove a life
- Cause their opponent to skip a turn

The race becomes more unpredictable as these effects change the players position and advantages.

## Mission/challenge Structure
The main challenge is reaching the finish before the opponent.
Players must deal with random dice rolls and the special spaces located along the racing routes.
Different routes and random rolls mean that a player who is currently behind can still gain an advantage through a boost or attack.
## Puzzle Structure
Road Race does not contain traditional puzzles.
Its strategy comes from route selection, managing lives, and dealing with the unpredictable results of dice rolls and special spaces.
## Objectives
The primary objective is to win the race.
A player can win by:
Reaching the finish line before the opponent, or
Remaining in the race if the opponent loses all of their lives.

## Play Flow
How does the game flow for the game player?
The main gameplay loop is:
Read instructions -> Choose Route -> Roll Dice -> Move -> Activate Space Effect -> Check Lives -> Finish -> Repeat
The loop continues until the game determines a winner.

## Mechanics
What are the rules to the game, both implicit and explicit. This is the model of the universe that the game works under. Think of it as a simulation of a world, how do all the pieces interact? This actually can be a very large section.
Road Race uses dice-based movement and predetermined routes. Both players begin with three lives and race toward the finish. Players select their routes before movement begins. Each player rolls separately, and once both players have rolled, both cars move according to their dice results.
Special colored spaces affect the race when a player lands on them:
- Green: Move forward 2 additional spaces.
- Yellow: Gain 1 life, up to a maximum of 3 lives.
- Red: The opponent skips their next turn.
- Blue: Lose 1 life.
- White: Normal space with no additional effect.
The first player to reach the finish wins. A player can also win if their opponent loses all three lives.

## Physics
## How does the physical universe work?
Road Race does not use realistic car physics. The cars move automatically between predetermined spaces on the board. This makes the game function more like a digital board game than a traditional driving simulator.
## Movement
Movement is determined by a random dice roll from 1 to 6.
After both players roll, their cars automatically move the number of spaces they rolled along their selected routes.
## Objects
The important objects in the game include:
- Red Player 1 car
- Yellow Player 2 car
- White normal spaces
- Green boost spaces
- Yellow repair spaces
- Red attack spaces
- Blue hazard spaces
- Start area
- Finish area
- Player 1 Roll button
- Player 2 Roll button
- Players do not manually pick up objects. Interaction happens when their car lands on a special board space.


## Actions
Players perform two main actions: selecting a route and rolling.

- Player 1
Keys 1–5 select a route.
Player 1 Roll button rolls the dice.

- Player 2
Keys 6–0 select a route.
Player 2 Roll button rolls the dice.

After both players roll, movement happens automatically.


## Combat
# If there is combat or even conflict, how is this specifically modeled?
Road Race does not use traditional combat. Conflict happens through the red attack spaces. Landing on a red space causes the opposing player to skip their next turn, giving the attacking player an advantage.


## Economy
# What is the economy of the game? How does it work?
Road Race does not have money or a traditional economy. Lives act as a limited resource during the race. Players begin with three lives, can lose lives by landing on blue spaces, and can recover lives by landing on yellow spaces.

## Screen Flow
# A graphical description of how each screen is related to every other and a description of the purpose of each screen.
The game primarily takes place on one gameplay screen.
Game Starts → Instructions → Route Selection → Dice Rolls → Cars Move → Space Effects → Check Lives/Finish → Next Turn → Winner Announcement
The board, cars, Roll buttons, and player lives are displayed during gameplay.

## Game Options
# What are the options and how do they affect gameplay and mechanics?
The main gameplay option is route selection. Each player can select from five routes before the race begins.

## Replaying and Saving.
The current version does not have a save system because Road Race is designed as a short individual race. Players can replay by restarting the game and beginning a new race.

## Cheats and Easter Eggs
There are currently no cheats or Easter Eggs.
## The Story, Setting, and Character
## Story and Narrative
## Includes back story, plot elements, game progression, and cut scenes. Cut scenes descriptions include the actors, the setting, and the storyboard or script.
Story and Narrative
Road Race has a simple competitive premise rather than a detailed story. Two racers compete to reach the finish first while encountering boosts, repairs, attacks, and hazards.
The current version does not contain cutscenes. The main focus is the competition between the two players.


### Game World
## General look and feel of the World
The game world is represented as a simple top-down racing board. It uses a dark green background, white racing spaces, colored special spaces, and red and yellow racing cars.
The bright colors make important gameplay elements easy to identify.
## Areas
# Including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas).

The board contains three main areas:

Start Area: The two cars begin on the left side of the board.
Racing Routes: The main portion of the board contains different paths and special colored spaces.
Finish Area: The finish is located on the opposite side of the board. Reaching it ends the race.

## Characters
# Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters.
Road Race does not use traditional story characters. The two racing cars represent the two players.

- Player 1 — Red Car: Player 1 controls the red car, selects a route using keys 1–5, and uses the Player 1 Roll button.
- Player 2 — Yellow Car: Player 2 controls the yellow car, selects a route using keys 6–0, and uses the Player 2 Roll button.

The cars do not currently have individual backstories because the game focuses on competitive racing gameplay.

### Levels
## Playing Levels
The current version of Road Race contains one main racing board. Instead of having multiple traditional levels, the board contains five possible routes that players can select.
At the beginning of the game, instructions explain the controls, colored spaces, lives, and win condition. Players then select their routes and begin rolling.
The objective of the level is to reach the finish before the opposing player while dealing with boosts, repairs, attacks, and hazards.
The different routes allow players to have different experiences even though the game takes place on one board.

## Training level
Road Race does not have a separate training level. Instead, instructions appear at the beginning of the game.

The instructions explain:

- Red Car = Player 1
- Yellow Car = Player 2
- Player 1 route controls
- Player 2 route controls
- Green = Move +2 spaces
- Yellow = Gain 1 life
- Red = Opponent skips next turn
- Blue = Lose 1 life
- Each player starts with 3 lives
- First player to the finish wins

The instructions disappear after several seconds so the players can see the entire board.
#### Game Design Document
## Game title:  ROAD RACE 
## Course: IT265 - Game Architecture Design

### Overview
## Game Concept
Road Race is a two-player competitive racing board game where players race cars from the starting area to the finish line. Players choose a route, roll dice to determine their movement, and encounter different colored spaces that can help or hurt them during the race.
The red car represents Player 1 and the yellow car represents Player 2. Each player begins with three lives. The main goal is to reach the finish before the other player while using boosts, repairs, attacks, and avoiding hazards.
## Genre
Road Race is a two player racing and strategy board game.
It combines racing with chance based dice movement and simple strategic decisions.

## Target Audience
The target audience is players who enjoy racing games, board games, and competitive local multiplayer games.
The rules are designed to be simple enough for new players to understand quickly while the different routes and special spaces create unpredictability between races.

## Game Flow Summary
When the game begins, instructions appear explaining the controls and the meaning of the different colored spaces.
The Red car is Player 1 and the yellow car is Player 2.
Before movement begins, each player selects a route.
- Player 1 chooses a route using keys 1,2,3,4, or 5.
- Player 2 chooses a route using keys 6,7,8,9, or 0.

Each player then presses their Roll button. Once both players have rolled, the cars autimatically move according to their dice results.
When a car lands on a special colored space, its effect activates.
Players continue rolling and moving until one player reaches the finish or a player loses all three lives.
## How does the player move through the game. Both through framing interface and the game itself.
# Look and Feel
Road Race uses a simple top-down digital board game style.

The board uses a dark green backround with white spaces forming the racing routes. Colored spaces stand out from the normal white spaces and represent different gameplay effects.

The two players are represented by red and yellow top down racing cars.
The visual design is intentionally simple and colorful so players can easily identify their cars, routes, and important spaces.



### Gameplay and Mechanics
## Gameplay
Road Race is played by two players on the same computer.
Each round consists of both players rolling their dice. After both players have rolled, the game moves both cars according to their results.
When movement finishes, the game checks the space where each player landed and applies any special effect.
The process repeats until a win condition is reached.
## Game progression
Both players begin at the starting side of the board with 3 lives.
Before the race begins, players select one of the available routes.
After route selection, players begin rolling and progressing toward the finish.
During the race, players may encounter spaces that:

- Move them farther ahead
- Restore a life
- Remove a life
- Cause their opponent to skip a turn
The race becomes more unpredictable as these effects change the players position and advantages.

## Mission/challenge Structure
The main challenge is reaching the finish before the opponent.
Players must deal with random dice rolls and the special spaces located along the racing routes.
Different routes and random rolls mean that a player who is currently behind can still gain an advantage through a boost or attack.
## Puzzle Structure
Road Race does not contain traditional puzzles.
Its strategy comes from route selection, managing lives, and dealing with the unpredictable results of dice rolls and special spaces.
## Objectives
The primary objective is to win the race.
A player can win by:
Reaching the finish line before the opponent, or
Remaining in the race if the opponent loses all of their lives.

## Play Flow
How does the game flow for the game player?
The main gameplay loop is:
Read instructions -> Choose Route -> Roll Dice -> Move -> Activate Space Effect -> Check Lives -> Finish -> Repeat
The loop continues until the game determines a winner.

## Mechanics
What are the rules to the game, both implicit and explicit. This is the model of the universe that the game works under. Think of it as a simulation of a world, how do all the pieces interact? This actually can be a very large section.
Road Race uses dice-based movement and predetermined routes. Both players begin with three lives and race toward the finish. Players select their routes before movement begins. Each player rolls separately, and once both players have rolled, both cars move according to their dice results.
Special colored spaces affect the race when a player lands on them:
- Green: Move forward 2 additional spaces.
- Yellow: Gain 1 life, up to a maximum of 3 lives.
- Red: The opponent skips their next turn.
- Blue: Lose 1 life.
- White: Normal space with no additional effect.
The first player to reach the finish wins. A player can also win if their opponent loses all three lives.

## Physics
## How does the physical universe work?
Road Race does not use realistic car physics. The cars move automatically between predetermined spaces on the board. This makes the game function more like a digital board game than a traditional driving simulator.
## Movement
Movement is determined by a random dice roll from 1 to 6.
After both players roll, their cars automatically move the number of spaces they rolled along their selected routes.
## Objects
The important objects in the game include:
- Red Player 1 car
- Yellow Player 2 car
- White normal spaces
- Green boost spaces
- Yellow repair spaces
- Red attack spaces
- Blue hazard spaces
- Start area
- Finish area
- Player 1 Roll button
- Player 2 Roll button
- Players do not manually pick up objects. Interaction happens when their car lands on a special board space.


## Actions
Players perform two main actions: selecting a route and rolling.

- Player 1
Keys 1–5 select a route.
Player 1 Roll button rolls the dice.

- Player 2
Keys 6–0 select a route.
Player 2 Roll button rolls the dice.

After both players roll, movement happens automatically.


## Combat
# If there is combat or even conflict, how is this specifically modeled?
Road Race does not use traditional combat. Conflict happens through the red attack spaces. Landing on a red space causes the opposing player to skip their next turn, giving the attacking player an advantage.


## Economy
# What is the economy of the game? How does it work?
Road Race does not have money or a traditional economy. Lives act as a limited resource during the race. Players begin with three lives, can lose lives by landing on blue spaces, and can recover lives by landing on yellow spaces.

## Screen Flow
# A graphical description of how each screen is related to every other and a description of the purpose of each screen.
The game primarily takes place on one gameplay screen.
Game Starts → Instructions → Route Selection → Dice Rolls → Cars Move → Space Effects → Check Lives/Finish → Next Turn → Winner Announcement
The board, cars, Roll buttons, and player lives are displayed during gameplay.

## Game Options
# What are the options and how do they affect gameplay and mechanics?
The main gameplay option is route selection. Each player can select from five routes before the race begins.

##Replaying and Saving.
The current version does not have a save system because Road Race is designed as a short individual race. Players can replay by restarting the game and beginning a new race.

## Cheats and Easter Eggs
There are currently no cheats or Easter Eggs.
## The Story, Setting, and Character
## Story and Narrative
## Includes back story, plot elements, game progression, and cut scenes. Cut scenes descriptions include the actors, the setting, and the storyboard or script.
Story and Narrative
Road Race has a simple competitive premise rather than a detailed story. Two racers compete to reach the finish first while encountering boosts, repairs, attacks, and hazards.
The current version does not contain cutscenes. The main focus is the competition between the two players.


### Game World
## General look and feel of the World
The game world is represented as a simple top-down racing board. It uses a dark green background, white racing spaces, colored special spaces, and red and yellow racing cars.
The bright colors make important gameplay elements easy to identify.
## Areas
# Including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas).

The board contains three main areas:

Start Area: The two cars begin on the left side of the board.
Racing Routes: The main portion of the board contains different paths and special colored spaces.
Finish Area: The finish is located on the opposite side of the board. Reaching it ends the race.

## Characters
#Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters.
Road Race does not use traditional story characters. The two racing cars represent the two players.

# Game Design Document
## Game title:  ROAD RACE 
## Course: IT265 - Game Architecture Design

### Overview
## Game Concept
Road Race is a two-player competitive racing board game where players race cars from the starting area to the finish line. Players choose a route, roll dice to determine their movement, and encounter different colored spaces that can help or hurt them during the race.
The red car represents Player 1 and the yellow car represents Player 2. Each player begins with three lives. The main goal is to reach the finish before the other player while using boosts, repairs, attacks, and avoiding hazards.
## Genre
Road Race is a two player racing and strategy board game.
It combines racing with chance based dice movement and simple strategic decisions.

## Target Audience
The target audience is players who enjoy racing games, board games, and competitive local multiplayer games.
The rules are designed to be simple enough for new players to understand quickly while the different routes and special spaces create unpredictability between races.

## Game Flow Summary
When the game begins, instructions appear explaining the controls and the meaning of the different colored spaces.
The Red car is Player 1 and the yellow car is Player 2.
Before movement begins, each player selects a route.
- Player 1 chooses a route using keys 1,2,3,4, or 5.
- Player 2 chooses a route using keys 6,7,8,9, or 0.

Each player then presses their Roll button. Once both players have rolled, the cars autimatically move according to their dice results.
When a car lands on a special colored space, its effect activates.
Players continue rolling and moving until one player reaches the finish or a player loses all three lives.
## How does the player move through the game. Both through framing interface and the game itself.
# Look and Feel
Road Race uses a simple top-down digital board game style.

The board uses a dark green backround with white spaces forming the racing routes. Colored spaces stand out from the normal white spaces and represent different gameplay effects.

The two players are represented by red and yellow top down racing cars.
The visual design is intentionally simple and colorful so players can easily identify their cars, routes, and important spaces.



### Gameplay and Mechanics
## Gameplay
Road Race is played by two players on the same computer.
Each round consists of both players rolling their dice. After both players have rolled, the game moves both cars according to their results.
When movement finishes, the game checks the space where each player landed and applies any special effect.
The process repeats until a win condition is reached.
## Game progression
Both players begin at the starting side of the board with 3 lives.
Before the race begins, players select one of the available routes.
After route selection, players begin rolling and progressing toward the finish.
During the race, players may encounter spaces that:

Move them farther ahead

Restore a life

Remove a life

Cause their opponent to skip a turn

The race becomes more unpredictable as these effects change the players position and advantages.

## Mission/challenge Structure
The main challenge is reaching the finish before the opponent.
Players must deal with random dice rolls and the special spaces located along the racing routes.
Different routes and random rolls mean that a player who is currently behind can still gain an advantage through a boost or attack.
## Puzzle Structure
Road Race does not contain traditional puzzles.
Its strategy comes from route selection, managing lives, and dealing with the unpredictable results of dice rolls and special spaces.
## Objectives
The primary objective is to win the race.
A player can win by:
Reaching the finish line before the opponent, or
Remaining in the race if the opponent loses all of their lives.

## Play Flow
How does the game flow for the game player?
The main gameplay loop is:
Read instructions -> Choose Route -> Roll Dice -> Move -> Activate Space Effect -> Check Lives -> Finish -> Repeat
The loop continues until the game determines a winner.

## Mechanics
What are the rules to the game, both implicit and explicit. This is the model of the universe that the game works under. Think of it as a simulation of a world, how do all the pieces interact? This actually can be a very large section.
Road Race uses dice-based movement and predetermined routes. Both players begin with three lives and race toward the finish. Players select their routes before movement begins. Each player rolls separately, and once both players have rolled, both cars move according to their dice results.
Special colored spaces affect the race when a player lands on them:
- Green: Move forward 2 additional spaces.
- Yellow: Gain 1 life, up to a maximum of 3 lives.
- Red: The opponent skips their next turn.
- Blue: Lose 1 life.
- White: Normal space with no additional effect.
The first player to reach the finish wins. A player can also win if their opponent loses all three lives.

## Physics
## How does the physical universe work?
Road Race does not use realistic car physics. The cars move automatically between predetermined spaces on the board. This makes the game function more like a digital board game than a traditional driving simulator.
## Movement
Movement is determined by a random dice roll from 1 to 6.
After both players roll, their cars automatically move the number of spaces they rolled along their selected routes.
## Objects
The important objects in the game include:
- Red Player 1 car
- Yellow Player 2 car
- White normal spaces
- Green boost spaces
- Yellow repair spaces
- Red attack spaces
- Blue hazard spaces
- Start area
- Finish area
- Player 1 Roll button
- Player 2 Roll button
- Players do not manually pick up objects. Interaction happens when their car lands on a special board space.


## Actions
Players perform two main actions: selecting a route and rolling.

- Player 1
Keys 1–5 select a route.
Player 1 Roll button rolls the dice.

- Player 2
Keys 6–0 select a route.
Player 2 Roll button rolls the dice.

After both players roll, movement happens automatically.


## Combat
# If there is combat or even conflict, how is this specifically modeled?
Road Race does not use traditional combat. Conflict happens through the red attack spaces. Landing on a red space causes the opposing player to skip their next turn, giving the attacking player an advantage.


## Economy
# What is the economy of the game? How does it work?
Road Race does not have money or a traditional economy. Lives act as a limited resource during the race. Players begin with three lives, can lose lives by landing on blue spaces, and can recover lives by landing on yellow spaces.

## Screen Flow
# A graphical description of how each screen is related to every other and a description of the purpose of each screen.
The game primarily takes place on one gameplay screen.
Game Starts → Instructions → Route Selection → Dice Rolls → Cars Move → Space Effects → Check Lives/Finish → Next Turn → Winner Announcement
The board, cars, Roll buttons, and player lives are displayed during gameplay.

## Game Options
# What are the options and how do they affect gameplay and mechanics?
The main gameplay option is route selection. Each player can select from five routes before the race begins.

## Replaying and Saving.
The current version does not have a save system because Road Race is designed as a short individual race. Players can replay by restarting the game and beginning a new race.

##Cheats and Easter Eggs
There are currently no cheats or Easter Eggs.
## The Story, Setting, and Character
## Story and Narrative
## Includes back story, plot elements, game progression, and cut scenes. Cut scenes descriptions include the actors, the setting, and the storyboard or script.
Story and Narrative
Road Race has a simple competitive premise rather than a detailed story. Two racers compete to reach the finish first while encountering boosts, repairs, attacks, and hazards.
The current version does not contain cutscenes. The main focus is the competition between the two players.


### Game World
## General look and feel of the World
The game world is represented as a simple top-down racing board. It uses a dark green background, white racing spaces, colored special spaces, and red and yellow racing cars.
The bright colors make important gameplay elements easy to identify.
## Areas
# including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas).

The board contains three main areas:

- Start Area: The two cars begin on the left side of the board.
- Racing Routes: The main portion of the board contains different paths and special colored spaces.
- Finish Area: The finish is located on the opposite side of the board. Reaching it ends the race.

## Characters
# Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters.
Road Race does not use traditional story characters. The two racing cars represent the two players.

- Player 1 — Red Car: Player 1 controls the red car, selects a route using keys 1–5, and uses the Player 1 Roll button.
- Player 2 — Yellow Car: Player 2 controls the yellow car, selects a route using keys 6–0, and uses the Player 2 Roll button.

The cars do not currently have individual backstories because the game focuses on competitive racing gameplay.

### Levels
## Playing Levels
The current version of Road Race contains one main racing board. Instead of having multiple traditional levels, the board contains five possible routes that players can select.
At the beginning of the game, instructions explain the controls, colored spaces, lives, and win condition. Players then select their routes and begin rolling.
The objective of the level is to reach the finish before the opposing player while dealing with boosts, repairs, attacks, and hazards.
The different routes allow players to have different experiences even though the game takes place on one board.

## Training level
Road Race does not have a separate training level. Instead, instructions appear at the beginning of the game.

The instructions explain:

- Red Car = Player 1
- Yellow Car = Player 2
- Player 1 route controls
- Player 2 route controls
- Green = Move +2 spaces
- Yellow = Gain 1 life
- Red = Opponent skips next turn
- Blue = Lose 1 life
- Each player starts with 3 lives
- First player to the finish wins

The instructions disappear after several seconds so the players can see the entire board.
### Interface
## Visual System
Road Race uses a top-down camera that shows the entire game board.
The interface displays:

- Player 1 Roll button
- Player 2 Roll button
- Player 1 lives
- Player 2 lives
- Beginning instructions
- Red Player 1 car
- Yellow Player 2 car
- Game board and routes
- Winner announcement

The lives remain visible during gameplay so both players can monitor their status.
When the game ends, a winner message appears on the screen.

### Control System
#  How does the game player control the game? What are the specific commands?
Road Race uses keyboard and mouse controls.

- Player 1
- Red car
- Keys 1–5 select a route
- Player 1 Roll button rolls the dice
- Player 2
- Yellow car
- Keys 6–0 select a route
- Player 2 Roll button rolls the dice
- Once both players roll, their cars move automatically.

### Audio, Music, Sound Effects
The current version of Road Race focuses on visual gameplay and does not require audio to understand or play the game. In a future version, I would add car sounds, dice-roll sounds, boost effects, hazard sounds, repair sounds, attack effects, and victory music.
## Help System
The main help system is the instruction screen shown at the beginning of the game.
It explains the controls, player colors, special spaces, lives, and win condition.
The game also displays each players remaining lives during the race.
## Artificial Intelligence
# Opponent and Enemy AI
The current version of Road Race does not use an AI opponent because it is designed as a local two-player game.
Both cars are controlled by human players.
In a future version, a computer-controlled opponent could be added for single-player gameplay.
The active opponent that plays against the game player and therefore requires strategic decision making.

## Non-combat and Friendly Characters
There are currently no non-combat or friendly NPC characters in Road Race.
The game focuses on the two players competing against each other.
## Support AI
# Player and Collision Detection, Path-finding.
The current version does not require AI pathfinding because the cars move along predetermined routes.

The game uses programmed logic to control:

- Route movement
- Dice results
- Special-space effects
- Player lives
- Skipped turns
- Finish detection
- Win conditions

## Technical
# Target Hardware
Road Race is designed to run on a computer using keyboard and mouse controls.

# Development Hardware and Software (including game engine)
Road Race was developed using:

- Unity 6.6
- C#
- Unity 2D tools
- Unity UI
- TextMeshPro
- Windows PC
- C# scripts are used to control the main gameplay systems, including dice rolling, route selection, car movement, special-space effects, lives, skipped turns, instructions, and win conditions.

# Network requirements
Road Race does not require a network or internet connection to play.

Both players play locally on the same computer.
# Game Art
## Key assets, how they are being developed. Intended style.
Road Race uses a simple top-down board-game style.

The main visual assets include:

- Red racing car for Player 1
- Yellow racing car for Player 2
- Dark green game board
- White racing spaces
- Green boost spaces
- Yellow repair spaces
- Red attack spaces
- Blue hazard spaces
- Starting area
- Finish area
- Roll buttons
- Instruction text
- Lives display
- Winner announcement

The visual style is intentionally simple so players can easily understand the board and identify important gameplay elements.
A future version of Road Race could include more detailed cars, road textures, racing environments, animations, visual effects, improved menus, and symbols on the colored spaces for additional accessibility.


- Player 1 — Red Car: Player 1 controls the red car, selects a route using keys 1–5, and uses the Player 1 Roll button.
- Player 2 — Yellow Car: Player 2 controls the yellow car, selects a route using keys 6–0, and uses the Player 2 Roll button.

The cars do not currently have individual backstories because the game focuses on competitive racing gameplay.

### Levels
## Playing Levels
The current version of Road Race contains one main racing board. Instead of having multiple traditional levels, the board contains five possible routes that players can select.
At the beginning of the game, instructions explain the controls, colored spaces, lives, and win condition. Players then select their routes and begin rolling.
The objective of the level is to reach the finish before the opposing player while dealing with boosts, repairs, attacks, and hazards.
The different routes allow players to have different experiences even though the game takes place on one board.

## Training level
Road Race does not have a separate training level. Instead, instructions appear at the beginning of the game.

The instructions explain:

- Red Car = Player 1
- Yellow Car = Player 2
- Player 1 route controls
- Player 2 route controls
- Green = Move +2 spaces
- Yellow = Gain 1 life
- Red = Opponent skips next turn
- Blue = Lose 1 life
- Each player starts with 3 lives
- First player to the finish wins

The instructions disappear after several seconds so the players can see the entire board.
### Interface
## Visual System
Road Race uses a top-down camera that shows the entire game board.
The interface displays:

- Player 1 Roll button
- Player 2 Roll button
- Player 1 lives
- Player 2 lives
- Beginning instructions
- Red Player 1 car
- Yellow Player 2 car
- Game board and routes
- Winner announcement

The lives remain visible during gameplay so both players can monitor their status.
When the game ends, a winner message appears on the screen.

### Control System
# How does the game player control the game? What are the specific commands?
Road Race uses keyboard and mouse controls.

- Player 1
- Red car
- Keys 1–5 select a route
- Player 1 Roll button rolls the dice
- Player 2
- Yellow car
- Keys 6–0 select a route
- Player 2 Roll button rolls the dice
- Once both players roll, their cars move automatically.

### Audio, Music, Sound Effects
The current version of Road Race focuses on visual gameplay and does not require audio to understand or play the game. In a future version, I would add car sounds, dice-roll sounds, boost effects, hazard sounds, repair sounds, attack effects, and victory music.
## Help System
The main help system is the instruction screen shown at the beginning of the game.
It explains the controls, player colors, special spaces, lives, and win condition.
The game also displays each players remaining lives during the race.
## Artificial Intelligence
# Opponent and Enemy AI
The current version of Road Race does not use an AI opponent because it is designed as a local two-player game.
Both cars are controlled by human players.
In a future version, a computer-controlled opponent could be added for single-player gameplay.
The active opponent that plays against the game player and therefore requires strategic decision making.

## Non-combat and Friendly Characters
There are currently no non-combat or friendly NPC characters in Road Race.
The game focuses on the two players competing against each other.
## Support AI
# Player and Collision Detection, Path-finding.
The current version does not require AI pathfinding because the cars move along predetermined routes.

The game uses programmed logic to control:

- Route movement
- Dice results
- Special-space effects
- Player lives
- Skipped turns
- Finish detection
- Win conditions

## Technical
# Target Hardware
Road Race is designed to run on a computer using keyboard and mouse controls.

# Development Hardware and Software (including game engine)
Road Race was developed using:
- Unity 6.6
- C#
- Unity 2D tools
- Unity UI
- TextMeshPro
- Windows PC
- C# scripts are used to control the main gameplay systems, including dice rolling, route selection, car movement, special-space effects, lives, skipped turns, instructions, and win conditions.

# Network requirements
Road Race does not require a network or internet connection to play.

Both players play locally on the same computer.
# Game Art
## Key assets, how they are being developed. Intended style.
Road Race uses a simple top-down board-game style.
The main visual assets include:

- Red racing car for Player 1
- Yellow racing car for Player 2
- Dark green game board
- White racing spaces
- Green boost spaces
- Yellow repair spaces
- Red attack spaces
- Blue hazard spaces
- Starting area
- Finish area
- Roll buttons
- Instruction text
- Lives display
- Winner announcement

The visual style is intentionally simple so players can easily understand the board and identify important gameplay elements.
A future version of Road Race could include more detailed cars, road textures, racing environments, animations, visual effects, improved menus, and symbols on the colored spaces for additional accessibility.

Source: cs.unc.eduInterface
## Visual System
Road Race uses a top-down camera that shows the entire game board.
The interface displays:

- Player 1 Roll button
- Player 2 Roll button
- Player 1 lives
- Player 2 lives
- Beginning instructions
- Red Player 1 car
- Yellow Player 2 car
- Game board and routes
- Winner announcement

The lives remain visible during gameplay so both players can monitor their status.
When the game ends, a winner message appears on the screen.

### Control System
# How does the game player control the game? What are the specific commands?
Road Race uses keyboard and mouse controls.

- Player 1
- Red car
- Keys 1–5 select a route
- Player 1 Roll button rolls the dice
- Player 2
- Yellow car
- Keys 6–0 select a route
- Player 2 Roll button rolls the dice
- Once both players roll, their cars move automatically.

### Audio, Music, Sound Effects
The current version of Road Race focuses on visual gameplay and does not require audio to understand or play the game. In a future version, I would add car sounds, dice-roll sounds, boost effects, hazard sounds, repair sounds, attack effects, and victory music.
## Help System
The main help system is the instruction screen shown at the beginning of the game.
It explains the controls, player colors, special spaces, lives, and win condition.
The game also displays each players remaining lives during the race.
## Artificial Intelligence
# Opponent and Enemy AI
The current version of Road Race does not use an AI opponent because it is designed as a local two-player game.
Both cars are controlled by human players.
In a future version, a computer-controlled opponent could be added for single-player gameplay.
The active opponent that plays against the game player and therefore requires strategic decision making.

## Non-combat and Friendly Characters
There are currently no non-combat or friendly NPC characters in Road Race.
The game focuses on the two players competing against each other.
## Support AI
# Player and Collision Detection, Path-finding.
The current version does not require AI pathfinding because the cars move along predetermined routes.
The game uses programmed logic to control:

- Route movement
- Dice results
- Special-space effects
- Player lives
- Skipped turns
- Finish detection
- Win conditions

## Technical
# Target Hardware
Road Race is designed to run on a computer using keyboard and mouse controls.

# Development Hardware and Software (including game engine)
Road Race was developed using:

- Unity 6.6
- C#
- Unity 2D tools
- Unity UI
- TextMeshPro
- Windows PC
- C# scripts are used to control the main gameplay systems, including dice rolling, route selection, car movement, special-space effects, lives, skipped turns, instructions, and win conditions.

# Network requirements
Road Race does not require a network or internet connection to play.
Both players play locally on the same computer.
# Game Art
## Key assets, how they are being developed. Intended style.
Road Race uses a simple top-down board-game style.

The main visual assets include:

- Red racing car for Player 1
- Yellow racing car for Player 2
- Dark green game board
- White racing spaces
- Green boost spaces
- Yellow repair spaces
- Red attack spaces
- Blue hazard spaces
- Starting area
- Finish area
- Roll buttons
- Instruction text
- Lives display
- Winner announcement

The visual style is intentionally simple so players can easily understand the board and identify important gameplay elements.
A future version of Road Race could include more detailed cars, road textures, racing environments, animations, visual effects, improved menus, and symbols on the colored spaces for additional accessibility.


# Including the general description and physical characteristics as well as how it relates to the rest of the world (what levels use it, how it connects to other areas).
The board contains three main areas:

- Start Area: The two cars begin on the left side of the board.
- Racing Routes: The main portion of the board contains different paths and special colored spaces.
- Finish Area: The finish is located on the opposite side of the board. Reaching it ends the race.

## Characters
#  Each character should include the back story, personality, appearance, animations, abilities, relevance to the story and relationship to other characters.
Road Race does not use traditional story characters. The two racing cars represent the two players.

- Player 1 — Red Car: Player 1 controls the red car, selects a route using keys 1–5, and uses the Player 1 Roll button.
- Player 2 — Yellow Car: Player 2 controls the yellow car, selects a route using keys 6–0, and uses the Player 2 Roll button.
The cars do not currently have individual backstories because the game focuses on competitive racing gameplay.

### Levels
## Playing Levels
The current version of Road Race contains one main racing board. Instead of having multiple traditional levels, the board contains five possible routes that players can select.
At the beginning of the game, instructions explain the controls, colored spaces, lives, and win condition. Players then select their routes and begin rolling.
The objective of the level is to reach the finish before the opposing player while dealing with boosts, repairs, attacks, and hazards.
The different routes allow players to have different experiences even though the game takes place on one board.

## Training level
Road Race does not have a separate training level. Instead, instructions appear at the beginning of the game.

The instructions explain:

- Red Car = Player 1
- Yellow Car = Player 2
- Player 1 route controls
- Player 2 route controls
- Green = Move +2 spaces
- Yellow = Gain 1 life
- Red = Opponent skips next turn
- Blue = Lose 1 life
- Each player starts with 3 lives
- First player to the finish wins

The instructions disappear after several seconds so the players can see the entire board.
### Interface
## Visual System
Road Race uses a top-down camera that shows the entire game board.
The interface displays:
- Player 1 Roll button
- Player 2 Roll button
- Player 1 lives
- Player 2 lives
- Beginning instructions
- Red Player 1 car
- Yellow Player 2 car
- Game board and routes
- Winner announcement

The lives remain visible during gameplay so both players can monitor their status.
When the game ends, a winner message appears on the screen.

### Control System
# How does the game player control the game? What are the specific commands?
Road Race uses keyboard and mouse controls.
- Player 1
- Red car
- Keys 1–5 select a route
- Player 1 Roll button rolls the dice
- Player 2
- Yellow car
- Keys 6–0 select a route
- Player 2 Roll button rolls the dice
- Once both players roll, their cars move automatically.

### Audio, Music, Sound Effects
The current version of Road Race focuses on visual gameplay and does not require audio to understand or play the game. In a future version, I would add car sounds, dice-roll sounds, boost effects, hazard sounds, repair sounds, attack effects, and victory music.
## Help System
The main help system is the instruction screen shown at the beginning of the game.
It explains the controls, player colors, special spaces, lives, and win condition.
The game also displays each players remaining lives during the race.
## Artificial Intelligence
# Opponent and Enemy AI
The current version of Road Race does not use an AI opponent because it is designed as a local two-player game.
Both cars are controlled by human players.
In a future version, a computer-controlled opponent could be added for single-player gameplay.
The active opponent that plays against the game player and therefore requires strategic decision making.

## Non-combat and Friendly Characters
There are currently no non-combat or friendly NPC characters in Road Race.
The game focuses on the two players competing against each other.
## Support AI
# Player and Collision Detection, Path-finding.

The current version does not require AI pathfinding because the cars move along predetermined routes.
The game uses programmed logic to control:

- Route movement
- Dice results
- Special-space effects
- Player lives
- Skipped turns
- Finish detection
- Win conditions

## Technical
# Target Hardware
Road Race is designed to run on a computer using keyboard and mouse controls.

# Development Hardware and Software (including game engine)
Road Race was developed using:
- Unity 6.6
- C#
- Unity 2D tools
- Unity UI
- TextMeshPro
- Windows PC
- C# scripts are used to control the main gameplay systems, including dice rolling, route selection, car movement, special-space effects, lives, skipped turns, instructions, and win conditions.

# Network requirements
Road Race does not require a network or internet connection to play.
Both players play locally on the same computer.
# Game Art
## Key assets, how they are being developed. Intended style.
Road Race uses a simple top-down board-game style.

The main visual assets include:

- Red racing car for Player 1
- Yellow racing car for Player 2
- Dark green game board
- White racing spaces
- Green boost spaces
- Yellow repair spaces
- Red attack spaces
- Blue hazard spaces
- Starting area
- Finish area
- Roll buttons
- Instruction text
- Lives display
- Winner announcement

The visual style is intentionally simple so players can easily understand the board and identify important gameplay elements.
A future version of Road Race could include more detailed cars, road textures, racing environments, animations, visual effects, improved menus, and symbols on the colored spaces for additional accessibility.

Source: cs.unc.edu
