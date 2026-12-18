# Asynchronous Blocking the Loop

```javascript
console.log("Start");

setTimeout(() => {
  console.log("Timeout (0 ms)");
}, 0);

const begin = Date.now();
while (Date.now() - begin < 100) {
  // busy-wait for 100 ms
}
console.log("Blocked for 100 ms");

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
Blocked for 100 ms
End
Timeout (0 ms)
```

> Note: `setTimeout(..., 0)` does not mean "run now". It means "run as soon as possible, but not before the current synchronous code has finished". The `while` loop keeps the call stack busy for 100 ms, so the event loop can't start, and the timeout is overdue by the time it finally runs. The delay is only a minimum, and long-running synchronous code delays every callback in every queue.

</details>
