# Asynchronous Next Tick Queue

In Node.js, the next tick queue (`process.nextTick()`) has the highest priority of the three async queues. It is always emptied before the other two: the microtask queue (promises) and the macrotask queue (timers, `setImmediate`, I/O).

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

Promise.resolve().then(() => {
  console.log("Promise");
});

process.nextTick(() => {
  console.log("Next Tick");
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
Next Tick
Promise
Immediate
```

> Note: once the synchronous code finishes, the next tick queue is emptied first, then the microtask queue, and only then does the event loop move on to the macrotask queue. So `Next Tick` runs first even though it was registered last, then `Promise`, and finally `Immediate`, even though it was registered first.

</details>
