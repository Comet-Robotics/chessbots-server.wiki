# What is this?

There's a lot of small, one-off decisions that we discuss in-person or in random Discord messages that never get documented, but should be, since they are pretty critical to the future of the project. We need to be on the same page with the technical choices we make since we have a lot of moving pieces that all need to agree with each other for this project to work. This is a space to document those choices as we remember them. We can change our minds on things later, just make sure it gets documented here, please!

\- _Jason Antwi-Appah_

---

## 05/16/2025 - Robot coordinate system (draft, not done)

**Author:** Jason Antwi-Appah

Currently there are multiple data types on the server that are used to represent positions vaguely. This documents how the coordinate grid works, and what each of these types means.

![Screenshot of the robot simulator with annotations](https://github.com/user-attachments/assets/6239e7e5-ce1a-46fd-ac16-549ca2d8dcda)

^^ that image is still a little wrong, need to redo and add more clarifying stuff for coordinates. ignore this for now lol

The grid represents all the places in space that a robot can be. The grid is 12 squares wide x 12 squares tall, with the center 8 x 8 squares being used for the chessboard. The additional 2 'rings' of squares around the chess board are used to store robots in a location off the chess board when captured, or for intermediary moves where robots need to be temporarily moved off the board to create a path for other robots to move.

The grid is unitless and doesn't prescribe that each square must be of a specific physical dimension. This is so we can run in different spaces with bigger or smaller square dimensions. 

On start up, each robot runs a process to determine the size of a square using the IR sensors on the bottom of the robot and align itself to the center. When moving, each robot handles translating the unitless positions and distance calculated on the server, which is relative to the grid, to IRL distance units and coordinates, which it does by using the physical square dimensions that it measured. The grid cell size isn't known to the server, and generally should only be a concern on the embedded side of things.

The origin of the grid, coordinate `(0, 0)`, is at the bottom-left corner of the bottom-left square.

[`GridIndices`](https://github.com/Comet-Robotics/chessbots-server/blob/deafe9114bd8df9571dd9d1b5a8bfb8721ff24fa/src/server/robot/grid-indices.ts) and [`Square`](https://github.com/Comet-Robotics/chessbots-server/blob/deafe9114bd8df9571dd9d1b5a8bfb8721ff24fa/src/server/utils/square.ts) are similar to each other. Both a `Square` or `GridIndices` instance refers to the full area of a full grid cell. `Square` is a string in [algebraic chess notation](https://en.wikipedia.org/wiki/Algebraic_notation_(chess)), that refers to one cell on the chess board, like `a1` (bottom left most cell on the chess board), or `h8` (top right most cell on the chessboard). Not every `GridIndices` instance can be represented as a `Square`, since `Square` only refers to cells on the _chess board_, not on the full grid.

- The bottom left most corner cell on the grid as a `GridIndices` instance is `(0, 0)`. This is not representable as a `Square`.
- The bottom left most corner cell on the chess board as a `GridIndices` instance is `(2, 2)`. As a `Square`, this is `a1`.
- The top right most corner cell on the chess board as a `GridIndices` instance is `(9, 9)`. As a `Square`, this is `h8`.
- The top right most corner cell on the grid as a `GridIndices` instance is `(11, 11)`. This is not representable as a `Square`.

A [`Position`](https://github.com/Comet-Robotics/chessbots-server/blob/deafe9114bd8df9571dd9d1b5a8bfb8721ff24fa/src/server/robot/position.ts) refers to a specific point in space.

- To place the center of a robot at the center of square `h8`, which as a `GridIndices` instance is `(9, 9)`, the robot's `Position` should be set to `(9.5, 9.5)`

Not all the code agrees with this, so if you see something that looks out of wack with this, fix it :)


