# How to Create Tools for Hypr

This document guides you through **building custom tools for Hypr** — a framework designed to enable lightweight widgets alongside your main application.

---

## What Is a Tool?

A tool is **a small, self-contained widget or application** that Hypr displays to users.  
Tools typically perform a small, specialised task — a calculator, a notes widget, a password generator, or a colour picker.

---

## Tool Components

Every tool comprises **3 main components**:

- HTML — The structure of your tool’s UI.
- CSS — Styles for your tool (but you can reuse base Hypr’s styling for a consistent UI).
- JavaScript — The functionality implemented in your tool’s script.

---

## Reusable Styles

Hypr already includes a set of base styles you can reuse to make your tool look consistent with the rest of the UI.  
Some helpful classes you can reuse:

- `.tool-card`: wrapper with padding, shadow, and hover effects
- `.tool-title`: for the tool’s title
- `.tool-description`: for a brief description
- `.tool-button`: styled button
- `.action-button`: a primary action button
- `.input-group`: for adding input controls
- `.tool-input`: styled input fields
- `.tool-textarea`: styled textareas
- `.pin-button`: for adding a pin icon or action
- pagination, search, output-group — see their respective CSS for styling

All these base classes follow **a dark UI motif with red highlights**.

---

## Tool Utilities

Your tool’s script will have **access to a set of helpful utility methods**:

```javascript
Hypr.toolUtilities = {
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

- **localStorage** lets you save or retrieve small amounts of data.
- **dom** lets you efficiently select elements within your tool’s HTML.

---

## Tool File Structure

Your tool typically comprises **a single JavaScript file with this structure**:

```javascript
export const html = `
  <!-- Your tool's HTML goes here -->
`;

export const css = `
  /* Your tool's custom CSS goes here */
`;

export const init = (utils) => {
  // Your tool's functionality goes here.
  // Use `utils.dom` to select elements
  // Use `utils.localStorage` to save data
  // Handle events (clicks, inputs, etc.)
};

```

---

## How Tools Get Loaded

Hypr maintains a list of tools:

```javascript
Hypr.tools = []; // An array of tool modules
```

When you **import a tool**:

```javascript
import { html, css, init } from './your-tool.js';
Hypr.tools.push({ html, css, init });
```

…the framework parses and displays them alongside its other tools.

---

## Tool Lifecycle

When the tool is rendered:

1. The framework parses its HTML and injects it into the UI.
2. The framework applies its base CSS plus your custom CSS.
3. The framework then calls your `init(utils)` function with the utility methods.
4. Inside `init`, you can:
   - Hook up event handlers
   - Implement functionality
   - Store or retrieve data from localStorage
   - Provide custom UX for your tool’s users

---

## An Example (Calculator)

Here’s a **simple calculator tool**:

```javascript
export const html = `
  <div class="tool-card">
    <div class="tool-header">
      <h3 class="tool-title">Calculator</h3>
      <button id="pin-calculator" class="pin-button" data-tooltip="Pin to sidebar">📌</button>
    </div>
    <p class="tool-description">Perform mathematical operations</p>
    <input id="calculator-input" type="text" placeholder="Enter expression…" class="tool-input">
    <div class="calc-grid">
      <!-- Number and operator buttons -->
      <!-- … -->
      <button id="calculate">=</button>
    </div>
  </div>
`;

export const css = `
  .calc-grid { 
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 8px;
    margin-bottom: 12px;
  }
  .calc-grid button {
    padding: 10px;
    background: #334155;
    color: #f1f5f9;
    border: 1px solid #475569;
    border-radius: 8px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s, transform 0.2s;
  }
  .calc-grid button:hover {
    background: #475569;
    transform: scale(1.05);
    border-color: #ff1a1a;
  }
`;

export const init = (utils) => {
  // Implement functionality here
  // Handle button clicks, compute the expression, and update the input
  // Store state if needed
};

```

---

## Summary

- Tools enable you to **expand your Hypr’s functionality**.
- Each tool is **self-contained (with its own HTML, CSS, and script)**.
- All tools reuse **Hypr’s base styling**.
- Tools can leverage **dom** and **localStorage** to manage their state.