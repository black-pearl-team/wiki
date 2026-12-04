---
title: Using Chrome DevTools
description: A little guide to the browser's developer debugging tools
published: true
date: 2026-09-30T13:35:19.000Z
tags: browser, chrome
editor: markdown
dateCreated: 2026-09-30T13:35:19.000Z
---

**English** · [中文](/zh/technology/web/chrome-devtools.md)

# Preface

Pick the panel that can answer the question you have. If one click appears to start two requests, record it in **Network**, then use **Initiator** to identify both callers. If a button has the wrong appearance, inspect the current DOM and computed style in **Elements**. If an old panel survives after it closes, trace the retaining reference in **Memory**. The shortcuts below help move between those observations.[^1] [Memory troubleshooting](performance.md)


# General

## Start shortcuts

### Open DevTools
	Ctrl + Shift + I (Windows) or Cmd + Opt + I (Mac)

### Open DevTools & inspect an element
	Ctrl + Shift + C (Windows) or Cmd + Opt + C (Mac)

## Panels

- Elements panel
- Console panel
- Sources panel
- Network panel
- Performance panel
- Memory panel
- Application panel
- Security panel

## copying & saving

- copy(...)
	`location --> copy(location) --> paste`
	`copy($0)`
- Store as global
	`console --> right-click -->  "Store as global variable"`
- Save the stack trace
	`right-click × --> Save as ...`
- Copy HTML directly. In **Elements**, right-click the node and choose **Copy → Copy outerHTML**.

## Shortcuts and general tips

### Switch the DevTools window layout

- Spot: ctrl + shift + D (⌘ + shift + D Mac) 
- Mobile: ctrl + shift + M (⌘ + shift + M Mac) 

### Switch between DevTools panels

