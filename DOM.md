### 🌲 DOM Manipulation

**D**ocument **O**bject **M**odel: Structured
Representation of HTML Documents, that Allows Javascript to Access HTML Elements and Styles to Manipulate them.

<br>

**DOM Tree Structure**

<img src="https://i.postimg.cc/MTDZm7g5/Picsart-25-06-10-16-24-44-026.png" style="displa: block; max-width: 100%;">

---

### 🖱️ Elements Selection

**Returning an Element**

- **`.querySelector("<selector>")`**

  Returns the **First Element** that Matches the Given `selector` (_Or `null`_).

- **`.getElementById("id")`**

  Similar to `.querySelector()` but Pulls the **Element** Using **its ID** (_**Fastest** Among them_).

<br>

**Returning a Node List**

- **`.querySelectorAll("<selector>")`**

  Returns a **Static NodeList** (_Array-Like_) of ALL Matching **Elements** (_**Slowest** Among them_).

<br>

**Returning an HTMLCollection**

- **`.getElementsByClassName("class")`** / **`.getElementsByTagName("tag")`**

  Returns a **Live HTMLCollection** of ALL Elements with that **Class** / **Tag**.

<br>

> **`document.documentElement`** → Selects the `:root` Element.

---

### 👨‍👨‍👧‍👦 DOM Traversing

**Going Upwards** (_Parent_)

- **`.parentElement`** → Returns the **Parent** of an Element.

- **`.closest("selector")`** → Returns the **First Parent Element** that Matches the `selector`.

<br>

**Going Downwards** (_Children_)

- **`.children`** → Returns an HTMLCollection of ALL **Direct Children** of an Element.

- **`.firstElementChild`** / **`.lastElementChild`** → Returns First / Last Child of an Element.

<br>

**Going Sideways** (_Siblings_)

- **`.nextSiblingElement`** / **`.previousSiblingElement`** → Returns Previous / Following Siblings.

---

### 📝 Content Manipulation

The HTML DOM Allows JavaScript to Change the Content of HTML Elements.

**Reading & Writing**

- **`.value`** (_Form Handling_)

  Gets or Sets the **Value of Form Elements** (\_e.g., `<input>`, `<textarea>`).

- **`.textContent`** (_Text ONLY_)

  Gets or Sets the **Plain Text Content** of an Element (_Ignores HTML_).

- **`.innerHTML`** (_HTML + Text_)

  Gets or Sets the **Entire HTML Content** (_Text & Tags_) Inside the Element.

  > **NEVER** Use it with User Input (_XSS Vulnerability_). ⚠️

<br>

**Insertion & Embedding**

- **`.insertAdjacentHTML("pos", str)`** (_HTML String_)

  Inserts the Passed (`str`) at a Specific `pos` Relative to the Element.

  > Best for **Injecting New Content**.

  **Valid Positions**: `beforebegin` | `afterbegin` | `beforeend` | `afterend`

<br>

- **`.before(el)`, `.prepend(el)`, `.append(el)` & `.after(el)`** (_Node-Based_)

  Inserts a Node (_Either Existing or Created_) Relative to the Element.

  > Best for Manipulating **Existing Elements**.

<br>

- **Visual Guide**:

  ```html
  <!-- beforebegin / before() -->
  <element>
    <!-- afterbegin / prepend() -->
    <p>Existing Content</p>
    <!-- beforeend / append() -->
  </element>
  <!-- afterend / after() -->
  ```

<br>

**Creating & Removing**

- **`document.createElement("tag")`** → Creates a DOM Element.

- **`.cloneNode(true)`** → Creates a Shallow Copy of an Existing DOM Element.

- **`.remove()`** → Deletes the Element from the DOM.

---

### 🏷️ Attribute Manipulation

**Standard Attributes**

- **` element.attributeName`**

  Gets or Sets an Attribute.

  > `.href` and `.src` Retrieves the **Absolute Path**. ⚠️

<br>

**Non-Standard Attributes**

