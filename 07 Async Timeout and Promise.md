# Asynchronous Timeouts with Promises

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timeout 1");

  Promise.resolve().then(() => {
    console.log("Promise inside Timeout 1");
  });
}, 0);

setTimeout(() => {
  console.log("Timeout 2");
  
  Promise.resolve().then(() => {
    console.log("Promise inside Timeout 2");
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
Promise inside Timeout 1
Timeout 2
Promise inside Timeout 2
```

> Note: after every single macrotask, the event loop drains the microtask queue before it picks the next macrotask. `Timeout 1` runs and queues a promise. That promise runs right after `Timeout 1` finishes, before `Timeout 2` starts. The same happens after `Timeout 2`. This is true in Node.js 11 and later. Older versions ran all the timers in a phase first and drained the microtasks afterwards.

</details>
