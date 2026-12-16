# Snake and Ladder / Monopoly (Low-Level Design)

> Object-oriented design of a turn-based board game engine supporting configurable boards, extensible tile effects (snakes, ladders, properties, chance cards), multi-dice strategies, and concurrent multiplayer game rooms.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces & core algorithms) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 20 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Configurable Board:** Support `N x M` boards (e.g., 100 cells for Snake & Ladder, 40 cells for Monopoly) with pluggable `BoardElement` / `TileEffect`s (`Snake`, `Ladder`, `PropertyTile`, `TaxTile`, `JailTile`).
2. **Turn & Dice Engine:** Support 2–N players in a round-robin turn queue, configurable `DiceStrategy` (1 die, 2 dice, extra-turn-on-6/doubles, 3-doubles-to-jail).
3. **Win & Elimination Rules:** Support exact-roll-to-100 vs. bounce-back in Snake & Ladder, or bankruptcy elimination + last-player-standing in Monopoly.
4. **Move History & Replay:** Emit immutable `TurnEvent`s so clients can animate moves and support undo/replay.
5. **Turn Timeouts:** Auto-roll or skip AFK players after a configurable `turnTimeout`.

### Non-Functional Requirements
- **Strict Turn Ordering:** Only the active player may submit a `rollAndMove` command for the current `turnSequence`; out-of-order or duplicate clicks must be rejected idempotently.
- **10x / 100x Load & Spike Behavior:**
  - Under a **10x weekend tournament spike**, game rooms are isolated in memory/actor-per-room (`gameId`-sharded), so thousands of rooms progress with zero cross-room lock contention.
  - Under a **100x viral streamer / influencer lobby spike** (100,000 spectators watching or joining lobbies simultaneously), **room creation rate-limits + WebSocket fanout pub/sub (decoupled from the game-loop actor)** prevent spectator broadcasts from blocking turn execution.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class GameEngine {
        -UUID gameId
        -Board board
        -Queue~Player~ turnQueue
        -DiceStrategy diceStrategy
        -GameStatus status
        -long turnSequence
        +rollAndMove(playerId, turnSeq) TurnResult
    }
    class Board {
        -int size
        -Map~Integer, TileEffect~ effects
        +applyEffect(Player, int pos) int
    }
    class TileEffect {
        <<interface>>
        +onLand(Player, GameContext) void
    }
    class SnakeOrLadder {
        -int start
        -int end
        +onLand(Player, GameContext) void
    }
    class PropertyTile {
        -String name
        -BigDecimal price
        -Player owner
        +onLand(Player, GameContext) void
    }
    class DiceStrategy {
        <<interface>>
        +roll() RollResult
    }
    class Player {
        -UUID playerId
        -int position
        -BigDecimal balance
        -boolean eliminated
    }

    GameEngine *-- Board
    GameEngine --> DiceStrategy
    GameEngine o-- Player
    Board "1" o-- "many" TileEffect
    TileEffect <|.. SnakeOrLadder
    TileEffect <|.. PropertyTile
```

**Legend:** `TileEffect` unifies Snake & Ladder jumps and Monopoly property/tax/chance actions behind a single polymorphic hook.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum GameStatus { WAITING, IN_PROGRESS, COMPLETED }

public record RollResult(int total, boolean isDouble, List<Integer> values) {}
public record TurnResult(long turnSequence, UUID playerId, int fromPos, int toPos, GameStatus status) {}

public interface DiceStrategy {
    RollResult roll();
}

public interface TileEffect {
    void onLand(Player player, GameContext context);
}

public interface WinCondition {
    boolean hasWon(Player player, Board board, List<Player> allPlayers);
}

public interface GameEngine {
    void startGame();
    TurnResult rollAndMove(UUID playerId, long expectedTurnSequence);
}
```

---

## 4. Design Patterns Used & Why

See [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md).

| Pattern | Where Applied | Why |
| :--- | :--- | :--- |
| **Strategy** | `DiceStrategy`, `WinCondition`, `BoardSetupStrategy` | Swaps 1-die vs 2-dice or Snake & Ladder vs Monopoly rules without modifying `GameEngine`. |
| **Command** | `RollAndMoveCommand`, `BuyPropertyCommand` | Encapsulates player actions with `turnSequence` for validation, undo, and replay logs. |
| **Observer** | `GameEventListener` | Pushes `TurnResult` to WebSocket spectators and analytics without coupling to `GameEngine`. |
| **Chain / Composite** | `TileEffect` (e.g., landing on a ladder or chained card draw) | Resolves landing side effects cleanly; cycle detection prevents infinite loops. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant P as ActivePlayer
    participant GE as GameEngine
    participant D as DiceStrategy
    participant B as Board
    participant Obs as EventPublisher

    P->>GE: rollAndMove(playerId, turnSeq=5)
    GE->>GE: validate status=IN_PROGRESS & turnQueue.peek()==playerId
    GE->>D: roll()
    D-->>GE: RollResult(total=4)
    GE->>B: computeNextPos(pos, 4) & applyEffect(player)
    B-->>GE: finalPos (e.g., ladder 12->45)
    GE->>GE: check WinCondition; advance turnQueue
    GE->>Obs: publish(TurnResult)
    GE-->>P: TurnResult(turnSeq=6, toPos=45)