- Switch to the left/right panel: ctrl + \[ and ctrl + \] (⌘ on Mac)
- Open the Command Menu and type a panel name to reach it directly. [Keyboard shortcuts](https://developer.chrome.com/docs/devtools/shortcuts/)

### Increment/decrement

Adjusting styles:
	The up / down arrow keys, alone or with a modifier key, nudge numeric values by 0.1, 1 or 10  
![addsub.png](/tech/web/chrome-devtools/addsub.png)

### Searching in elements, logs, sources & network

The first 4 main panels in DevTools all take [ctrl] + [f], each with its own kind of query:

- In the Elements panel: search by string, selector or XPath
- In the Console, Network and Source panels: search by case-sensitive text, or by text read as an expression
![find.png](/tech/web/chrome-devtools/find.png)

## Using Command

The Command menu is the quick way to reach features that are tucked away

- With Chrome's DevTools open, press Ctrl + Shift + P ( Mac: ⌘ + Shift + P )
- Use the Run Command option under the DevTools dropdown button

![command.png](/tech/web/chrome-devtools/command.png)

### Screenshots
- Node: Command --> screen --> node...
- Full page: Command --> screen --> full size...

### Switch the panel layout
- Command --> layout   three options

### Switch the theme
- Command --> theme

## Using snippets

### Save a snippet
- Open **Sources → Snippets**. Create a snippet, save it, then run it with `Ctrl + Enter` (`⌘ + Enter` on Mac). The snippet runs in the selected page context and can change the page. [Snippets guide](https://developer.chrome.com/docs/devtools/javascript/snippets/)

### Use snippets anywhere
- Command --> type !

# console

## **About `$`**
### `$0`
- $0 is a reference to the currently selected html node
- $1 is a reference to the node selected before that
- ... and so on up to $4

You can try some related operations (for example: $1.appendChild($0))

### `$ and $$`

In DevTools Console, `$('div')` finds the first matching `div` in the selected document. `$$('div')` returns an array of matches. A page library can define `$` itself. `document.querySelector('div')` explicitly selects through the DOM API in that case. [Console Utilities](https://developer.chrome.com/docs/devtools/console/utilities/)

### `$_`

- `$_`: a reference to the result of the last execution

### `$i`

Older notes used `$i` from the Console Importer extension.[^2] The examples here use the built-in Console helpers. To try a third-party library, load the project's declared dependency in its local development build and inspect the same runtime the application uses. [Console Utilities](https://developer.chrome.com/docs/devtools/console/utilities/)

## Conditional breakpoints

- Right-click the line number and choose Add conditional breakpoint...
- Once it's set: Edit breakpoint

## BreakPoints Section

- Right-click --> disable all ...

## console.?

1. console.assert

2. Make logs easier to read: console.log({ var1, var2 })

3. console.table(): works for arrays, array-likes and objects; pass the columns you want to see as the second argument

4. `console.dir($('div'))` inspects the JavaScript properties of an existing node. `document.createElement('div')` creates a new detached node.

5. Time an execution  
`console.time()` — start a timer  
`console.timeEnd()` — stop the timer and print the result in the console
You can pass in a label

6. The "eye" symbol, to define any JavaScript expression: e.g.: location.href
7. Add timestamps to logs: Command --> timestamps
8. Add CSS styles to console.log: console.log('%cWhoops...','font-size: 50px; color: red;')

# Network

1. For a suspected double request, open Network before reproducing one action. Filter to the route and compare the method and initiator of each row. A script-initiated request can expose a stack. If its top frame is in a shared client library, walk back to the application call site. Two entries with the same path can represent different methods, such as OPTIONS followed by a GET. [Network reference](https://developer.chrome.com/docs/devtools/network/reference/)

2. Filter: type a string or a regular expression to filter requests; Ctrl + Space shows every possible keyword  
domain
method
...

3. Request table: right-click the header row to add columns (for example, Method is one we often add)
initiator column: shows the call stack, i.e. which line of which script triggered the request  
Response Headers: controls which response headers are shown

4. A replay action sends another request to the server. For a read-only investigation, use the original **Headers**, **Payload**, **Response** and **Initiator** views. To investigate a side-effecting request, compare the original request with the server's record for the same operation.

5. If the initiator still leaves the caller unclear, set an XHR/fetch breakpoint in **Sources** using a stable portion of the URL. Reproduce the action in a development environment and inspect the call stack before the matching request is sent. [Breakpoints guide](https://developer.chrome.com/docs/devtools/javascript/breakpoints/)
![xhr_breakpoints.png](/tech/web/chrome-devtools/xhr_breakpoints.png)


# Elements panel

## Tips

### `h`
  Hide an element with 'h'

### Drag & drop elements
  In Elements

### Move elements with control (the key)
  `[ctrl]` + `[⬆]` / `[ctrl]` + `[⬇]`
  \(`[⌘]` + `[⬆]` / `[⌘]` + `[⬇]` on Mac)

### Basic-editor-style operations in the Elements panel

#### Edit, undo:

- `[ctrl]` + `[z]`
- \(`[⌘]` + `[z]` on Mac)

### Shadow editor

Styles panel --> box-shadow / text-shadow property --> the square shadow symbol

### Timing function editor

The curve symbol next to it (if the timing function's value isn't set in this shorthand form, the symbol won't show up)

### Buttons for inserting style rules

Hover at the end of a style selector's area and buttons appear for adding CSS properties quickly through the Color and Shadow editors:

- text-shadow
- box-shadow
- color
- background-color

### Expand every child node in the Elements panel
The expand recursively command when you right-click a node

### DOM breakpoints

Track changes to the DOM  

- Choose subtree modifications: listens for any node inside it being removed or added
- Choose attribute modifications: listens for any attribute of the currently selected node being added, removed or changed
- Choose node removal: listens for the selected element being removed
![dom_breakpoints.png](/tech/web/chrome-devtools/dom_breakpoints.png)

The breakpoint list

![breakpoints_hint.png](/tech/web/chrome-devtools/breakpoints_hint.png)

## Color picker

![color_selector.png](/tech/web/chrome-devtools/color_selector.png)

### Pick only the colors you're using

Part of what the color picker offers:

- Switch to a Material palette with shade variations
- Custom, where you can add and remove colors
- Pick, from CSS Variables, a color that exists in a stylesheet your current page uses
- Or all the colors you use in the page's CSS

![color_palettes.png](/tech/web/chrome-devtools/color_palettes.png)

### Pick your colors visually

Open the color swatch for the text's `color` in **Styles**. The displayed ratio compares foreground against the background DevTools can resolve. WCAG 2.2 contrasts for ordinary text are at least `4.5:1` for AA and `7:1` for AAA. Large text uses `3:1` and `4.5:1` respectively. For example, opaque `#777` on white is about `4.478:1`, which falls short at normal size even though it reaches large-text AA. Use the unrounded value. Check the actual colors of the states being reviewed, including the composited background when it changes.[^3] [WCAG enhanced contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-enhanced.html)

# Drawer

Under the main window sits a second row of tabs.
That row is the `Drawer`, which keeps the console and other tools at hand whichever panel you're in.

### How to open the Drawer
While in DevTools (any tab), press `[esc]` to show it, and press `[esc]` again to hide it

### What's actually in the Drawer
- Click the `⋮` icon in front of the Drawer's console panel on the main page to open the full list of options
- Command --> Drawer

One more look at all the options:

- Animations
- Changes
- Console
- Coverage
- Network conditions
- Performance monitor
- Quick source
- Remote devices
- Rendering
- Request blocking
- Search
- Sensors
- What’s new

### Control the sensors
Drawer --> Sensors

### Simulate network conditions
Drawer --> Network conditions

### Get the source
Drawer --> Quick Source

### Check code coverage

Open **Show Coverage** from the Command Menu and start recording. Exercise a particular route or state, then read the JavaScript and CSS ranges it used. A lazy-loaded panel can register additional coverage when opened. The recording describes the actions you took, so repeat across the states that need to keep using the code before removing it. [Coverage guide](https://developer.chrome.com/docs/devtools/coverage/)
![coverage.png](/tech/web/chrome-devtools/coverage.png)


[^1]: [Chrome DevTools documentation](https://developer.chrome.com/docs/devtools/)
[^2]: [Console Importer](https://chrome.google.com/webstore/detail/console-importer/hgajpakhafplebkdljleajgbpdmplhie/related)
[^3]: [WCAG 2.2 minimum text contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