- **`getAttribute("attributeName")`**

  Gets the Value of an Attribute.

- **`setAttribute("attributeName", "value")`**

  Sets an Attribute.

  > Use For `aria-` Attributes, or When you Need the **Relative Path** for `href` and `src`

- **`hasAttribute("attributeName")`**

  Checks Existence.

- **`removeAttribute("attributeName")`**

  Deletes an Attribute.

<br>

**Data Attributes**

- **`dataset.attributeName`**

  Gets or Sets the Value for the `data-` Attribute.

  ```html
  <!-- in HTML -->
  <element data-filter-category></element>
  ```

  > **snake-case** ⇔ **camelCase**

  ```js
  // in JavaScript
  element.dataset.filterCategory;
  ```

---

### 🔖 Class Management (`.classList`)

- **`.add("class1", "class2", ...)`** → Adds a Class to an Element.

- **`.remove("class1", "class2", ...)`** → Removes a Class from an Element

- **`.toggle("class")`** → Adds if Not Present, Removes if Present.

  > Removing a Class that is Absent has **NO Effect**, Similarly Adding a Class that Already Exists.

- **`.replace("classA", "classB")`** → Replace `classA` with `classB`.

- **`.contains("class")`** → Checks if Element Has the Given Class.

---

### 🎨 Style Manipulation

**Setting Styles**

- **`.style.propertyName = "value"`** / **`setProperty("property", "value")`**

  Set an **Inline CSS Style** on an Element.

  > Only Use `setProperty()` for CSS Variables.

<br>

**Getting Styles**

- **`getComputedStyle(el).propertyName`** → Gets the Specified Property Style for an Element.

---

### 🖥️ Viewport & Element Positioning

**Viewport Dimensions**

```js
// Current Viewport Size (Excluding Scrollbar)
const vw = document.documentElement.clientWidth;
const vh = document.documentElement.clientHeight;

// Alternative (Includes Scrollbar)
const fullWidth = window.innerWidth;
const fullHeight = window.innerHeight;
```

<br>

**`window.scrollY`** / **`window.scrollX`** (_Scroll Position_)

Returns the **Number of Pixels** Representing the Viewport's Position Relative to the DOM.

<br>

**`getBoundingClientRect()`** (_Element Positioning_)

Returns an Object Providing Information About the Element like its Position **Relative to the Viewport** (_`.x` & `.y`_), the Padding and Border Dimensions (_`.width` & `.height`_).