```

**Legend:** `expectedTurnSequence` acts as an optimistic concurrency guard so double-taps or stale client retries never roll twice.

---

## 6. Core Algorithms (Pseudocode / Java)

### Turn Execution with Cycle-Safe Effect Resolution
```java
public synchronized TurnResult rollAndMove(UUID playerId, long expectedTurnSeq) {
    if (status != GameStatus.IN_PROGRESS) throw new IllegalStateException("Game not active");
    if (turnSequence != expectedTurnSeq) throw new StaleTurnException(expectedTurnSeq, turnSequence);

    Player current = turnQueue.peek();
    if (current == null || !current.getPlayerId().equals(playerId)) {
        throw new NotYourTurnException(playerId);
    }

    int startPos = current.getPosition();
    RollResult roll = diceStrategy.roll();
    int candidate = startPos + roll.total();

    // Exact-roll rule (Snake & Ladder): stay put if overshoot
    if (candidate <= board.getSize()) {
        current.setPosition(candidate);
        Set<Integer> visited = new HashSet<>();
        while (board.hasEffect(current.getPosition()) && visited.add(current.getPosition())) {
            board.getEffect(current.getPosition()).onLand(current, context);
        }
    }

    if (winCondition.hasWon(current, board, players)) {
        status = GameStatus.COMPLETED;
    } else if (!roll.isDouble()) { // extra turn on doubles if configured
        turnQueue.poll();
        if (!current.isEliminated()) turnQueue.offer(current);
    }
    return new TurnResult(++turnSequence, playerId, startPos, current.getPosition(), status);
}
```

---

## 7. Extension Points

1. **Board Validation at Startup:** Run a graph/BFS check when constructing `Board` to reject cycles in `SnakeOrLadder` edges (e.g., Ladder `5 -> 20` + Snake `20 -> 5`) and ensure at least one winning path exists.
2. **Monopoly Auctions & Mortgages:** Add `AuctionState` sub-machine when a player lands on an unowned `PropertyTile` and declines to buy.
3. **Bot / AI Players:** Implement a `PlayerController` interface (`HumanController`, `HeuristicBotController`) triggered when `turnQueue.peek()` is a bot or a human times out.

---

## 8. Concurrency & Thread-Safety Considerations

- **Per-Room Isolation (Actor / Synchronized Room):** Each `GameEngine` instance is locked independently (`synchronized` or single-threaded actor queue per `gameId`), giving zero contention across thousands of concurrent games.
- **Idempotent Turn Sequence:** `expectedTurnSeq` prevents a player's double-click or network retry from executing two turns in a row.
- **100x Spectator Fanout Isolation:** Never broadcast WebSocket frames synchronously inside `rollAndMove`. Publish `TurnResult` to an async event bus so slow spectator sockets cannot stall the game room.

---

## 9. Test Cases

| Category | Test Case | Expected Outcome |
| :--- | :--- | :--- |
| **Exact Roll** | Player at `98` rolls `5` on a `100`-cell board | Position remains `98`; turn advances to next player. |
| **Snake/Ladder** | Player lands on ladder `8 -> 34` | Position updates to `34` in `TurnResult`. |
| **Cycle Guard** | Misconfigured board has `5 -> 20` and `20 -> 5` | `Board` constructor throws `InvalidBoardException` (or `visited` set halts infinite loop). |
| **Out-of-Turn** | Player 2 calls `rollAndMove` during Player 1's turn | Throws `NotYourTurnException`. |
| **Double-Click** | Player 1 sends `turnSeq=5` twice concurrently | First succeeds (`turnSeq` becomes `6`); second throws `StaleTurnException`. |

---

## 10. Interview Follow-Ups

<details>
<summary>1. How do you guarantee a Snake & Ladder board is always winnable?</summary>

At board creation, validate: (a) no tile has both a snake and a ladder, (b) no snake/ladder forms a cycle, (c) cell `N` has no outgoing snake, and (d) BFS from cell `1` (using reachable dice steps `1..6`) reaches cell `N` (catching 6 consecutive snakes blocking all progress).
</details>

<details>
<summary>2. How would you handle Monopoly's "3 consecutive doubles sends you to Jail" rule?</summary>

Track `consecutiveDoubles` on `Player` (or `TurnState`). If `roll.isDouble()` increments it to `3`, reset `consecutiveDoubles = 0`, move the player to `JAIL`, and force-advance `turnQueue` instead of granting an extra turn.
</details>

<details>
<summary>3. How do you prevent players from cheating with client-side dice rolls?</summary>

`DiceStrategy.roll()` must execute server-side using `SecureRandom` inside `GameEngine`. The client only sends the intent `rollAndMove(gameId, turnSeq)` and receives the authoritative `RollResult`.
</details>

<details>
<summary>4. How do you recover a game if the server hosting `GameEngine` crashes mid-match?</summary>

Persist each `TurnResult` event (event sourcing) or snapshot `GameEngine` state to Redis/DB after every turn. Any healthy node can reload the latest snapshot by `gameId` and resume from `turnSequence`.
</details>

<details>
<summary>5. How do you scale a 100x viral tournament with 50,000 active games?</summary>

Shard `GameEngine` actors across stateless worker nodes via consistent hashing on `gameId`, offload spectator WebSocket fanout to a separate pub/sub tier (Redis Pub/Sub or NATS), and enforce per-user room-creation rate limits.
</details>

---

**Navigation:** [Prev: Food Delivery LLD: Orders & Couriers](./16-food-delivery-lld-orders-and-couriers.md) | [Module Index](./README.md) | [Next: Unix File Search (Specification Pattern)](./18-unix-file-search-specification-pattern.md)
