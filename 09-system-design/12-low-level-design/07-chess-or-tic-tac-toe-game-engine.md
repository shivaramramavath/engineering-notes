# Chess / Tic-Tac-Toe Game Engine (Low-Level Design)

> Extensible turn-based board game engine using Strategy (piece move validation & AI), Command (undo/redo), and State (game lifecycle) with turn serialization.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces, records, enums) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 25 minutes |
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
1. **Board & Pieces:** Support an $N \times N$ board (8x8 for Chess, 3x3 or $K \times K$ for Tic-Tac-Toe) with pluggable `Piece` types and `Color` (`WHITE`, `BLACK`).
2. **Move Validation:** Validate pseudo-legal movement (Knight L-shape, Bishop diagonals, clear path) and **king-safety** (cannot leave own King in check).
3. **Special Rules (Chess):** Castling, En Passant, Pawn Promotion, Check, Checkmate, Stalemate, and 50-move / Threefold Repetition draws.
4. **Undo / Redo & Replay:** Full move history (`MoveCommand`) supporting undo/redo and game replay from initial state.
5. **Time Control (Optional):** Per-player chess clock (`blitz`, `rapid`) with increment.

### Non-Functional & Unexpected-Traffic Requirements
1. **Strict Turn Serialization:** Out-of-turn or duplicate moves from network lag must be rejected atomically without corrupting board state.
2. **Spectator Isolation:** Unlimited spectators can read board state without blocking active players' moves.
3. **10x / 100x Burst (Tournament / Simultaneous Live Broadcast):**
   - **Spectator Fan-Out:** Publish immutable `BoardSnapshot`s to spectators on move commit rather than letting 10,000 spectator reads contend on the game lock.
   - **AI / Bot Search Budget:** Bound minimax/alpha-beta search depth or time (`maxSearchMs`) so a spike in bot games does not exhaust worker threads.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class Game {
        -String gameId
        -Board board
        -Player[] players
        -int turnIndex
        -GameStatus status
        -Deque~MoveRecord~ history
        +makeMove(String playerId, Move) MoveResult
        +undoLastMove()
    }
    class Board {
        -int size
        -Cell[][] grid
        +getPiece(Position) Piece
        +applyMove(MoveRecord)
        +revertMove(MoveRecord)
        +snapshot() BoardSnapshot
    }
    class Piece {
        <<abstract>>
        -Color color
        -MoveValidator validator
        +canMove(Board, Position from, Position to) boolean
    }
    class MoveValidator {
        <<interface>>
        +isPseudoLegal(Board, Position from, Position to) boolean
    }
    class GameRuleEngine {
        <<interface>>
        +isLegalMove(Board, Color, Move) boolean
        +evaluateStatus(Board, Color nextTurn) GameStatus
    }
    class Player {
        -String id
        -Color color
        -MoveStrategy strategy
    }

    Game *-- Board
    Game --> GameRuleEngine
    Game o-- Player
    Board o-- Piece
    Piece --> MoveValidator
```

*Legend:* `Game` coordinates turns, `GameStatus`, and `MoveRecord` history; `Board` owns piece placement; `Piece` delegates geometry to `MoveValidator`, while `GameRuleEngine` enforces global rules (check, checkmate, stalemate).

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum Color { WHITE, BLACK }
public enum GameStatus { IN_PROGRESS, CHECK, CHECKMATE, STALEMATE, DRAW, RESIGNED }

public record Position(int row, int col) {
    public boolean inBounds(int size) {
        return row >= 0 && row < size && col >= 0 && col < size;
    }
}

public record Move(Position from, Position to, PieceType promotionType) {}

public record MoveRecord(
    Move move, Piece movedPiece, Piece capturedPiece,
    boolean wasFirstMove, String previousCastlingRights
) {}

public interface MoveValidator {
    boolean isPseudoLegal(Board board, Position from, Position to, Color color);
}

public interface GameRuleEngine {
    boolean isLegalMove(Board board, Color turn, Move move);
    GameStatus evaluateStatus(Board board, Color nextTurn);
}
```

---

## 4. Design Patterns Used & Why

| Pattern | Where Applied | Why It Fits |
| :--- | :--- | :--- |
| **Strategy** | `MoveValidator` (per piece) & `MoveStrategy` (Human vs. Minimax AI) | Separates movement geometry from `Piece` subclasses and allows swapping Human/Bot players seamlessly. |
| **Command** | `MoveRecord` stored in `Deque<MoveRecord>` | Encapsulates every state delta (moved piece, captured piece, castling flags) for $O(1)$ `undo()` and replay. |
| **State** | `GameStatus` (`IN_PROGRESS`, `CHECK`, `CHECKMATE`, `DRAW`) | Guards `makeMove()` so moves after terminal states (`CHECKMATE` / `RESIGNED`) are rejected immediately. |
| **Observer** | `GameEventListener` (`onMoveCommitted`, `onGameOver`) | Decouples UI, PGN logger, and spectator broadcast from core game logic. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    actor Player
    participant Game
    participant Rules as GameRuleEngine
    participant Board
    participant Obs as GameEventListener

    Player->>Game: makeMove(playerId, move)
    Game->>Game: lock & verify turn + IN_PROGRESS
    Game->>Rules: isLegalMove(board, color, move)
    Rules->>Board: simulate move & check isKingInCheck
    alt illegal move
        Game-->>Player: reject(IllegalMoveException)
    else legal move
        Game->>Board: applyMove(moveRecord)
        Game->>Rules: evaluateStatus(board, opponent)
        Game->>Board: snapshot()
        Game-->>Obs: notifyMoveCommitted(snapshot)
        Game-->>Player: MoveResult(status, snapshot)
    end
