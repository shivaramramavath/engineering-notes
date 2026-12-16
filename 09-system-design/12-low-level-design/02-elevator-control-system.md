# Elevator Control System (Low-Level Design)

> Multi-car elevator bank controller using State, Strategy (LOOK/SCAN scheduling), and Command patterns with thread-safe request dispatching.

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
1. **Multiple Cars & Floors:** $N$ elevators serving floors $0 \dots F-1$.
2. **External (Hall) Requests:** Up/Down buttons on each floor (`ExternalRequest(floor, direction)`).
3. **Internal (Cabin) Requests:** Floor buttons inside each car (`InternalRequest(elevatorId, targetFloor)`).
4. **Movement & Doors:** Each elevator tracks `currentFloor`, `direction` (`UP`, `DOWN`, `IDLE`), and `doorState` (`OPEN`, `CLOSED`), plus `MAINTENANCE` mode.
5. **Capacity & Overload:** Track current passenger weight/count; refuse to close doors if overloaded.

### Non-Functional & Unexpected-Traffic Requirements
1. **No Starvation:** Requests in the opposite direction must eventually be served (LOOK/SCAN guarantees bounded wait).
2. **Thread-Safe Dispatch:** Concurrent button presses from 50 floors must not corrupt car stop-sets or drop requests.
3. **10x / 100x Burst (9:00 AM Lobby Rush / Fire-Drill Evacuation):** Deduplicate repeated button presses on the same floor/direction (idempotent stop sets), and support peak-hour **Zoning / Lobby-Return** scheduling without O(N!) search.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class ElevatorController {
        -List~ElevatorCar~ cars
        -DispatchStrategy dispatchStrategy
        +submitHallRequest(int floor, Direction)
        +submitCabinRequest(int carId, int floor)
        +stepAll()
    }
    class ElevatorCar {
        -int id
        -int currentFloor
        -Direction direction
        -DoorState doorState
        -TreeSet~Integer~ upStops
        -TreeSet~Integer~ downStops
        +addStop(int floor)
        +step()
    }
    class DispatchStrategy {
        <<interface>>
        +selectCar(List~ElevatorCar~, HallRequest) Optional~ElevatorCar~
    }
    class LookDispatchStrategy {
        +selectCar(List~ElevatorCar~, HallRequest) Optional~ElevatorCar~
    }
    class HallRequest {
        -int floor
        -Direction direction
    }
    class DisplayObserver {
        <<interface>>
        +onFloorChanged(int carId, int floor, Direction)
    }

    ElevatorController "1" o-- "*" ElevatorCar
    ElevatorController --> DispatchStrategy
    DispatchStrategy <|.. LookDispatchStrategy
    ElevatorController ..> HallRequest
    ElevatorCar --> DisplayObserver : notifies
```

*Legend: `ElevatorController` routes hall requests via `DispatchStrategy`; each `ElevatorCar` executes the LOOK algorithm independently using ordered `upStops` and `downStops`.*

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum Direction { UP, DOWN, IDLE }
public enum DoorState { OPEN, CLOSED }
public enum CarMode { NORMAL, MAINTENANCE, EMERGENCY }

public record HallRequest(int floor, Direction direction) {}

public interface DispatchStrategy {
    Optional<ElevatorCar> selectCar(List<ElevatorCar> cars, HallRequest request);
}

public interface ElevatorState {
    void step(ElevatorCar car);
    void addStop(ElevatorCar car, int floor);
}

public interface FloorDisplayListener {
    void onCarMoved(int carId, int floor, Direction direction, DoorState door);
}
```

---

## 4. Design Patterns Used & Why

| Pattern | Applied To | Why (and Link to [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md)) |
| :--- | :--- | :--- |
| **Strategy** | `DispatchStrategy` (`NearestLookStrategy`, `ZoneDispatchStrategy`, `LeastLoadedStrategy`) | Satisfies **OCP**: swap scheduling policies for morning rush vs off-peak without altering `ElevatorCar`. |
| **State** | `ElevatorState` (`IdleState`, `MovingUpState`, `MovingDownState`, `MaintenanceState`) | Prevents invalid transitions (e.g., moving while `DOOR_OPEN` or accepting hall calls in `MAINTENANCE`). |
| **Command** | `HallRequest` / `CabinRequest` queued to dispatcher | Decouples physical button press from execution timing and enables request logging/replay. |
| **Observer** | `FloorDisplayListener` | Updates lobby/cabin displays without coupling hardware I/O to movement logic. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    participant User as Passenger
    participant Ctrl as ElevatorController
    participant Strat as LookDispatchStrategy
    participant Car as ElevatorCar

    User->>Ctrl: submitHallRequest(floor=5, UP)
    Ctrl->>Strat: selectCar(cars, req)
    Strat-->>Ctrl: Car#2 (moving UP at floor 2)
    Ctrl->>Car: addStop(5)
    loop Simulation / Hardware Tick
        Car->>Car: step() -> floor 3 -> 4 -> 5
        Car->>Car: openDoor(), remove 5 from upStops
    end
