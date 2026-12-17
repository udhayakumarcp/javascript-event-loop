# Asynchronous Next Tick inside Promise

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

Promise.resolve().then(() => {
  console.log("Promise 1");

  process.nextTick(() => {
    console.log("Next Tick");
  });
});

Promise.resolve().then(() => {
  console.log("Promise 2");
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
Promise 1
Promise 2
Next Tick
Immediate
```

> Note: the next tick queue has priority, but only over microtasks that have not started yet. Once Node starts draining the microtask queue, it keeps going until that queue is completely empty. `Promise 1` adds a next tick, but `Promise 2` is already waiting in the microtask queue, so it runs first. Only after the microtask queue is empty does Node go back to the next tick queue and run the new tick. Then the event loop moves on to the macrotask queue, so `Immediate` runs last.

</details>
