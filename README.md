# Arkanoid — Object-Oriented Game Engine in Java

A brick-breaker game written in Java from first principles: a 2D geometry layer,
a continuous collision-detection engine, and an event-driven game loop built on
interfaces and the Observer pattern.

Developed as an assignment in the Object-Oriented Programming course
at Bar-Ilan University, using the course's `biuoop` drawing library.

**23 classes · 5 packages · ~2,100 lines · no external engine**

---

## Gameplay

- Three balls launch at once toward a staircase of 57 colored blocks.
- Move the paddle with the **← / →** arrow keys. The paddle wraps around the screen edges.
- Each block hit is worth **5 points**; clearing every block adds a **100-point bonus**.
- A ball that falls past the paddle is lost. The game ends when all blocks are cleared
  (win) or all balls are lost (game over), and the final score is printed to the console.

## Running the game

Requirements: a JDK (8 or later) and [Apache Ant](https://ant.apache.org/).
The `biuoop-1.4.jar` library is included in the repository.

```bash
ant run
```

Without Ant:

```bash
# Windows
javac -cp biuoop-1.4.jar -d bin src/*.java src/*/*.java
java -cp "bin;biuoop-1.4.jar" Ass5Game

# macOS / Linux
javac -cp biuoop-1.4.jar -d bin src/*.java src/*/*.java
java -cp "bin:biuoop-1.4.jar" Ass5Game
```

Other Ant targets: `ant compile`, `ant clean`.

## Architecture

The code is split into five packages with one-way dependencies:
`geometry` depends on nothing, `collision` depends only on `geometry`,
and the game objects sit on top.

```
src/
├── Ass5Game.java          entry point
├── geometry/              pure 2D math, no graphics
│   ├── Point              immutable point with epsilon-based equality
│   ├── Line               segment intersection, closest hit on a rectangle
│   ├── Rectangle          edges, intersection points with a line
│   └── Velocity           immutable (dx, dy), built from angle + speed
├── collision/             the collision engine
│   ├── Collidable         anything a ball can hit
│   ├── CollisionInfo      where the hit happened and with what
│   ├── GameEnvironment    finds the closest collision on a trajectory
│   ├── HitNotifier        Observer: subject side
│   └── HitListener        Observer: listener side
├── sprites/               game objects
│   ├── Ball               movement and collision response
│   ├── Block              collidable, drawable, notifies listeners on hit
│   ├── Paddle             keyboard control, 5-region bounce, screen wrap
│   └── ScoreIndicator     on-screen score
└── game/                  game loop and wiring
    ├── Game               setup and the 60 FPS animation loop
    ├── Sprite             anything drawn every frame
    ├── GameItem           anything that can register itself in a game
    ├── SpriteCollection   draws and updates all sprites
    ├── Counter            shared integer counter
    ├── Background         solid background sprite
    ├── BlockRemover       listener: removes hit blocks
    ├── BallRemover        listener: removes lost balls
    └── ScoreTrackingListener  listener: awards points
```

A UML class diagram is included in [`diagram.pdf`](diagram.pdf).

## Design highlights

### Interfaces by capability
Each class implements only the roles it actually plays:

| Class | `Sprite` | `Collidable` | `GameItem` | `HitNotifier` |
|---|:-:|:-:|:-:|:-:|
| `Ball` | ✓ | | ✓ | |
| `Paddle` | ✓ | ✓ | ✓ | |
| `Block` | ✓ | ✓ | ✓ | ✓ |
| `ScoreIndicator` | ✓ | | ✓ | |

`Game.initialize()` builds a single `List<GameItem>` and registers everything in one
polymorphic loop. Each object decides for itself whether it joins the sprite collection,
the collision environment, or both.

### Observer pattern for game rules
`Block` is a `HitNotifier`. Removing blocks, removing balls and keeping score are each a
separate `HitListener`, so none of them knows about the others. Losing a ball needs no
special-case code: the bottom of the screen is an ordinary `Block` with a `BallRemover`
attached to it.

### Continuous collision detection
A ball does not test whether it is already inside a block. Each frame it builds the
line from its current position to its next position and asks the `GameEnvironment`
for the closest object that line crosses:

1. `Line.intersectionWith` uses an orientation (cross-product) test, including collinear cases.
2. `Rectangle.intersectionPoints` checks the line against each of the four edges.
3. `Line.closestIntersectionToStartOfLine` picks the hit nearest to the ball.
4. `GameEnvironment.getClosestCollision` compares all collidables and returns a `CollisionInfo`.

The ball is then placed just before the impact point and given the velocity the
collidable returns. A separate guard handles a ball that ends up inside an object,
so fast balls do not pass through blocks.

### Paddle control
The paddle's top surface is split into five regions that send the ball back at
different angles (300°, 330°, straight reflection, 30°, 60°), so the player can aim.
When the paddle crosses a screen edge, a private inner class (`PaddleGhost`) draws and
collides as the part that appears on the other side.

### Encapsulation
`Point` and `Velocity` are immutable. `Line`, `CollisionInfo` and `GameEnvironment`
return copies rather than their internal objects, so outside code cannot change the
engine's state by accident. Floating-point comparisons use a fixed epsilon throughout.

## Code quality

- Javadoc on every class and public method.
- Checked against the course's Checkstyle configuration (`biuoop.xml`):

  ```bash
  java -jar checkstyle-8.44-all.jar -c biuoop.xml src/*.java src/*/*.java
  ```
