# Week 4, Day 3 — Web Workers & Performance APIs

## Interview-Ready Definition

**Web Workers** run JavaScript in a background thread, separate from the main thread. This prevents heavy computation (sorting large arrays, image processing, complex math) from blocking the UI. Workers communicate with the main thread via `postMessage` and can't access the DOM directly.

**requestAnimationFrame (rAF)** schedules a callback to run before the next browser repaint (~60fps = every 16ms). Use for smooth animations instead of setTimeout/setInterval which aren't synced to the display refresh rate.

**requestIdleCallback** schedules low-priority work during browser idle periods — when the main thread has nothing else to do. Use for non-urgent tasks like analytics, prefetching, or background processing.

## Web Workers

```javascript
// main.js
const worker = new Worker('worker.js');

worker.postMessage({ data: largeArray, operation: 'sort' });

worker.onmessage = (event) => {
  console.log('Sorted:', event.data);
};

worker.onerror = (error) => {
  console.error('Worker error:', error);
};

worker.terminate();  // kill the worker

// worker.js
self.onmessage = (event) => {
  const { data, operation } = event.data;
  
  if (operation === 'sort') {
    const sorted = data.sort((a, b) => a - b);  // heavy work — doesn't block UI
    self.postMessage(sorted);
  }
};
```

### Inline Worker (No Separate File)

```javascript
const workerCode = `
  self.onmessage = (e) => {
    const result = heavyComputation(e.data);
    self.postMessage(result);
  };
`;

const blob = new Blob([workerCode], { type: 'application/javascript' });
const worker = new Worker(URL.createObjectURL(blob));
```

## requestAnimationFrame

```javascript
// Smooth animation loop
function animate() {
  element.style.left = `${position}px`;
  position += 2;
  
  if (position < 500) {
    requestAnimationFrame(animate);  // schedule next frame
  }
}

requestAnimationFrame(animate);  // start

// Cancel
const id = requestAnimationFrame(callback);
cancelAnimationFrame(id);
```

### Why rAF Over setTimeout

| | setTimeout(fn, 16) | requestAnimationFrame |
|--|-------------------|----------------------|
| Synced to display? | ❌ No (can drift) | ✅ Yes (exactly before repaint) |
| Pauses in background tab? | ❌ No (wastes CPU) | ✅ Yes (saves battery) |
| Consistent timing? | ❌ Can be delayed | ✅ Consistent 60fps |

## requestIdleCallback

```javascript
// Run during idle time (non-urgent work)
requestIdleCallback((deadline) => {
  // deadline.timeRemaining() — ms of idle time left
  while (deadline.timeRemaining() > 0 && tasks.length > 0) {
    processTask(tasks.shift());
  }
  
  // If more tasks, schedule again
  if (tasks.length > 0) {
    requestIdleCallback(processRemainingTasks);
  }
}, { timeout: 2000 });  // max wait 2s even if never idle
```

## Key Points
- Workers: separate thread, no DOM access, communicate via postMessage
- Workers are expensive to create — reuse them, don't create per-task
- rAF: synced to display refresh, pauses in background tabs
- requestIdleCallback: for non-urgent work, respects browser's schedule
- SharedArrayBuffer + Atomics: shared memory between threads (advanced)
- Comlink library: makes worker communication feel like async function calls

## Practice
- Move a heavy sort operation to a Web Worker
- Build a smooth animation using requestAnimationFrame
- Implement a task queue that processes during idle time
