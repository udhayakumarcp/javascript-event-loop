# Asynchronous Thread Pool

```javascript
const crypto = require("crypto");

console.log("Start");

setImmediate(() => {
  console.log("Immediate");
});

crypto.pbkdf2("password", "salt", 500000, 64, "sha512", () => {
  console.log("Hash done");
});

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
Immediate
Hash done
```

> Note: `crypto.pbkdf2()` is slow, but it doesn't block the event loop. Node hands the work to a background thread pool (libuv) and moves on, so `Start`, `End` and `Immediate` all print while the hash is still being computed. When the thread finishes, its callback is queued for the poll phase of the event loop, and `Hash done` prints. Your JavaScript still runs on one thread. Only the heavy work, like hashing, file system calls and DNS lookups, runs on other threads.

</details>
