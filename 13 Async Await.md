# Asynchronous Async/Await

```javascript
async function run() {
  console.log("Run: before await");
  await null;
  console.log("Run: after await");
}

console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

run();

Promise.resolve().then(() => {
  console.log("Promise");
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
Run: before await
End
Run: after await
Promise
Immediate
```

> Note: an `async` function runs synchronously until its first `await`, so `Run: before await` prints right away, in order with `Start` and `End`. At the `await`, the rest of the function is queued as a microtask and the call returns. The code after the `await` was queued before the `.then()` callback, so `Run: after await` runs before `Promise`. Both are microtasks, so both run before the macrotask `Immediate`.

</details>