```

*Legend: `selectCar` reads immutable/locked car snapshots to score candidates; `addStop(5)` inserts into `upStops` idempotently.*

---

## 6. Core Algorithms (Pseudocode / Java)

### LOOK Algorithm (Per-Car Movement)
Unlike naive SCAN (which travels all the way to floor $F-1$ even with no requests), **LOOK** reverses as soon as there are no further requests in the current direction:

```java
// Inside ElevatorCar (guarded by carLock)
public void step() {
    if (mode != CarMode.NORMAL) return;
    if (doorState == DoorState.OPEN) {
        doorState = DoorState.CLOSED;
        return;
    }
    if (direction == Direction.UP) {
        Integer next = upStops.ceiling(currentFloor);
        if (next != null) {
            moveToward(next); // currentFloor++ ; if reached, openDoor & upStops.remove(next)
        } else if (!downStops.isEmpty()) {
            direction = Direction.DOWN;
        } else {
            direction = Direction.IDLE;
        }
    } else if (direction == Direction.DOWN) {
        Integer next = downStops.floor(currentFloor);
        if (next != null) {
            moveToward(next);
        } else if (!upStops.isEmpty()) {
            direction = Direction.UP;
        } else {
            direction = Direction.IDLE;
        }
    } else { // IDLE
        if (!upStops.isEmpty()) direction = Direction.UP;
        else if (!downStops.isEmpty()) direction = Direction.DOWN;
    }
}
```

### Multi-Car Scoring (`LookDispatchStrategy`)
Score each `NORMAL`, non-full car for `HallRequest(reqFloor, reqDir)`:
- **Best (Cost = $|f - \text{reqFloor}|$):** Car is `IDLE`, or moving toward `reqFloor` in the **same** direction (`reqDir == carDir`).
- **Penalty (+2 * maxFloors):** Car is moving toward `reqFloor` in the **opposite** direction, or moving away (must finish current sweep first).

---

## 7. Extension Points

1. **Destination Dispatch (Smart Elevators):** Passengers enter target floor in the lobby; `DispatchStrategy` groups passengers going to similar floors into the same car to reduce stops.
2. **Express / VIP Mode:** Add `PriorityCarFilter` or `EmergencyState` that clears `upStops`/`downStops` and routes directly to lobby.
3. **Energy-Saving Idle:** After 5 minutes `IDLE`, move car to high-demand zones (e.g., Lobby in morning, Top floors in evening).

---

## 8. Concurrency & Thread-Safety Considerations

- **Per-Car Locking (`ReentrantLock`):** Each `ElevatorCar` has its own lock. `step()` on Car 1 never blocks `addStop()` on Car 2.
- **Snapshot Scoring in Dispatcher:** `DispatchStrategy` reads a lightweight immutable `CarSnapshot(id, floor, dir, load, mode)` so it does not hold multiple car locks simultaneously (zero deadlock risk).
- **Idempotent Stop Sets:** `TreeSet<Integer>` automatically deduplicates 100 passengers mashing the "UP" button on Floor 1.
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **Morning Lobby Spike:** If all cars are `FULL` (`load >= maxCapacity`), `selectCar` skips full cars and queues the `HallRequest` in a bounded pending queue (`LinkedBlockingQueue`) rather than assigning a car that cannot board anyone.
  - **Button-Mash Storm:** Deduplicate pending `HallRequest(floor, direction)` in a `ConcurrentHashMap.newKeySet()` so repeated presses cost $O(1)$ and never grow memory.

---

## 9. Test Cases

1. **LOOK Reversal:** Car at floor 3 moving `UP` with stops `[5, 2]` -> visits `5` first, reverses to `DOWN`, visits `2`, becomes `IDLE` (does not visit top floor `10`).
2. **Same-Direction Intercept:** Car 1 at floor 2 moving `UP` to `8`; `HallRequest(5, UP)` arrives -> assigned to Car 1, not an `IDLE` car at floor 9.
3. **Maintenance Isolation:** Car set to `MAINTENANCE` is excluded by `DispatchStrategy` and refuses new `addStop()`.
4. **Concurrent Button Presses:** 50 threads submit `HallRequest(1, UP)` and `CabinRequest(car0, 7)` simultaneously -> no `ConcurrentModificationException`, stop sets remain consistent.

---

## 10. Interview Follow-Ups

<details>
<summary>1. What is the difference between SCAN, LOOK, and SSTF (Shortest Seek Time First)?</summary>

- **SSTF** always picks the closest floor, which can **starve** distant floors during heavy mid-building traffic.
- **SCAN** sweeps from bottom to top and back, touching extremes even with no requests.
- **LOOK** sweeps like SCAN (starvation-free) but reverses as soon as no stops remain ahead, saving wasted travel.

</details>

<details>
<summary>2. What if a passenger presses Floor 3 inside the car right as the car passes Floor 3?</summary>

In real hardware, braking distance requires a **commit point** (e.g., 1 floor ahead). If `reqFloor == currentFloor` while moving, insert into the *reverse* direction set (`downStops` if moving `UP`) so the car serves it safely on the return pass rather than slamming brakes.

</details>

<details>
<summary>3. How do you handle a car reaching weight capacity before picking up a hall call?</summary>

If `car.isFull()`, the car skips `HallRequest` stops (only serving `cabinStops`) and notifies `ElevatorController` to re-dispatch the skipped `HallRequest` to another car.

</details>

<details>
<summary>4. How would you prevent all 4 elevators from clustering at Floor 1?</summary>

Use **zoning** in `IdleState`: when idle, distribute cars across static/dynamic rest zones (e.g., Floor 1, Floor 10, Floor 20) based on time-of-day demand.

</details>

<details>
<summary>5. How do you test elevator timing deterministically?</summary>

Drive `step()` via an explicit simulation tick or injected `ScheduledExecutorService` / `Clock` interface rather than `Thread.sleep()` inside `ElevatorCar`.

</details>

---

**Navigation:** [Prev: 01 Parking Lot System](./01-parking-lot-system.md) | [Module Index](./README.md) | [Next: 03 Vending Machine (State Pattern)](./03-vending-machine-state-pattern.md)
