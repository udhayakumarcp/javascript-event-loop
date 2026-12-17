# Asynchronous

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
Immediate
```

> Note: `Immediate` prints last because `setImmediate` does not run its callback right away. It hands the callback to the event loop, which runs it in the check phase. That only happens after the current synchronous code (`Start` and `End`) has finished and the call stack is empty.

</details>