![](https://i.postimg.cc/QNydnHMq/Picsart-25-05-25-01-57-55-296.png)

> To Get an Element's **Absolute Position** (_Position Relative to the DOM_)
>
> ```js
> const rect = el.getBoundingClientRect();
> rect.x + window.scrollX; // Absolute X Position
> rect.y + window.scrollY; // Absolute Y Position
> ```

<br>

**Scrolling**

- **`window.scrollTo({left: "xCord", top: "yCord", behavior: "smooth"})`** → Scrolls to a Particular Set of Coordinates in the Document.

- **`.scrollIntoView({behavior: "smooth"})`** → Scrolls the Page till the Element on Which this Method is Attached to is Visible.

<br>

**Practical Example**

```js
const mainBtn = document.querySelector(".scrollBtn");
const sec1Rect = document.querySelector(".sec1").getBoundingClientRect();

mainBtn.addEventListener("click", () => {
  window.scrollTo({
    left: sec1Rect.x + window.scrollX,
    top: sec1Rect.y + window.scrollY,
    behavior: "smooth",
  });
});
```

---

### 🛣️ IntersectionObserver API

**Initialization**

```js
const observer = new IntersectionObserver(callback, options);
```

<br>

**`options`**

**An Object** that Control the Circumstances Under Which the Observer's `callback` is Invoked.

| Option           | Description                                                                                                  | Default             |
| ---------------- | ------------------------------------------------------------------------------------------------------------ | ------------------- |
| **`root`**       | Containing Element (_What the Target Intersects with_)                                                       | `null` (_Viewport_) |
| **`threshold`**  | Visibility / Intersection % to Trigger (_Either a Single Number or an Array_)                                | `0`                 |
| **`rootMargin`** | Amount of **Pixels** before (`-`) / after (`+`) the ` threshold` is Reached (_Useful for Headers & Navbars_) | `"0px"`             |

<br>

**Observer Methods**

```js
// Start Observing
observer.observe(element);

// Stop Observing
observer.unobserve(element);
```

> Always `unobserve` When Done to Prevent Memory Leaks.

<br>

**Practical Example**

```js
const obsCallback = (entries, observer) => {
  // Array Destructing
  const [entry] = entries;

  // Trigger Effect
  if (entry.isIntersecting) header.classList.remove("sticky");
  else header.classList.add("sticky");
    observer.unobserve(entry.target); // Optional: Stop observing
  });
};

const obsOptions = {
  root: null, // Viewport (Default)
  threshold: 0.1, // 10% Visible
  rootMargin: '-{headerRect.height}px' // Shrink Detection Area
};

const observer = new IntersectionObserver(obsCallback, obsOptions);
// Observing Hero Section
 observer.observe(mainSec);
```

<br>

**`entries` Parameter**

**An Array** Corresponding to the `threshold` Value(s).

```js
entries.forEach((entry) => {
  console.log(entry.isIntersecting); // Boolean
  console.log(entry.intersectionRatio); // 0-1
  console.log(entry.target); // Observed Element
  console.log(entry.boundingClientRect); // Position data
});
```

<br>

**Performance Benefits**

1. **No `scroll` Listeners** → CPU Efficient.

2. **Batch Processing** → Single Callback per Frame.

3. **Precise Control** → With Thresholds /Margins.

---

### 👂🏻 Event Listeners

Adds an Event Listener to the Element.

```js
el.addEventListener("event", callback);
```

**Common Events**: `"DOMContentLoaded"` | `"load"` | `"resize"` | `"click"` | `"dblclick"` | `"keydown"` | `"mouseover"` | `"mouseout"` | `"submit"` | `"input"` | `"change"` | `"focus"` | `"blur"` | `"error"`

> **To Remove an Event Listener**
>
> - Assign the Callback to a Variable.
>
> - Use `removeEventListener(event, callbackVar)`

---

### 📢 Event Delegation

**Optimize Performance** by Attaching a **Single Event Listener** to a **Parent Element** Instead of Multiple Listeners on Individual Children. Events Propagate Through the DOM in **Two Phases**:

- **Capturing Phase**: Event Travels **Down** from Root → Target

- **Bubbling Phase**: Event Travels **Up** from Target → Root (_Default Phase for Event Listeners_)

  <img src="https://i.postimg.cc/bN2yHdYS/Picsart-25-05-24-15-44-49-678.png" style="display: block; max-width: 100%;">

<br>

**Practical Example**

```js
// ❌ Inefficient (Multiple Listeners)
const children = document.querySelectorAll(".link");
children.forEach((el) => {
  el.addEventListener("click", (e) => {
    e.preventDefault();
    console.log("Clicked:", e.target);
  });
});

// ✅ Efficient (Single Listener + Delegation)
const parent = document.querySelector(".links");
parent.addEventListener("click", (e) => {
  // Guard Clause / Matching Strategy
  if (!e.target.classList.contains("link")) return;

  e.preventDefault();
  console.log("Delegated Click:", e.target);
});
```

<br>

**Key Event Properties**

- **`e.preventDefault()`** → Blocks Default Behavior (_e.g., Form Submission, Anchor Navigation_).

- **`e.target`** → References the **Actual Clicked Element** (_Even if Listener is on Parent_).

- **`e.currentTarget`** → References the **Element with the Listener** (_Parent in This Case_).

<br>

**Why Use Event Delegation?**

- **Memory Efficiency**: 1 Listener vs. N Listeners.

- **Dynamic Content**: Works for **Future Elements** Added to Parent.

- **Simpler Cleanup**: Remove Just 1 Listener Instead of Many.
