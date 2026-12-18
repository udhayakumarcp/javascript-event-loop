# Asynchronous Immediate vs Timeout (inside close callback)

```javascript
const net = require("net");

console.log("Start");

const server = net.createServer();

server.on("close", () => {
  console.log("Close callback");

  setTimeout(() => {
    console.log("Timeout");
  }, 0);

  setImmediate(() => {
    console.log("Immediate");
  });
});

server.listen(0, () => {
  console.log("Listening");
  server.close();
});

console.log("End");
```

<details>
<summary>Output</summary>

Most of the time:

```
Start
End
Listening
Close callback
Immediate
Timeout
```

Occasionally:

```
Start
End
Listening
Close callback
Timeout
Immediate
```

> Note: both are scheduled from inside a close callback (`server.on("close")`), so the loop is in the close callbacks phase. This is the last phase of the turn, so neither callback can run in this turn. The loop goes back to the top: the timers phase comes first, then poll, then the check phase where `setImmediate` runs. So `Timeout` should win, but only if 1 ms has already passed when the loop reaches the timers phase. Usually it hasn't, so the timer is skipped and `Immediate` runs first. Sometimes it has, so `Timeout` runs first. Both outputs are valid, as in [example 3](03%20Async%20Immediate%20and%20Timeout.md). Only the I/O callback in [example 4](04%20Async%20Immediate%20and%20Timeout%20in%20IO.md) guarantees `Immediate` first.

See the [event loop phases](README.md#event-loop-phases-nodejs) in the README for the full order.

</details>