```

---

## 6. Core Algorithms (Pseudocode / Java)

### King-Safety Check & Checkmate Detection (Chess)
A move is **legal** if and only if it is pseudo-legal *and* does not leave the moving player's King attacked:
```java
public boolean isLegalMove(Board board, Color turn, Move move) {
    Piece p = board.getPiece(move.from());
    if (p == null || p.color() != turn) return false;
    if (!p.validator().isPseudoLegal(board, move.from(), move.to(), turn)) return false;

    MoveRecord rec = board.applyTemporary(move);
    boolean kingSafe = !isKingAttacked(board, turn);
    board.revertMove(rec);
    return kingSafe;
}
```
**Checkmate vs. Stalemate:** For `nextTurn`, scan all pieces of `nextTurn` and check if *any* legal move exists.
- If `hasLegalMove == false` and `isKingAttacked(nextTurn)` -> `CHECKMATE`.
- If `hasLegalMove == false` and `!isKingAttacked(nextTurn)` -> `STALEMATE`.

### $O(1)$ Win Detection for Tic-Tac-Toe ($N \times N$)
Instead of scanning the board on every move ($O(N^2)$), maintain integer counters: `rowCount[N]`, `colCount[N]`, `diagCount`, `antiDiagCount` (`+1` for `X`, `-1` for `O`). A player wins immediately when `Math.abs(counter) == N`.

---

## 7. Extension Points

1. **Variant Rules (`Chess960`, `3-Check`):** Swap `GameRuleEngine` and `BoardInitializer` without touching `Game` or `Board`.
2. **AI Bot (`MinimaxStrategy`):** Implement `MoveStrategy` with Alpha-Beta pruning and transposition table (`Zobrist hashing`).
3. **PGN / FEN Serialization:** Add `BoardSerializer` to import/export standard FEN strings for instant position setup and threefold-repetition detection.

---

## 8. Concurrency & Thread-Safety Considerations

- **Per-Game `ReentrantLock`:** Each `Game` instance has its own lock. Thousands of concurrent games run in parallel with zero cross-game contention.
- **Turn-Token / Sequence Number (Idempotency):** Accept `expectedPly` (move number) in `makeMove(playerId, move, expectedPly)`. If a player double-clicks or a client retries, the stale `expectedPly` is rejected cleanly.
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **Spectator Stampede (World Championship Live Game):** Never acquire `gameLock` on spectator reads. Publish an immutable `volatile BoardSnapshot` reference after each move; 100,000 spectators read the `volatile` reference lock-free.
  - **Premature / Bot Flood:** Enforce per-player move rate limits and cap AI search threads in a dedicated bounded `ExecutorService` so bot games cannot starve human move validation.

---

## 9. Test Cases

1. **Illegal Self-Check:** Moving a pinned Bishop that exposes the King to a Rook is rejected by `isLegalMove`.
2. **Special Moves:** Castling through check is rejected; En Passant removes the adjacent pawn; Pawn reaching rank 8 promotes to Queen/Knight.
3. **Undo Integrity:** Execute capture + promotion -> `undoLastMove()` restores both the pawn and the captured piece, plus previous turn.
4. **Concurrent Double-Move:** Two threads submit moves for the same `expectedPly` -> exactly one succeeds; the second fails with `StaleTurnException`.

---

## 10. Interview Follow-Ups

<details>
<summary>1. How do you detect Threefold Repetition efficiently?</summary>

Maintain a **Zobrist hash** (64-bit XOR of piece-square random keys + turn + castling + en-passant) updated incrementally in $O(1)$ per move, and count occurrences in a `Map<Long, Integer>` on `Game`.

</details>

<details>
<summary>2. How would you generalize this engine to support both Chess and Tic-Tac-Toe?</summary>

Keep `Game`, `Board`, `Player`, and `GameRuleEngine` generic. Tic-Tac-Toe uses a `3x3` `Board`, a single `MarkPiece`, and `TicTacToeRuleEngine` ($O(1)$ row/col/diag counters), while Chess uses `8x8` and `ChessRuleEngine`.

</details>

<details>
<summary>3. Why use `applyTemporary` + `revertMove` instead of deep-cloning the `Board` for every legal-move check?</summary>

During checkmate detection, `evaluateStatus` tests ~30–50 candidate moves. Deep-cloning an 8x8 array 50 times per ply creates unnecessary GC pressure; mutating and reverting a `MoveRecord` in-place under the game lock is zero-allocation.

</details>

<details>
<summary>4. How do you handle chess clock timeouts accurately without a thread per game?</summary>

Store `lastMoveTimestampNanos` and `remainingNanos[2]` on `Game`. Deduct elapsed time lazily on `makeMove()`, and use a single shared `HashedWheelTimer` / `DelayQueue` to trigger timeout checks only when a player's remaining time expires.

</details>

<details>
<summary>5. What if two players resign or offer a draw at the exact same millisecond?</summary>

Both actions acquire `gameLock`, check `status == IN_PROGRESS`, and transition `status` atomically. Whichever acquires the lock first wins; the second sees a terminal state and becomes a no-op.

</details>

---

**Navigation:** [Prev: 06 Splitwise Expense Sharing](./06-splitwise-expense-sharing.md) | [Module Index](./README.md) | [Next: 08 Movie Ticket Booking Concurrency](./08-movie-ticket-booking-concurrency.md)
