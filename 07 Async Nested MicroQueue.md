# Asynchronous Nested MicroQueue

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

Promise.resolve().then(() => {
  console.log("Promise 1");
  
  Promise.resolve().then(() => {
    console.log("Promise 3 (added while draining)");
  });
});

queueMicrotask(() => {
  console.log("Microtask");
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
Microtask
Promise 2
Promise 3 (added while draining)
Immediate
```

> Note: the microtask queue must be completely empty before the event loop moves on to a macrotask. After the synchronous code, `Promise 1`, `Microtask` and `Promise 2` run in the order they were registered. While `Promise 1` runs, it adds `Promise 3` to the end of the same queue. The loop does not move on until that one has run too. Only then does it reach the check phase, so `Immediate`, even though it was registered first, runs last.

</details>
