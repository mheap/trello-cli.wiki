# Trello CLI Documentation

## Overview

The Trello CLI provides a command-line interface to interact with Trello boards, cards, lists, and more.

## Basic Usage

```
trello [command]
```

## Commands

### 1. `add-board`

**Description**: Adds a new board with the specified name.

**Usage**:

```
trello add-board [options]
```

**Options**:

- `-b BOARD, --boardName BOARD`: The name of the new board.
- `-d DESC, --description DESC`: The description of the board.
- `-a, --cardAging`: Turns card aging on for the new board (default is off).
- `-c, --cardCoverImages`: Turns off the showing of images on the front of cards (default is on).
- `-l, --defaultLists`: Turns off default lists for the new board (default is on).
- `-i, --idOrganization`: Sets the organization for the new board.
- `-p, --permissionLevel`: Sets the permission level for the new board.
- `-s, --selfJoin`: Determines whether users can join the boards themselves or whether they have to be invited.
- `-v, --verbose`: Turn on increased error reporting.

### 2. `add-card`

**Description**: Add a card to a board.

**Usage**:

```
trello add-card <title> [description] [options]
```

**Arguments**:

- `title`: The card's title.
- `description`: The card's description.

**Options**:

- `-b BOARD, --boardName BOARD`: The board name to add a card to.
- `-l LIST, --listName LIST`: The list name to add a card to.
- `-q POS, --cardPosition POS`: The position of the new card: acceptable values are 'top' or 'bottom' (default: bottom).
- `-g LABELS, --labels LABELS`: Comma-separated list of labels to assign to the card (requires IDs, see `show-labels` command).
- `-f, --force`: Force - will create the board and/or list if they don't already exist.
- `-v, --verbose`: Turn on increased error reporting.

### 3. `add-list`

**Description**: Adds a new list to the specified board with the specified name.

**Usage**:

```
trello add-list [options]
```

**Options**:

- `-b BOARD, --boardName BOARD`: The name of the board to add the list to.
- `-l LIST, --listName LIST`: The name of the new list.
- `-p LISTPOS, --listPosition LISTPOS`: The position of the new list: acceptable values are 'top' or 'bottom' (default: top).
- `-f, --force`: Force - will create the board if it doesn't already exist.
- `-v, --verbose`: Turn on increased error reporting.

### 4. `add-webhook`

**Description**: Add a webhook to a board.

**Usage**:

```
trello add-webhook [options]
```

**Options**:

- `-d DESCRIPTION, --description DESCRIPTION`: The webhook's description.
- `-b BOARD, --boardName BOARD`: The board name to add a webhook to.
- `-c CALLBACK_URL, --callbackURL CALLBACK_URL`: The URL to connect to.
- `-f FORCE, --force FORCE`: Create the board if it doesn't exist.
- `-v, --verbose`: Turn on increased error reporting.

### 5. `archive-card`

**Description**: Archive a card from a board.

**Usage**:

```
trello archive-card [title]... [options]
```

**Arguments**:

- `title`: The card's title. If omitted, implies all cards found.

**Options**:

- `-b BOARD, --board BOARD`: The board name to archive a card from.
- `-l LIST, --list LIST`: The list name to archive a card from.
- `-m MATCH, --match MATCH`: How to match the title given (values: `exact` or `contains`).
- `-f, --force`: Do not prompt user.

### 6. `card-assign`

**Description**: Add or remove a member to a card.

**Usage**:

```
trello card-assign <card> [user] [options]
```

**Arguments**:

- `card`: The card's name/id/url.
- `user`: The user's name or ID to assign to the card, or current user if unspecified.

**Options**:

- `-r, --remove`: Unassigns the user from the card.

### 7. `card-details`

**Description**: Show details about a specified card.

**Usage**:

```
trello card-details <cardId>
```

**Arguments**:

- `cardId`: The short URL or ID of the card to display information about.

### 8. `close-board`

**Description**: Closes those board(s) where the specified text occurs in their name.

**Usage**:

```
trello close-board [options]
```

**Options**:

- `-b BOARD, --boardNameMatch BOARD`: The text to search for in the board name; all boards with the specified text in their name will be closed.
- `-v, --verbose`: Turn on increased error reporting.

### 9. `delete-card`

**Description**: Remove a card from a board.

**Usage**:

```
trello delete-card [title]... [options]
```

**Arguments**:

- `title`: The card's title.

**Options**:

- `-b BOARD, --board BOARD`: The board name to remove a card from.
- `-l LIST, --list LIST`: The list name to remove a card from.

### 10. `delete-webhook`

**Description**: Remove a webhook by ID.

**Usage**:

```
trello delete-webhook [options]
```

**Options**:

- `-i WEBHOOK_ID, --id WEBHOOK_ID`: The webhook's ID.

### 11. `move-all-cards`

**Description**: Move all cards from one list to another.

**Usage**:

```
trello move-all-cards [options]
```

**Options**:

- `-b BOARD, --sourceBoard BOARD`: The board containing the list to move.
- `-l LIST, --sourceList LIST`: The list containing the cards to move.
- `-c BOARD, --destinationBoard BOARD`: The destination board.
- `-d LIST, --destinationList LIST`: The destination list.
- `-v, --verbose`: Turn on increased error reporting.

### 12. `move-card`

**Description**: Move a card on a board.

**Usage**:

```
trello move-card <card> <list> [board] [pos]
```

**Arguments**:

- `card`: The card's name/id/url to move.
- `list`: The list name/id to move the card to.
- `board`: The board name/id/url to move the card to (if the list is in another board).
- `pos`: Position of the new card.

### 13. `show-cards`

**Description**: Show the cards on a list.

**Usage**:

```
trello show-cards [options]
```

**Options**:

- `-b BOARD, --board BOARD`: The board name which contains the list of cards to show.
- `-l LIST, --list LIST`: The name of the list whose cards to show.
- `-n, --showListName`: Show list name in title, in addition to board name, if a specific list is specified.
- `-g, --disableHeader`: Disable the header.
- `-i, --hideIds`: Do not include the card IDs in the output (default is to print IDs).

### 14. `show-labels`

**Description**: Show labels defined on a board.

**Usage**:

```
trello show-labels [options]
```

**Options**:

- `-b BOARD, --board BOARD`: The board name which contains the labels to show.
- `-i, --showIds`: Show label IDs in the output (default is to omit IDs).
- `-u, --showUses`: Show how many times a label has been used.

