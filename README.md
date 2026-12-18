# JavaScript Event Loop

Small, runnable examples that show how the Node.js event loop orders synchronous code, the next tick queue, the microtask queue and the macrotask queue. Each example is a Markdown file with the code and a collapsed output, so you can predict the result before you expand it.

## Running the examples

Copy the code block from any example into a `.js` file and run it with [Node.js](https://nodejs.org/):

```
node example.js
```

- The examples use Node-only APIs (`process.nextTick`, `setImmediate`), so they won't run in a browser as written.
- The outputs were checked on Node.js 24. The behavior described in examples [8](08%20Async%20Timeout%20and%20Promise.md) and [12](12%20Async%20Timeout%20and%20Next%20Tick.md), where queues are emptied after every macrotask, applies to Node.js 11 and later.
- [Example 3](03%20Async%20Immediate%20and%20Timeout.md) can print its two lines in either order, which is the point of that example.

## What goes where: Sync, Microtask and Macrotask

### Synchronous (call stack)

Runs immediately, line by line, before anything else.

- Normal statements and function calls
- `console.log()`
- Variable assignments, loops, calculations
- The code inside a `new Promise((resolve, reject) => { ... })` executor
- The body of an `async` function, up to the first `await`

### Next tick queue (Node.js only)

A separate queue that Node empties before the promise microtask queue. It has the highest priority after the synchronous code.

- `process.nextTick()`

Calling `process.nextTick()` over and over can starve the rest of the event loop, because the queue must be empty before anything else runs.

### Microtask queue

Runs after the next tick queue is empty, and is emptied completely before the event loop moves on.

- `Promise.then()`, `.catch()` and `.finally()` callbacks
- Code after an `await` in an `async` function
- `queueMicrotask()`
- `MutationObserver` callbacks (browser only)

### Macrotask queue (event loop phases)

Runs one at a time, and the microtask queue is emptied between each one.

- `setTimeout()` and `setInterval()`
- `setImmediate()` (Node.js only)
- I/O callbacks, such as file reads and network responses
- UI events such as clicks (browser only)
- `MessageChannel` messages

### Order of execution

1. Synchronous code
2. `process.nextTick()` queue (Node.js)
3. Microtask queue (promises, `queueMicrotask`)
4. Macrotask: the next event loop phase (`setTimeout`, `setImmediate`, I/O)
5. Back to step 2 after every macrotask

## Event loop phases (Node.js)

The event loop is a loop that Node.js runs for as long as there is work left. Each turn goes through six phases in a fixed order. Each phase has its own queue of macrotask callbacks waiting to run.

```
   ┌──────────────────────────┐
┌─>│ 1. Timers                │  setTimeout, setInterval
│  └────────────┬─────────────┘
│  ┌────────────▼─────────────┐
│  │ 2. Pending callbacks     │  some system-level errors
│  └────────────┬─────────────┘
│  ┌────────────▼─────────────┐
│  │ 3. Idle, prepare         │  Node.js internals
│  └────────────┬─────────────┘
│  ┌────────────▼─────────────┐
│  │ 4. Poll                  │  I/O callbacks (files, network)
│  └────────────┬─────────────┘
│  ┌────────────▼─────────────┐
│  │ 5. Check                 │  setImmediate
│  └────────────┬─────────────┘
│  ┌────────────▼─────────────┐
│  │ 6. Close callbacks       │  socket.on("close")
│  └────────────┬─────────────┘
└───────────────┘  next turn
```

1. **Timers:** runs `setTimeout()` and `setInterval()` callbacks whose delay has passed. The delay is a minimum, not a guarantee, so a timer can run late if the loop is busy (see [example 15](15%20Async%20Blocking%20Loop.md)).
2. **Pending callbacks:** runs a few system-level callbacks deferred from the previous turn, such as certain TCP errors. You rarely deal with this phase directly.
3. **Idle, prepare:** used internally by Node.js.
4. **Poll:** the most important phase. It retrieves new I/O events and runs their callbacks, for example a finished file read. If nothing is queued and a `setImmediate()` is waiting, it moves on to the check phase. If nothing is waiting at all, it blocks here until new I/O arrives or a timer is due.
5. **Check:** runs `setImmediate()` callbacks. This phase comes right after poll.
6. **Close callbacks:** runs cleanup callbacks, for example `socket.on("close", ...)`.

A quick way to remember the order: **Timers, then I/O, then Immediate, then Close**.

### How the phases relate to the other queues

The phases only hold macrotasks. The next tick queue and the microtask queue are not phases. After every single callback, in any phase, Node empties the next tick queue first and then the microtask queue, before it runs the next callback.

```
Synchronous code finishes
  -> empty next tick queue -> empty microtask queue
  -> Timers phase
       run one timer callback  -> empty next tick -> empty microtasks
       run next timer callback -> empty next tick -> empty microtasks
  -> Poll phase                (same pattern after each callback)
  -> Check phase               (same pattern after each callback)
  -> Close callbacks
  -> next turn
```

Examples [8](08%20Async%20Timeout%20and%20Promise.md) and [12](12%20Async%20Timeout%20and%20Next%20Tick.md) show this: each timeout is followed by a full drain of both queues before the next timeout starts.

### Priority, highest first

1. Synchronous code
2. `process.nextTick()` queue
3. Microtask queue (promises, `queueMicrotask`, code after `await`)
4. Macrotask phases, in the fixed order above

The phase order is a rotation, not a strict ranking. After the close phase the loop goes back to timers. A timer that becomes ready while the loop is in the check phase waits for the next turn, and a timer only runs when its delay has passed. This is why [example 3](03%20Async%20Immediate%20and%20Timeout.md) can print in either order, and why [example 4](04%20Async%20Immediate%20and%20Timeout%20in%20IO.md) always prints `Immediate` first: inside an I/O callback the loop is in the poll phase, the check phase comes next, and the timers phase only comes round on the following turn. Inside a close callback (see [example 5](05%20Async%20Immediate%20and%20Timeout%20in%20Close.md)) the loop is in the last phase, so both callbacks wait for the next turn, where timers come first and the order is no longer guaranteed.

## Examples

Try to predict each output before you expand it.

1. [Synchronous code](01%20Synchronous.md)
2. [Asynchronous](02%20Asynchronous.md)
3. [Asynchronous Immediate vs Timeout](03%20Async%20Immediate%20and%20Timeout.md)
4. [Asynchronous Immediate vs Timeout (inside I/O callback)](04%20Async%20Immediate%20and%20Timeout%20in%20IO.md)
5. [Asynchronous Immediate vs Timeout (inside close callback)](05%20Async%20Immediate%20and%20Timeout%20in%20Close.md)
6. [Asynchronous Promise (MicroQueue)](06%20Async%20MicroQueue.md)
7. [Asynchronous Nested MicroQueue](07%20Async%20Nested%20MicroQueue.md)
8. [Asynchronous Timeouts with Promises](08%20Async%20Timeout%20and%20Promise.md)
9. [Asynchronous Next Tick Queue](09%20Async%20Next%20Tick%20Queue.md)
10. [Asynchronous Nested Next Tick](10%20Async%20Nested%20Next%20Tick.md)
11. [Asynchronous Next Tick inside Promise](11%20Async%20Next%20Tick%20inside%20Promise.md)
12. [Asynchronous Timeouts with Next Ticks](12%20Async%20Timeout%20and%20Next%20Tick.md)
13. [Asynchronous Async/Await](13%20Async%20Await.md)
14. [Asynchronous Promise Executor](14%20Async%20Promise%20Executor.md)
15. [Asynchronous Blocking the Loop](15%20Async%20Blocking%20Loop.md)
16. [Asynchronous Thread Pool](16%20Async%20Thread%20Pool.md)
17. [Asynchronous Thread Pool Size](17%20Async%20Thread%20Pool%20Size.md)
18. [Asynchronous Timer Delays](18%20Async%20Timer%20Delays.md)

## About this repository

The examples were written with the help of Claude (Anthropic) and reviewed and verified by the repository owner. The outputs were checked by running the code.

## References

- [The Node.js Event Loop, Timers, and process.nextTick()](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)

## License

[MIT](LICENSE)
