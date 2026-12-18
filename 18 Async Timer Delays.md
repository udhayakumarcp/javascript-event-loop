# Asynchronous Timer Delays

```javascript
console.log("Start");

setTimeout(() => {
  console.log("100 ms");
}, 100);

setTimeout(() => {
  console.log("1 ms");
}, 1);

setTimeout(() => {
  console.log("No delay");
});

setTimeout(() => {
  console.log("0 ms");
}, 0);

setTimeout(() => {
  console.log("50 ms");
}, 50);

console.log("End");
```

<details>
<summary>Output</summary>

```
Start
End
1 ms
No delay
0 ms
50 ms
100 ms
```

> Note: timers run in order of their delay, not the order they were written, so `50 ms` runs before `100 ms`. The surprise is `1 ms` running before `0 ms`. Node treats a delay of 0 as 1, and a missing delay (`No delay`) is treated as 0, so all three timers have the same 1 ms delay and run in the order they were registered. A timer's delay is also only a minimum. It runs when its time has passed and the loop gets to the timers phase, so a busy loop can make it late (see [example 15](15%20Async%20Blocking%20Loop.md)).

</details>
