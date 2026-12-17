# Asynchronous Nested Next Tick

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

Promise.resolve().then(() => {
  console.log("Promise");
});

process.nextTick(() => {
  console.log("Next Tick 1");

  process.nextTick(() => {
    console.log("Next Tick 3 (added inside Next Tick 1)");
  });
});

process.nextTick(() => {
  console.log("Next Tick 2");
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
Next Tick 1
Next Tick 2
Next Tick 3 (added inside Next Tick 1)
Promise
Immediate
```

> Note: Node empties the next tick queue completely before it moves on to the microtask queue. `Next Tick 1` adds `Next Tick 3` while the queue is being drained, and it goes to the end of the same queue. The promise is already waiting, but it has to wait until every tick, including the ones added along the way, has run. Then the microtask queue is drained, and finally the event loop reaches the macrotask queue, so `Immediate` runs last.

</details>
