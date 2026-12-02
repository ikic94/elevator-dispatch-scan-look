# Design Elevator System LLD: Which Car Answers a Hall Call? SCAN or LOOK? Plus the Gaps a Staff Engineer Would Flag in Your Code

Two decisions decide whether you pass or fail this question. First, **which car** answers a hall call, and that belongs to a central controller backed by a pluggable dispatch strategy. Second, **in what order** a car serves its stops, and that belongs to the car itself, running a LOOK schedule. Candidates who model an elevator as "a list of floors to visit in press order" produce a car that zig-zags from floor 9 to 1 to 8, and that is exactly the failure interviewers watch for. This walkthrough covers the two request types, the LOOK vs SCAN call you need to make, a concrete dispatch cost function, the patterns worth naming, and the code review points that separate a hire from a strong hire. At the end: a 90-minute plan and where to practice.

> **Quick take:** if you want a structured track for this and similar LLD rounds, AlgoMonster's Pro plans include a dedicated Low-Level Design course alongside ~48 coding templates, and Lifetime costs $189 one-time, or $170.10 with the code LEARNPATTERNS at checkout. 👉 check AlgoMonster's current plans

## AlgoMonster plans at a glance

| Plan | What you get | Price | Billing | Link |
| --- | --- | --- | --- | --- |
| Free tier | Limited content access, limited AI usage | $0 | — | [start with the free tier](https://algo.monster/subscribe?fpr=li69) |
| Pro Annual | Full Pro content: Core Patterns, Company Question Banks, AI Coding Interviews, **Low-Level Design**, Foundation, LLM Fundamentals, Agentic Workflows | $99/yr | Annual | [open Pro Annual](https://algo.monster/subscribe?fpr=li69) |
| Pro Lifetime | Same full Pro content, free updates to that content, yours permanently | $189 one-time; $170.10 with code LEARNPATTERNS | One-time | [get Pro Lifetime with LEARNPATTERNS](https://algo.monster/special-offer?fpr=li69) |

Two fine-print items worth knowing before you buy. Specialized courses built with external partners, such as Quant SWE Interview Prep, are sold separately from Pro. And per third-party reviews, AlgoMonster's design coverage is a low-level design add-on; it does not include separate OOD or SQL courses, which matters if your loop tests those.

## Requirements and the clarifying questions to ask first

The classic spec (GeeksforGeeks' version) gives you concrete numbers to anchor on: 3 elevator cars, a building of up to 15 floors, elevators that move up, down, or sit idle, doors that open only when the elevator is idle and not in motion, up/down buttons on every floor, a full panel inside each car, internal and external displays showing floor and direction, and a capacity of **8 people or 680 kg**. Other versions of the prompt, like the 10-floor two-car variant used in system-design-mastery's tutorial, are smaller but identical in shape.

Before writing a line, ask these. They cost you two minutes and prevent the most expensive mistakes:

- "What's the dispatch goal, minimizing average wait time, minimizing max wait time (fairness/no starvation), or energy usage?"
- "Do we need special modes: capacity or weight limits, express floors, fire/emergency recall, maintenance/out-of-service?"
- "Who picks the car for a hall call?" (A central controller; car calls go to that car only.)
- "How does time move?" (Your choice; a `tick()` where each car moves one floor or opens/closes doors works well.)

Naming your out-of-scope list explicitly, weight sensors, persistence, real distributed locking, scores as much as naming what you build. It shows you understand the full problem space while solving a slice of it.

## Two request types, two different rules

Everything downstream depends on getting this split right.

**Hall call (external).** A passenger on a floor presses UP or DOWN. The floor and direction are all that matter; the passenger has no opinion about which car arrives. The controller owns this request.

**Car call (internal).** A rider inside presses a target floor. This request is bound to that specific elevator; it must carry the elevator id and go nowhere else.

The subtle part is direction semantics. A person waiting on a floor wants to go one way, so a car passing the other way shouldn't stop for them. A rider inside wants the car to stop at their floor regardless of direction. The clean encoding: each car maintains `stops: map[floor] -> set of directions`, where hall calls store UP or DOWN and car calls store IDLE. That is what lets a car going up pass floor 5 where someone pressed DOWN, and pick them up on the way back.

One more rule: pressing an already-lit button has no effect. Deduplicate hall calls across all cars. Making `Request` an immutable value object with value-based equality makes this deduplication almost free.

## Scheduling: FIFO fails, SCAN and LOOK differ at the turnaround

The naive approach serves stops in the order they were pressed. Watch it fail: a car at floor 5 receives calls for 9, then 1, then 8, and drives 4 up, 8 down, 7 up. **19 floors of travel** for what a sweeping car does in 12. This is the "zig-zag from 9 to 1 to 8" answer interviewers flag immediately.

SCAN and LOOK both keep a car moving in one direction and serve stops in floor order before reversing, so riders aren't carried past their floor and back. The difference is where the car turns:

- **SCAN** (the classic "elevator" algorithm) runs all the way to the top or bottom floor before reversing, even if nobody asked to go there.
- **LOOK** turns at the last requested stop. That car at floor 5 going up with calls for 9, 1, and 8 serves 8, 9, then 1: **12 floors, not 19**.

LOOK is the practical choice and the one most strong answers build.

A naming trap worth flagging: several popular walkthroughs label their algorithm SCAN while the code actually implements LOOK. Their `step()` clears requests in the current direction, and when that queue empties it pivots if opposite-direction requests exist, in other words, it reverses at the last pending floor, not at the building's end. If an interviewer asks "is that SCAN or LOOK?", saying LOOK with that reasoning earns more than repeating the label.

The LOOK tick, in precise order (this ordering is what makes the simulation deterministic and unit-testable):

1. If the pending set is empty, go IDLE.
2. Serve the current floor if it has a matching request: build the pickup matching the current direction and any destination for this floor, remove them from the set, and stop here for this tick. Arriving and moving are mutually exclusive within one tick.
3. If nothing remains ahead in the current direction, reverse. The reversal itself doesn't consume a movement tick.
4. Otherwise, move one floor.

Explicit `step()` ticking with no timers, randomness, or I/O means the same input sequence always produces the same outcome, which makes testing trivial. By contrast, a `move()` implementation that pulls targets off a FIFO queue one at a time is the anti-pattern here; use it only as a foil in your explanation, never as your design.

## Dispatch strategy: a cost function you can write from memory

The controller delegates car selection to a strategy interface, roughly `Elevator selectElevator(List<Elevator> elevators, Request request)`. A concrete cost function that works well in interviews:


cost(car, request):
    if car is IDLE:
        return |car.floor - request.floor|
    if car is UP and request is UP and request.floor >= car.floor:
        return request.floor - car.floor        # same direction, on the way
    if car is DOWN and request is DOWN and request.floor <= car.floor:
        return car.floor - request.floor
    return |car.floor - request.floor| + 100    # wrong direction: large penalty


The `+100` penalty is the whole trick: it makes an off-direction car strictly worse than any car that can serve the call on its current sweep, without special-casing.

This strategy pattern is exactly why the design stays flexible. Nearest-idle, first-come-first-served, and LOOK-optimized dispatchers all implement the same interface, and peak-hour zoning or an express car become new strategies rather than surgery on the controller.

One subtlety worth raising unprompted: a purely distance-based cost function doesn't check whether the nearest pending request is a pickup-up or pickup-down call. In a rare case, say the only pending call is a pickup-down at a floor above the car, the car commits to UP, arrives, finds the pickup type doesn't match, immediately reverses, and services it one tick later. Correctness survives because the LOOK loop self-corrects, but you burned a tick. Naming this and sketching the fix is a strong "what would you change" answer.

For scale context: real buildings run an Elevator Group Control System, with Destination Control System-style coordination for multiple cars, and research-grade approaches using genetic algorithms or simulated annealing. Mention these as extensions; don't implement them in a 90-minute round. And note that some widely-read tutorials describe a "smart dispatch system" in their requirements but leave the actual selection as a TODO stub in code, so don't cite them as working dispatch implementations.

## Design patterns: where each one earns its place

| Pattern | Where | Why it's worth naming |
| --- | --- | --- |
| Strategy | `DispatchStrategy` / cost-based dispatcher | Dispatch rules change with the building; each rule is a new strategy. |
| State (as an enum) | Direction + doors_open drive `step()` | With a handful of states an enum is enough; graduate to the full State pattern (UpState/DownState/IdleState classes) when states multiply, e.g. a building-wide fire mode. |
| Observer | Listeners on the controller | Floor displays, dashboards, and loggers subscribe to events; the car doesn't know who's watching. |
| Command (light) | `HallCall` as a value object | A request becomes data that can be queued, deduplicated, logged, and replayed. |
| Singleton | Central controller | One coordinator for the fleet; double-checked locking if you need lazy init in Java. |
| Facade | Controller's two public methods | Request intake and `tick()` hide fleet management and dispatch from callers. |
| Value object | Immutable `Request(floor, type)` | Value-based equality enables deduplication. |

Honesty matters here. Some implementations bolt the full Command pattern onto every button and then admit in the same breath that it might be too much. The light version, a value object representing a call, gets you the same testability without the ceremony. Similarly, State and Observer are frequently listed as extension directions rather than day-one requirements; knowing which patterns are load-bearing and which are decoration reads as senior judgment.

## Class design that survives follow-ups

A core set that holds up:

- `ElevatorController`: holds the fleet, accepts hall calls and car calls, delegates hall-call routing to a `DispatchStrategy`, runs `tick()`, notifies listeners after releasing its lock.
- `Elevator`: id, current floor, direction, doors-open flag, `stops` map, `addStop()`, `step()`.
- `HallCall(floor, direction)` and `CarCall(elevatorId, floor)`.
- `Direction(UP, DOWN, IDLE)`, `ElevatorState(IDLE, MOVING, MAINTENANCE)`.
- `DispatchStrategy` + a concrete cost-based implementation.
- `Listener.on_event(car_id, floor, event)` for displays.

Capacity is a common follow-up, so having it in the model helps: some Java implementations carry `maxLoad = 680` with `addLoad()`/`removeLoad()` that trigger and release an overload alarm, plus `emergencyStop()` and maintenance enter/exit that notify observers of state changes. Concurrency handling to state out loud: one lock in the controller guards every mutation of a car's stops and every `step()`; tick collects events under the lock and notifies displays afterwards, because a slow display must not freeze the building.

## What a staff engineer would flag in most submitted code

This section is the difference between a pass and a "strong hire" signal. Five recurring gaps:

1. **Car calls are often unimplemented.** In one complete TypeScript reference solution, `RequestType.DESTINATION` exists in the domain model and `Elevator.step()` knows how to clear one, but nothing external ever constructs it. Fix sketch: an `addDestination(elevatorId, floor)` method on the controller that forwards to `Elevator.addRequest(new Request(floor, RequestType.DESTINATION))`.
2. **O(n) scans where a Map gives O(1).** JS sets dedupe by reference, so `hasRequest`/`removeRequest` walk the whole set. Keying a `Map` by a composite like `${floor}:${type}` fixes it. Harmless at 10 floors, but say "wouldn't do this at scale" out loud.
3. **Hardcoded bounds.** Floor ranges duplicated as magic numbers in two places, fleet size baked into the constructor. Both should be constructor parameters.
4. **readonly array vs immutable elements.** `getElevators(): readonly Elevator[]` prevents array mutation but the elements remain mutable. Knowing the distinction is the point.
5. **No concurrency story.** Single-threaded synchronous ticking is the right scope for the exercise, but declare it explicitly rather than letting the interviewer assume you forgot.

Also name the non-functional properties you're getting for free: the LOOK sweep guarantees every accepted request is eventually serviced (no starvation), a 3-tier greedy heuristic approximates efficiency without claiming global optimality, and determinism comes from the explicit tick.

## The 90-minute plan

- **0–10:** Clarify hall vs car calls, how time advances, what the controller decides, what's out of scope.
- **10–25:** Class design plus the two decisions: which car (dispatch), which order (per-car schedule).
- **25–55:** The `Elevator` and its LOOK schedule. Get one car right before adding a second; you can test a single car's schedule with no controller at all.
- **55–70:** Dispatch strategy and the controller.
- **70–80:** A scripted morning: calls, ticks, printed events showing cars landing on calls already heading their way.
- **80–90:** Follow-ups: capacity, maintenance mode, peak-hour zoning, emergency stop.

## FAQ

**How many elevators and floors should I design for?** A common baseline is 3 elevators serving up to 15 floors (GeeksforGeeks' spec). Better: make it N floors and M elevators configurable from the start, since "customizable scale" is a stated requirement in most versions.

**SCAN or LOOK?** LOOK. Same sweeping behavior, but it turns at the last requested stop instead of riding to the building's end, and it saves measurable travel (12 floors vs 19 in the standard example).

**Do I need the Command pattern for buttons?** No. A `HallCall` value object gives you queuing, deduplication, and replayability without wrapping every button press in a command class.

**Where do you actually practice LLD rounds?** Reading walkthroughs is step one; step two is doing machine-coding problems against a clock. AlgoMonster's Pro plans include a Low-Level Design course built for exactly these non-algorithm rounds, alongside its pattern-template system (roughly 48 reusable templates, a decision flowchart, and a curated 300-problem set that each reinforce a pattern). The Lifetime plan is $189 one-time, and the current offer page lists code LEARNPATTERNS for 10% off, bringing it to $170.10. If you also need OOD or SQL coverage, some third-party reviewers point out AlgoMonster doesn't offer separate courses in those, and a few competing prep sites cover all four question types (one is even free through 2027), so check your loop's full round list before committing. 👉 see what's inside AlgoMonster Pro

## Which plan makes sense for you

If your interview is within a couple of months and AlgoMonster's pattern approach clicks for you, Pro Annual at $99 covers it. If you expect to be job-hunting again over a multi-year career, or you know you'll want the LLD and AI-interview content refreshed over time, Lifetime pays for itself against a second year, and **LEARNPATTERNS at checkout takes it from $189 to $170.10**. Before you pay: confirm the annual price on the checkout page (it's the figure currently listed across reviews, but pages change), and note that partner-built courses like Quant SWE prep bill separately. 👉 open the special offer page and apply LEARNPATTERNS
