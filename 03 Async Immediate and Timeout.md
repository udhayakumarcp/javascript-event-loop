# Asynchronous Immediate vs Timeout

```javascript
console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

setTimeout(() => {
  console.log("Timeout");
}, 0);

console.log("End");
```

<details>
<summary>Output</summary>

**Scenario 1: Timeout first**

```
Start
End
Timeout
Immediate
```

**Scenario 2: Immediate first**

```
Start
End
Immediate
Timeout
```

> Note: when both are scheduled from the main module, the order of `Timeout` and `Immediate` is not guaranteed. It depends on process performance, so `Immediate` may come before `Timeout`. Inside an I/O callback, `Immediate` always runs first.

</details>
