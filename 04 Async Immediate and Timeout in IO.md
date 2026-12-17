# Asynchronous Immediate vs Timeout (inside I/O callback)

```javascript
const fs = require("fs");

fs.readFile(__filename, () => {
  setTimeout(() => {
    console.log("Timeout");
  }, 0);
  setImmediate(() => {
    console.log("Immediate");
  });
});
```

<details>
<summary>Output</summary>

```
Immediate
Timeout
```

> Note: both are scheduled from inside an I/O callback (`fs.readFile`). At that point the event loop is in the poll phase, and the next phase is the check phase, where `setImmediate` callbacks run. The timers phase only comes around again on the next loop iteration, so `Immediate` always runs before `Timeout`, no matter how fast or slow the process is.

</details>
