# Asynchronous Immediate vs Timeout (inside I/O callback)

```javascript
const fs = require("fs");

console.log("Start");

fs.stat(".", () => {
  console.log("I/O callback");

  setTimeout(() => {
    console.log("Timeout");
  }, 0);

  setImmediate(() => {
    console.log("Immediate");
  });  
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
I/O callback
Immediate
Timeout
```

> Note: both are scheduled from inside an I/O callback (`fs.stat`). At that point the event loop is in the poll phase, and the next phase is the check phase, where `setImmediate` callbacks run. The timers phase only comes around again on the next loop iteration, so `Immediate` always runs before `Timeout`, no matter how fast or slow the process is.

See the [event loop phases](README.md#event-loop-phases-nodejs) in the README for the full order.

</details>
