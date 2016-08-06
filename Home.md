Welcome to Alpha Gomoku wiki!
=============================

## How does the AI work

Coming soon.

## Java API

If you want to design your own gomoku game with this AI, or
write your own AI that is compatible with this package, please read through
the brief API description about package `gomoku`.

### Action.java

Simple (x, y) tuple.

```java
public Action(int x, int y);
public int x();
public int y();
```

### Agent.java

The main AI **MinimaxAgent.java** extends this class.

```java
public Agent(boolean isBlack);
public Action getAction(State s);
```

### App.java

The Swing Application. Entrance of this package.

### Applet.java

The HTML embeddable Applet used in `index.html`.

### Counter.java

A `Map<String, Number>` with default value 0 (delegate to HashMap).

### Extractor.java

For internal use, to extract feature for Gomoku game.

### Grid.java

The Gomoku board is made up of a matrix of Grid object.

```java
public boolean isBlack();
public boolean isWhite();
public boolean is(boolean isBlack);
public boolean isEmpty();
public void put(boolean isBlack);
public void clean();
```

### MinimaxAgent.java

Core AI functionality which extends `Agent`. See `Agent.java` for usage.

### Move.java

For internal use, to keep track of x and y, as well as who.

### Rewinder.java

For internal use, to keep enough information to rewind moves in `State`.

### State.java

Keep track of the Gomoku game state with useful utility functions.

```java
// Core Utility
public int numMoves();
public boolean started();
public boolean isBlacksTurn();
public boolean isTurn(boolean isBlack);
public boolean canMove(Action a);
public boolean canMove(int x, int y);
public void move(Action a);
public void move(int x, int y);
public Grid get(Action a);
public Grid get(int x, int y);
public boolean inBound(Action a);
public boolean inBound(int x, int y);
public boolean win(boolean isBlack);
public boolean ended();
public Action[] getLegalActions();
public Action randomAction();
public Action lastAction();
public Counter extractFeatures();
public Deque<Action> history();
public String toString();

// AI Life Cycle (For writing your AI)
public void highlight(Set<Action> actions);
public void evaluate(Action a);
public void unhighlight();
public void determineMove(Action a);

// UI Life Cycle (For writing your App)
// Consumer is java.util.function.Consumer
// Feel free to use Java 8 Lambda Function
public void onHighlight(Consumer<Set<Action>>> listener); // considering these locations
public void onEvaluate(Consumer<Action> listener); // evaluated this location
public void onUnhighlight(Consumer<Set<Action>> listener); // done thinking
public void onDetermineMove(Consumer<Action> listener); // will return move
```