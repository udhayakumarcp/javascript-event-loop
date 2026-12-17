# JavaScript Event Loop

Small, runnable examples that show how the Node.js event loop orders synchronous code, the next tick queue, the microtask queue and the macrotask queue. Each example is a Markdown file with the code and a collapsed output, so you can predict the result before you expand it.

## Running the examples

Copy the code block from any example into a `.js` file and run it with [Node.js](https://nodejs.org/):

```
node example.js
```

- The examples use Node-only APIs (`process.nextTick`, `setImmediate`), so they won't run in a browser as written.
- The outputs were checked on Node.js 24. The behavior described in examples 7 and 11, where queues are emptied after every macrotask, applies to Node.js 11 and later.
- Example 3 can print its two lines in either order, which is the point of that example.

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

Each turn of the loop goes through these phases in order. The next tick and microtask queues are emptied after every callback, so they run between all of them.

1. **Timers:** `setTimeout()` and `setInterval()` callbacks whose time has come
2. **Pending callbacks:** some system-level callbacks, such as certain TCP errors
3. **Idle, prepare:** used internally by Node.js
4. **Poll:** retrieves new I/O events and runs their callbacks
5. **Check:** `setImmediate()` callbacks
6. **Close callbacks:** for example `socket.on("close", ...)`

## Examples

Try to predict each output before you expand it.

1. [Synchronous code](01%20Synchronous.md)
2. [Asynchronous](02%20Asynchronous.md)
3. [Asynchronous Immediate vs Timeout](03%20Async%20Immediate%20and%20Timeout.md)
4. [Asynchronous Immediate vs Timeout (inside I/O callback)](04%20Async%20Immediate%20and%20Timeout%20in%20IO.md)
5. [Asynchronous Promise (MicroQueue)](05%20Async%20MicroQueue.md)
6. [Asynchronous Nested MicroQueue](06%20Async%20Nested%20MicroQueue.md)
7. [Asynchronous Timeouts with Promises](07%20Async%20Timeout%20and%20Promise.md)
8. [Asynchronous Next Tick Queue](08%20Async%20Next%20Tick%20Queue.md)
9. [Asynchronous Nested Next Tick](09%20Async%20Nested%20Next%20Tick.md)
10. [Asynchronous Next Tick inside Promise](10%20Async%20Next%20Tick%20inside%20Promise.md)
11. [Asynchronous Timeouts with Next Ticks](11%20Async%20Timeout%20and%20Next%20Tick.md)
12. [Asynchronous Async/Await](12%20Async%20Await.md)
13. [Asynchronous Promise Executor](13%20Async%20Promise%20Executor.md)
14. [Asynchronous Blocking the Loop](14%20Async%20Blocking%20Loop.md)

## About this repository

The examples were written with the help of Claude (Anthropic) and reviewed and verified by the repository owner. The outputs were checked by running the code.

## References

- [The Node.js Event Loop, Timers, and process.nextTick()](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick)

## License

[MIT](LICENSE)
