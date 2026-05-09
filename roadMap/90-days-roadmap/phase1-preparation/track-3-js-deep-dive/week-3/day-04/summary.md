# Week 3, Day 4 — Event Emitter (Pub/Sub)

## Interview-Ready Definition

An **Event Emitter** (also called Pub/Sub) is a pattern where objects can subscribe to named events and get notified when those events are emitted. It decouples the code that triggers an event from the code that responds to it. This is the foundation of Node.js's EventEmitter, browser DOM events, and many state management libraries.

The core API: `on(event, listener)` to subscribe, `off(event, listener)` to unsubscribe, `emit(event, ...data)` to trigger, and `once(event, listener)` for one-time subscriptions.

## Implementation

```javascript
class EventEmitter {
  constructor() {
    this.events = {};  // { eventName: [listener1, listener2, ...] }
  }
  
  on(event, listener) {
    if (!this.events[event]) {
      this.events[event] = [];
    }
    this.events[event].push(listener);
    return this;  // chainable
  }
  
  off(event, listener) {
    if (!this.events[event]) return this;
    this.events[event] = this.events[event].filter(l => l !== listener);
    return this;
  }
  
  emit(event, ...args) {
    if (!this.events[event]) return false;
    this.events[event].forEach(listener => listener(...args));
    return true;
  }
  
  once(event, listener) {
    const wrapper = (...args) => {
      listener(...args);
      this.off(event, wrapper);  // auto-remove after first call
    };
    this.on(event, wrapper);
    return this;
  }
  
  removeAllListeners(event) {
    if (event) {
      delete this.events[event];
    } else {
      this.events = {};
    }
    return this;
  }
  
  listenerCount(event) {
    return this.events[event]?.length || 0;
  }
}
```

## Usage

```javascript
const emitter = new EventEmitter();

function onMessage(data) {
  console.log('Message:', data);
}

emitter.on('message', onMessage);
emitter.on('message', (data) => console.log('Also got:', data));
emitter.once('connect', () => console.log('Connected!'));

emitter.emit('message', { text: 'hello' });
// "Message: { text: 'hello' }"
// "Also got: { text: 'hello' }"

emitter.emit('connect');  // "Connected!"
emitter.emit('connect');  // nothing (once already fired)

emitter.off('message', onMessage);
emitter.emit('message', { text: 'world' });
// "Also got: { text: 'world' }" (only second listener remains)
```

## Key Points
- `once` wraps listener in a function that auto-removes itself
- `off` uses reference equality — must pass same function reference
- `emit` returns boolean (true if listeners exist)
- Chainable API (return `this`)
- Asked at: Flipkart, Razorpay, Atlassian, Amazon

## Practice
- Implement full EventEmitter class from scratch
- Add `once` method
- Add `removeAllListeners`
- Handle edge case: listener removes itself during emit
