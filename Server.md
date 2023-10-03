# Intro

# server.js
## Needs Coding
* lock clients from making moves before calling sendMove()
* Whenever client requests board status, ask bot manager if bots done moving,
and unlock client if they are

# BotManager.js

## Classes
### Point
Represents an integer position in 2D space. Used to store a location on the board  
_**x:**_ The horizontal location starting from 0 at the far left of the board  
_**y:**_ The vertical location starting from 0 at the far top of the board
### ChessPiece
Represents a chess piece on a board. Each one will be tied to a physical chess bot  
_**id:**_ The id of the chess bot this object is tied to. Each object will have a unique id  
_**type:**_ The type of chess piece this object is. Example: Knight, Rook, Queen, etc  
_**color:**_ The color of the chess piece. Usually Black or White, but can technically be any color  
_**location:**_ A Point object that stores where a piece is on the board
### Path
Represents the path a chess bot tied to a ChessPiece will move  
_**piece:**_ The ChessPiece that is going to be moved  
_**horizontal:**_ The number of horizontal tiles the piece will move. Negative is left, positive right  
_**vertical:**_ The number of vertical tiles the piece will move. Negative is up, positive down

## Functions
### getStatus()
Whenever server.js calls this, it will return whether the BotManager is in  
the process of moving bots
### initializeBoard()
Runs whenever a new BotManager object is created
Creates an empty 10x10 matrix for the board. Calls populateBoard() to fill it
### calculateAllCollisions()
Determine every robot in the way of a path and put them into an array
### calculatePath()
Calculates the number of horizontal and vertical tiles to get from one position  
to another and returns it

## In Progress
### updateMatrix()
Takes in two points  
Move an object on the board at from one position to another
```
void updateMatrix(Point from, Point to) {
    board[to.x][to.y] = board[from.x][from.y]
    board[from.x][from.y] = 0
}
```
### convertStringToPoint()
Takes a position in the form "a2", "d7", etc and converts it into a point object
```
Point convertStringToPoint(*String stringPoint*) {
    turn stringPoint into int x and int y
    Point point = new Point(x, y)
    return point
}
```
### populateBoard()
Will fill the board with the correct chess pieces for starting a new game  
For our virtual board, black side will be on the bottom  
Each ChessPiece will have a unique id (starting from the top left white rook with id 1)  
Empty spaces will be filled with a ChessPiece with id 0  
Make sure to keep in mind the 1 tile deadzone around the border
```
void populateBoard() {
    loop through board vertically -> y {
        loop through board horizontally -> x{
            code to determine what should be in this spot on the board
            ChessPiece piece = whatever piece should be at this spot
            board[x][y] = piece
        }
    }
}
```
### recursiveCalculateCollision()
Will go down a path to find a new path for every bot until an empty space
```
void recursiveCalculateCollision(Point from, ChessPiece piece, Path[][] collection) {
    Point next = use *from* to determine where bot needs to move to get out of way
    Path nextPath = calculatePath(piece.location, next)
    add nextPath to collection
    ChessPiece[] collisions = calculateAllCollisions(nextPath)
    // If there are no more collisions, this loop won't run, and recursion stops
    loop through collisions -> currentCollision {
        recursiveCalculateCollision(from, currentCollision, collection)
    }
}
```
### shiftCollisions()
Takes in all the phases and shifts them out of the way  
Also return the path to move them back  
Shifts bots in phases from outer to inner
```
Path[][] shiftCollisions(Path[][] phases) {
    Path[][] unshifts
    loop for length of phases' outermost array (number of phases) -> phaseIndex {
        Path phaseMoves = phases[phaseIndex]
        moveMultipleBots(phaseMoves)
        loop through phaseMoves -> pathIndex {
            Path invertedPath = invert the horizontal and vertical in phase to get the path back
            add invertedPath to unshifts[phaseIndex][pathIndex]
        }
    }
    return unshifts
}
```

## Needs Coding
### unshiftCollisions - Difficulty 3
Takes an array of paths for the shifted bots and move them back  
Unshifts bots in phases from inner to outer
```
void unshiftCollisions(Path[][] unshifts) {
    loop in reverse for length of unshift's outermost array (number of phases) -> loopIndex {
        Path phaseMoves = unshifts[loopIndex]
        moveMultipleBots(phaseMoves)
    }
}
```
### createPhases - Difficulty 6
Goes through all the collisions of the main bot  
Determines what all bots have to move, and when
```
Path[][] createPhases(Point from, Point to, ChessPiece[] mainCollisions) {
    Path[][] phases
    loop through mainCollisions -> currentCollision {
        if piece's location isn't the same as *to* {
            Path[][] recursiveCollections
            ChessPiece rootPiece = board[currentCollision.location.x][currentCollision.location.y]
            recursiveCalculateCollision(from, rootPiece, recursiveCollections)

            // recursiveCalculateCollision will modify recursiveCollections
            int difference = length of recursiveCollections - length of phases
            if difference is bigger than 1 {
                increase size of first phase array by difference
            }
            loop through recursiveCollections -> collectionIndex {
                loop through recursiveCollections[collectionIndex] -> loopIndex {
                    add recursiveCollections[collectionIndex][loopIndex] to phases[loopIndex]
                }
            }
        }
    }
    return phases
}
```

## Requires Prerequisite Communications Testing
### moveSingleBot
Takes in a path object, sends the movement command to the corresponding bot, then  
holds until it gets a response from moved bot
### moveMultipleBots
Takes in an array of path objects, sends the movement command to all the corresponding  
bots, then holds until it gets a response from all moved bots
### sendLeaveSignal
Sends a signal to a chess bot that tells it to leave the board  
This will only ever send when the bot has been moved to a padding space

# Xbee.js