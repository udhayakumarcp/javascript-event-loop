# Asynchronous Promise Executor

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

const promise = new Promise((resolve) => {
  console.log("Executor");
  resolve("Resolved");
  console.log("Executor: after resolve");
});

promise.then((value) => {
  console.log(value);
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
Executor
Executor: after resolve
End
Resolved
Immediate
```

> Note: the function you pass to `new Promise()` is called synchronously, so `Executor` prints right away, in order with `Start` and `End`. Calling `resolve()` does not stop the executor, so `Executor: after resolve` prints too. Only the `.then()` callback is asynchronous. It goes into the microtask queue, so `Resolved` prints after the synchronous code finishes and before the macrotask `Immediate`.

</details>
