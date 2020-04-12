# App Design Doc

## Top-Level Principles

1. The app doesn't specifically encode game mechanics, rules, branded content, or any other game-specific features as first-party platform functionality. This means we don't have to implement game state machines, undo, or particular feature X of game Y. We give players the tools to run the game themselves, just like they do in real life, and we let them make mistakes or create house rules if they want to.
2. The app does utilize a flexible game-state system which synchronizes across clients in real-time to enable as many game experiences as possible.
3. The app does focus on quality-of-life UX improvements for common game actions and raw mechanics, such as having a private hand, rolling dice, shuffling decks, positioning objects on the game area, counting token values, etc. The goal is to make these things _intuitive_ and _consistent_:
	3a. Intuitive means that the functionality of the app is not menu-driven or reading-driven. Players should be able to focus on learning the game mechanics and not struggling with app mechanics. Experienced players of a particular game should feel comfortable in the app's version.
	3b. Consistent means that cards, pieces, interaction etc all behave the same across different game setups. There are no bespoke mechanics for particular games. Shuffling is always the same kind of action, drawing is always the same, etc.
4. The app doesn't distract with un-useful "real life" toy mechanics, like physics, player models, useless 3d elements, flashy animations, etc. The goal is not to faithfully translate the literal experience of playing a game on a table, it's to translate the functional experience in a way that makes sense for the online medium and adapts to the device constraints.

## Core Abstractions

### Game Objects

A game object is a discrete object which has a physical representation in a real board game. Examples:

1. Cards
2. Meeples
3. Tokens
4. Dice
5. Tiles

Game objects can be held in a player's hand, placed on the board, or put in storage. The abstract Game Object doesn't have any meaning or special behaviors, but each implementation adds behaviors. Cards have front and back, tokens have values, dice have sides, tiles have orientations, etc.

### Arrangements

Arrangements exist either on the game area or in the player's hand. Their use is to simply arrange game objects in particular formats. For instance:

1. Stacks (which can make decks)
2. Grids (where 2-dimensionality has meaning)
3. Rows (where dimensionality has no meaning, wrapping can occur, etc)

## Core Mechanics

