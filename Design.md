# App Design Doc

## Top-Level Principles

1. The app doesn't specifically encode game mechanics, rules, branded content, or any other game-specific features as first-party platform functionality. This means we don't have to implement game state machines, undo, or particular feature X of game Y. We give players the tools to run the game themselves, just like they do in real life, and we let them make mistakes or create house rules if they want to.
2. The app does utilize a flexible game-state system which synchronizes across clients in real-time to enable as many game experiences as possible.
3. The app does focus on quality-of-life UX improvements for common game actions and raw mechanics, such as having a private hand, rolling dice, shuffling decks, positioning objects on the game area, counting token values, etc. The goal is to make these things _intuitive_ and _consistent_:
	3a. Intuitive means that the functionality of the app is not menu-driven or reading-driven. Players should be able to focus on learning the game mechanics and not struggling with app mechanics. Experienced players of a particular game should feel comfortable in the app's version.
	3b. Consistent means that cards, pieces, interaction etc all behave the same across different game setups. There are no bespoke mechanics for particular games. Shuffling is always the same kind of action, drawing is always the same, etc.
4. The app doesn't distract with un-useful "real life" toy mechanics, like physics, player models, useless 3d elements, flashy animations, etc. The goal is not to faithfully translate the literal experience of playing a game on a table, it's to translate the functional experience in a way that makes sense for the online medium and adapts to the device constraints.

## Open Design Questions

* Should game objects be capable of implementing more than one behavior at once? Specifically, does it make sense for typical Game Objects (Cards, etc) to be separate ideas from Arrangements (Stacks, etc), or should a Card also be a Plane inherently so that it's easy to create setups where cards can be stacked by the user?

## Game Objects

A game object is a discrete object which has a physical representation in a real board game. Examples:

1. Cards
2. Meeples
3. Tokens
4. Dice
5. Tiles

Game objects can be held in a player's hand, placed on the board, or put in storage. The abstract Game Object doesn't have any meaning or special behaviors, but each implementation adds behaviors. Cards have front and back, tokens have values, dice have sides, tiles have orientations, etc.

### Card

*Data*

* Front: A _face_, which can contain an image, text, and different _countable value_s
* Back: A _face_

*State*

* Top face: which face is visible
* Orientation: N/S/E/W

### Meeple

*Data*

* Color: any color value
* Class: a user-defined string to distinguish types of meeples for multi-meeple games
* Worth: the inherent _countable value_ of the meeple

*State*

* Orientation: N/S/E/W
* Flat: whether the meeple is laying down

### Token

*Data*

* Color: any color value
* Front: a _face_ (face contains the countable value of the token)
* Back: a _face_ (automatically mirrors front if not specified)

*State*

* Visible face: determines the currently 'selected' face

### Die

*Data*

* Face count: number of sides
* Pips: a list of pips found on each face. Ordering doesn't matter since outcomes will be generated randomly, not physically.
* Color: any color value

*State*

* Visible face: determines the currently 'selected' face

### Tile

*Data*

* Front: a _face_
* Back: a _face_

*State*

* Visible face

## Arrangements

Arrangements exist either on the game area or in the player's hand. Their use is to simply arrange game objects in particular formats. For instance:

1. Planes (where children rest on a free-placement area)
2. Lines (which can make decks, rows, etc, with wrapping option)
3. Grids (where 2-dimensionality has meaning)
4. Categorizers (which group their children intelligently)

### Plane

A plane can store children, but doesn't lock children to any particular orientation. Planes are the simplest arranger and good for most use cases. When the user picks up an object that's a Plane, its children move with it.

*Data*

None

*State*

Tracks the free positions of its children. Children are not ordered.

### Line

A simple line of game objects.

Lines represent many things, but always a 1D collection. A line could be a stacked deck of cards, or a line of meeples, or a row of cards on the board, etc, etc.

Users can take from the start, end, or select an item from the middle. Items can be added anywhere on the stack, with special actions for Add to Start, Add to End, and Shuffle In.

*Data*

* Orientation - Stack, Row, or Column
* Wrap - true/false - for row/column orientations, wraps the visual display of the line when it reaches visual boundaries
* Allow ordered add - whether users can put an item in a specific place in the stack. This might make sense for a stack of dice, but probably not for a deck of cards.

*State*

Stack keeps track of the items within it and their ordering.

### Grid

A basic snap-to-grid layout on which game objects can be dropped.

Stacks are often placed inside grids as well.

*Data*

* Width
* Height

*State*

Grid keeps track of the presence of game objects in each cell

### Categorizer

A Categorizer groups its child items into stacks according to a condition. It acts as a single placement target and intelligently arranges things dropped on it.

*Data*

* Categorize by: a data property to sort children by. Eg "Value" or "Class" or "Color"