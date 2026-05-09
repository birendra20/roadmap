# Week 4, Day 2 — IntersectionObserver & MutationObserver

## Interview-Ready Definition

**IntersectionObserver** asynchronously observes when a target element enters or exits a viewport (or another element). It's the modern, performant way to implement: lazy loading images, infinite scroll triggers, "animate on scroll" effects, and ad viewability tracking. Unlike scroll event listeners, it doesn't fire on every scroll frame — it only fires when intersection state changes.

**MutationObserver** watches for changes to the DOM tree — added/removed nodes, attribute changes, text content changes. It replaces the deprecated Mutation Events (which were synchronous and performance-killing). Use cases: detecting third-party script DOM modifications, building "unsaved changes" indicators, and framework internals.

## IntersectionObserver

```javascript
// Create observer
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        console.log('Element visible:', entry.target);
        // entry.intersectionRatio — how much is visible (0 to 1)
        // entry.boundingClientRect — element's position
      }
    });
  },
  {
    root: null,           // viewport (null = browser viewport)
    rootMargin: '200px',  // trigger 200px BEFORE element enters viewport
    threshold: 0          // trigger when any pixel is visible (0 = any, 1 = fully visible)
  }
);

// Observe elements
observer.observe(document.querySelector('.lazy-image'));

// Stop observing
observer.unobserve(element);
observer.disconnect();  // stop all
```

### Lazy Loading Images

```javascript
const imgObserver = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const img = entry.target;
      img.src = img.dataset.src;  // load real image
      imgObserver.unobserve(img);  // stop watching (already loaded)
    }
  });
}, { rootMargin: '200px' });  // start loading 200px before visible

document.querySelectorAll('img[data-src]').forEach(img => {
  imgObserver.observe(img);
});
```

### Infinite Scroll Trigger

```javascript
const sentinel = document.getElementById('scroll-sentinel');

const scrollObserver = new IntersectionObserver((entries) => {
  if (entries[0].isIntersecting) {
    loadMoreItems();  // fetch next page
  }
});

scrollObserver.observe(sentinel);  // invisible div at bottom of list
```

## MutationObserver

```javascript
const observer = new MutationObserver((mutations) => {
  mutations.forEach(mutation => {
    if (mutation.type === 'childList') {
      console.log('Nodes added:', mutation.addedNodes);
      console.log('Nodes removed:', mutation.removedNodes);
    }
    if (mutation.type === 'attributes') {
      console.log('Attribute changed:', mutation.attributeName);
    }
  });
});

observer.observe(document.getElementById('target'), {
  childList: true,     // watch for added/removed children
  attributes: true,    // watch for attribute changes
  subtree: true,       // watch entire subtree (not just direct children)
  characterData: true  // watch text content changes
});

observer.disconnect();  // stop watching
```

## Key Points
- IntersectionObserver is ASYNC and performant (no scroll listener spam)
- `rootMargin` lets you trigger BEFORE element is visible (preloading)
- `threshold` can be array: `[0, 0.25, 0.5, 0.75, 1]` for progress tracking
- MutationObserver is ASYNC (batches mutations, fires as microtask)
- Both use the observer pattern: create → observe → callback → disconnect

## Practice
- Build lazy-loading image component using IntersectionObserver
- Build infinite scroll trigger
- Build "changes detected" indicator using MutationObserver
