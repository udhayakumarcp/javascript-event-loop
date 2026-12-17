# Asynchronous Timeouts with Next Ticks

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timeout 1");

  Promise.resolve().then(() => {
    console.log("Promise inside Timeout 1");
  });

  process.nextTick(() => {
    console.log("Next Tick inside Timeout 1");
  });
}, 0);

setTimeout(() => {
  console.log("Timeout 2");

  Promise.resolve().then(() => {
    console.log("Promise inside Timeout 2");
  });
  
  process.nextTick(() => {
    console.log("Next Tick inside Timeout 2");
  });
}, 0);

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
Timeout 1
Next Tick inside Timeout 1
Promise inside Timeout 1
Timeout 2
Next Tick inside Timeout 2
Promise inside Timeout 2
```

> Note: after every single macrotask, the event loop empties the next tick queue first, then the microtask queue, before it picks the next macrotask. In `Timeout 1`, the promise is registered before the next tick, but `Next Tick` still runs first because its queue has priority. Both finish before `Timeout 2` starts, and the same happens after `Timeout 2`. This is true in Node.js 11 and later. Older versions ran all the timers in a phase first and emptied the queues afterwards.

</details>
