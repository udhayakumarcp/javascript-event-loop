# Asynchronous Promise (MicroQueue)

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
Promise
Immediate
```

> Note: `Promise` prints before `Immediate` because the `.then()` callback goes into the microtask queue, while the `setImmediate` callback waits for the check phase of the event loop. Once the synchronous code (`Start` and `End`) finishes and the call stack is empty, Node drains the microtask queue first, so `Promise` runs. Only after that does the event loop move on to the check phase and run `Immediate`.

</details>
