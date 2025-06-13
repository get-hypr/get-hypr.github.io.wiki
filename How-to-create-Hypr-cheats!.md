# How to Create Cheats for Hypr

This document guides you through **building custom cheats for Hypr**.

---

## What Is a Cheat?

A cheat is **a small, self-contained widget or script** that operates alongside the main Hypr application.
Cheats typically enable additional functionality or shortcuts — a game hack, a debug tool, or a custom script to aid a power-user.

---

## Cheat Components

Every cheat comprises **3 main components**:

- HTML — The structure of your cheat’s UI.
- CSS — Styles for your cheat (but reuse base Hypr’s styling for a consistent UI).
- JavaScript — The functionality implemented in your cheat’s script.

---

## Reusable Styles

Hypr already includes a set of base styles you can reuse to make your cheat look consistent with the rest of the UI.  
See Creating Tools for a complete list of available classes (like `.tool-card`) — you can reuse them in your cheat as well.

---

## Cheat Utilities

Your cheat’s script will have **access to a set of helpful utility methods**:

```javascript
Hypr.cheatUtilities = {
  localStorage: {
    get: (key) => localStorage.getItem(key),
    set: (key, value) => localStorage.setItem(key, value),
    remove: (key) => localStorage.removeItem(key)
  },
  dom: {
    getElement: (id) => document.getElementById(id),
    query: (selector) => document.querySelector(selector),
    queryAll: (selector) => document.querySelectorAll(selector)
  }
}
```

This allows you to reuse much of your tool’s functionality through a separate API.

---

## Cheat File Structure

Your cheat typically comprises **a single JavaScript file with this structure**:

```javascript
export const html = `
  <!-- Your cheat's HTML goes here -->
`;

export const css = `
  /* Your cheat's custom CSS goes here */
`;

export const init = (utils) => {
  // Your cheat's functionality goes here.
  // Use `utils.dom` to select elements
  // Use `utils.localStorage` to save data
  // Handle events (clicks, inputs, etc.)
};

```

---

## How Cheats Get Loaded

Your main application maintains a list of cheats:

```javascript
Hypr.cheats = []; // An array of cheat modules
```

When you **import a cheat**:

```javascript
import { html, css, init } from './your-cheat.js';
Hypr.cheats.push({ html, css, init });
```

…the framework parses and displays them alongside its other cheats.

---

## Cheat Lifecycle

When the cheat is rendered:

1. The framework parses its HTML and injects it into the UI.
2. The framework applies its base CSS plus your custom CSS.
3. The framework then calls your `init(utils)` function with the utility methods.
4. Inside `init`, you can:
   - Hook up event handlers
   - Implement functionality
   - Store or retrieve data from localStorage
   - Provide custom UX for your cheats’ users

---

## Summary

- Cheats enable you to **expand your application’s functionality with specialised or power-user tools**.
- Each cheat is **self-contained (with its own HTML, CSS, and script)**.
- All cheats reuse **Hypr’s base styling and framework**.
- The main differences from tools are:
  - The utility object is **cheatUtilities instead of toolUtilities**.
  - The array for injection is **Hypr.cheats instead of Hypr.tools**.