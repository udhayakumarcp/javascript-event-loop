# Asynchronous Thread Pool Size

```javascript
const crypto = require("crypto");

const start = Date.now();

for (let i = 1; i <= 5; i++) {
  crypto.pbkdf2("password", "salt", 500000, 64, "sha512", () => {
    console.log(`Hash ${i}: ${Date.now() - start} ms`);
  });
}
```

<details>
<summary>Output</summary>

```
Hash 1: 295 ms
Hash 3: 297 ms
Hash 4: 297 ms
Hash 2: 297 ms
Hash 5: 496 ms
```

> Note: your numbers will differ, and `Hash 1` to `Hash 4` can finish in any order. What matters is the pattern. The thread pool has 4 threads by default, so four hashes run at the same time and finish together. `Hash 5` has to wait for a free thread, so it takes about twice as long. You can change the pool size with the `UV_THREADPOOL_SIZE` environment variable, for example `UV_THREADPOOL_SIZE=8 node file.js`. The pool can only run as many threads at once as your machine has CPU cores.

</details>
