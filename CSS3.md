### 🏁 Getting Started

**CSS** (_**C**ascading **S**tyle **S**heets_) is the Language that Defines **How HTML Elements Look and Behave Visually**;

Controlling EVERYTHING from **Layout** and **Color** to **Typography**, **Animation**, and **Responsiveness**.

> Think of HTML as the **Structure**, and CSS as the **Style & Personality** that Brings it to Life.

---

### ☘️ Ways to Apply CSS

There are **Three Primary Methods** to Include CSS in Your Web Pages → Each Suited for Different Use Cases and Project Scales.

<br />

#### Inline Styles

Defined Directly **Within an HTML Element’s `style` Attribute**.

They have the **Highest Priority** and will OVERRIDE Other Conflicting Styles (_but are **NOT Ideal** for Maintaining Large Projects_).

```html
<p style="color: blue; font-size: 16px;">This is a Styled Paragraph.</p>
```

> **Best For**: Dynamic Styles (_e.g., React Inline Conditions_) or Small, One-Off Adjustments.

<br />

#### Internal Styles

Written **Inside a `<style>` Tag** within the Document’s `<head>`.

They Allow Page-Specific Styling **WITHOUT External Files**, BUT Reduce **Reusability**.

```html
<style>
  div {
    color: #444;
  }
</style>
```

> **Best For**: Prototypes, Single-Page Layouts, or Isolated Demos.

<br />

#### External CSS File

Links to a **Separate `.css` File** that Contains ALL Style Rules.

This is the **MOST Maintainable and Scalable** Approach (_Ideal for Multi-Page or Production-Level Projects_).

```html
<link rel="stylesheet" href="./style.css" />
```

> **Best For**: Real-World Projects where Modularity and Performance MATTER.

---

### 👨🏻‍💻 CSS Syntax

A Single CSS Instruction is Called a **Rule**, and it Defines _WHAT_ Element to Target and _HOW_ to Style it.

```css
selector {
  property: value;
  property: value; /* OPTIONAL `;` at the End */
}
```

A Rule Consists of:

- **Selector** → Identifies Which HTML Element(s) the Style Applies to.

- **Declaration Block** → the Portion Inside `{}` that Contains One or More Declarations.

- **Property** → the Aspect of Styling You Want to Change (_e.g., `color`, `font-size`_).

- **Value** → the Setting for that Property (_e.g., `blue`, `16px`_).

  > Use `/* Comment Here */` for Inline Notes and Documentation Inside Your Stylesheets.

---

### 🔤 Naming Rules for Identifiers

CSS Identifiers (_like **Class** and **ID Names**_) Follow Specific Rules to Ensure Compatibility and Consistency Across Browsers.

Here’s What to Keep in Mind When Naming Them:

<br>

**Starts With**

- A Valid Identifier **MUST Begin With** an Underscore (**`_`**), Hyphen (**`-`**), or a Letter (**`a–z`** / **`A–Z`**).

  > AVOID Starting with a Number.

<br>

**Allowable Characters**

- Identifiers **CAN Contain** Letters, Numbers, Hyphens (`-`), and Underscores (`_`).

- **Spaces and Special Characters** (`!`, `@`, `#`, etc.) are **NOT Allowed**.

<br />

**AVOID Reserved Keywords**

- NEVER Use Reserved Words or _HTML_ Tags like `div`, `span`, `class`, `id`, etc. as Identifiers.

  > They Might Cause Conflicts or Unexpected Behavior.

<br>

**Case Sensitivity**

- CSS is **Case-Sensitive**, Meaning `.class` and `.Class` are Treated as **Different**.

  ```css
  .myClass {
    color: blue;
  }
  .myclass {
    color: red;
  }
  ```

  > ALWAYS Stay Consistent in Your Naming Style.

<br>

**Kebab-Case Convention**

- The Most Common Naming Convention in CSS.

- Combine Multiple Words Using Hyphens (`-`), Like So:

  ```css
  .main-container {
    ...;
  }
  .btn-primary {
    ...;
  }
  ```

  > Stick to **kebab-case** for Classes and **camelCase** (_Optionally_) for IDs → Keeps Code Predictable & Clean.

<br>

**Descriptive and Meaningful**

- Use Names that Clearly Reflect the **Purpose or Role** of the Element.

  > Example → `.nav-bar`, `.main-header`, `.btn-primary`

---

### 🎯 Selectors

They’re the **Entry Point** of EVERY CSS Declaration → Determining _What Gets Styled and When_.

> Mastering Selectors = Gaining Precision and Control Over Your Design.

<br />

#### Universal Selector

- **`*`** → Selects **EVERY Element** on the Page.

  > Commonly Used for CSS **Resets** or **Global Defaults**.

<br />

#### Element, Class & ID Selectors

- **`div`** → Targets ALL `<div>` Elements.

- **`.class-name`** → Selects Elements that have a **Specific Class**.

  ```css
  .highlight {
    background-color: yellow;
  }
  ```

- **`#idName`** → Selects the **Element with a Unique ID**.

  ```css
  #mainTitle {
    font-size: 2rem;
  }
  ```

- **`div.class-name`** → Targets `<div>` Elements with a **Specific Class**.

  ```css
  div.card {
    border-radius: 8px;
  }
  ```

- **`div#idName`** → Targets the `<div>` Element with a **Specific ID**.

  ```css
  div#container {
    display: flex;
  }
  ```

  > Use **Classes** for Reusability and **IDs** for Unique, One-Off Styles.

<br />

#### Attribute Selectors

Used to Target Elements Based on Their **Attributes and Values**.

> Useful for Styling **Form Inputs**, **Links**, or ANY Element Based on Attributes.

```css
input[type="email"] {
  border-color: #3498db;
}
```

- `[attr]` → Matches Elements with the Given Attribute (_Regardless of Value_).

- `[attr="value"]` → Matches When the Attribute **EXACTLY Equals** the Value.

- `[attr^="value"]` → Matches When the Attribute **Starts With** the Value.

- `[attr$="value"]` → Matches When the Attribute **Ends With** the Value.

- `[attr*="value"]` → Matches When the Attribute **Contains** the Value ANYWHERE.

<br />

#### Grouping Selectors

- **`div, p`** → Targets **Multiple Elements at Once**.

  ```css
  div,
  p {
    color: #333;
  }
  ```

---

### 🖇️ Combinators

Combinators Define the **Relationships** Between Elements → They Tell CSS _How Elements are Connected_ (_Parent → Child → Sibling, etc._).

> Think of them as **Paths** Showing _How to Reach_ the Elements You Want to Style.

<br />

#### Descendant Combinator

**`div p`** → Selects **ALL `<p>` Elements Inside a `<div>`**, Whether They’re **Direct Children or Deeply Nested Descendants**.

```html
<div>
  <p>Direct Paragraph</p>
  <!-- ✅ -->

  <section>
    <p>Nested Paragraph</p>
    <!-- ✅ -->
  </section>
</div>

<p>Outside Paragraph</p>
<!-- ❌ -->
```

> Use When You Want to Target **ALL Nested Elements**, Regardless of Depth.

<br />

#### Child Combinator

**`div > p`** → Selects **ONLY the Direct Children `<p>` Elements** of `<div>`.

```html
<div>
  <p>Direct Paragraph</p>
  <!-- ✅ -->

  <section>
    <p>Nested Paragraph</p>
    <!-- ❌ -->
  </section>
</div>
```

> Perfect for **Fine-Grained Control** When You DON’T Want Nested Matches.

<br />

#### General (_Subsequent_) Sibling Combinator

**`div ~ p`** → Selects **ALL `<p>` Elements** That Come **After a `<div>`** (_But Share the **Same Parent**_).

```html
<section>
  <div>Div1</div>
  <p>Immediate Paragraph</p>
  <!-- ✅ -->
  <p>Another Paragraph</p>
  <!-- ✅ -->
</section>

<section>
  <p>Paragraph in Another Section</p>
  <!-- ❌ -->
</section>
```

> Think of `~` as “**ANY Following Sibling**”.

<br />

#### Adjacent (_Next_) Sibling Combinator

**`div + p`** → Selects the **FIRST `<p>` Element IMMEDIATELY After** a `<div>` (_With the Same Parent_).

```html
<section>
  <div>Div1</div>
  <p>Immediate Paragraph</p>
  <!-- ✅ -->
  <p>Another Paragraph</p>
  <!-- ❌ -->
</section>

<section>
  <p>Paragraph Inside Another Section</p>
  <!-- ❌ -->
</section>
```

> Use `+` for **Precise One-to-One Targeting** between Neighbors.

---

### 🏗️ Structural Pseudo-Classes

Used to **Select Elements Based on Their Position or Structure** within the HTML Document Tree.

They Help You **Target Specific Children**, **Detect Empty Nodes**, or **Apply Patterns** WITHOUT Extra Classes or IDs.

<br />

#### `:empty`

Selects Elements that have **NO Child Elements or Text Nodes** (_NOT Even Whitespace_).

> Useful for Detecting Placeholders, Empty Containers, or Unfilled Fields.

```html
div:empty { background-color: #32cd32; }
```

```html
<div></div>
<!-- ✅ -->
<div></div>
<!-- ❌ (has Whitespace) -->
```

<br />

#### `:first-child`

Targets the **First Child Element** of its Parent.

```css
ul li:first-child {
  font-weight: bold;
}
```

<br />

#### `:last-child`

Selects the **Last Child Element** within a Parent.

```css
ul li:last-child {
  border-bottom: none;
}
```

> Great for Styling Closing Elements, like the Final `<li>` or `<section>` in a List.

<br />

#### `:nth-child(n)`

Matches Elements Based on Their **Order WITHIN the Parent**, Regardless of Type.

```html
<style>
  li:nth-child(odd) {
    background: #313640;
  }
</style>

<ul>
  <li>Item 1</li>
  <!-- ✅ -->
  <li>Item 2</li>
  <li>Item 3</li>
  <!-- ✅ -->
  <li>Item 4</li>
</ul>
```

**Supports**:

- **Keywords** → `:nth-child(odd)` / `:nth-child(even)`

- **Numbers** → `:nth-child(3)`

- **Formulas** → `:nth-child(an + b)`

<br />

#### Advanced Pattern

Use the **`n of <selector>`** Syntax to Count _ONLY Elements Matching a Certain Selector_:

```html
<style>
  article > :nth-child(2 of .item) {
    font-size: 1.25rem;
  }
</style>

<article>
  <p class="item">Lorem ipsum</p>
  <p>Lorem ipsum dolor sit amet.</p>
  <p class="item">Lorem ipsum</p>
  <!-- ✅ -->
</article>
```

<br />

#### `:nth-of-type(n)`

Selects the **Nth Element of a Given Type** Among Its Siblings.

Unlike `:nth-child()`, it **IGNORES Other Element Types** in Between.

```html
<style>
  p:nth-of-type(2) {
    color: crimson;
  }
</style>

<div>
  <p>First Paragraph</p>
  <span>Some Span</span>
  <p>Second Paragraph</p>
  <!-- ✅ -->
  <p>Third Paragraph</p>
</div>
```

---

### 🧠 Logical Pseudo-Classes

These Pseudo-Classes Help You **Combine Logic Directly Inside Selectors**;

You Can Include, Exclude, or Conditionally Match Elements **WITHOUT Extra Classes or JS**.

> Think of them as CSS’s Way of Saying _“if This… then That”_.

<br />

#### `:not(selector)`

Selects **EVERY Element that DOESN'T Match** the Selector Passed in.

> Think of it as a **Filter** to Exclude Specific Elements from a Rule.

```html
<style>
  button:not(.primary) {
    opacity: 0.6;
  }
</style>

<button class="primary">Submit</button>
<button>Cancel</button>
<!-- ✅ -->
```

> **You Can Group Multiple Negations**
>
> `div:not(.hidden, .disabled)` → Exclude BOTH Classes at Once.

<br />

#### `:has(selector)`

Selects an Element **If it CONTAINS Another Element** Matching the Given Selector.

> It’s often Described as the **Parent Selector** CSS NEVER had (_UNTIL Now_).

```html
<style>
  article:has(img) {
    border: 2px solid MediumSeaGreen;
  }
</style>

<article>
  <p>No image here</p>
</article>

<article>
  <img src="image.jpg" />
  <!-- ✅ Parent <article> selected -->
</article>
```

> **You Can Combine Logic**
>
> `section:has(h1, h2):not(:has(img))` → Selects Sections with Headings but NO Images.

<br />

#### `:is(selector1, selector2, ...)`

Simplifies **Complex Selectors** by Letting You **Group Multiple Possibilities** under One Rule.

> It’s like Saying “Apply This to ALL of These” → WITHOUT Repeating Yourself.

```css
/* Before :is() */
header a,
footer a,
nav a {
  color: blue;
}

/* With :is() */
:is(header, footer, nav) a {
  color: blue;
}
```

---

### ⚖️ CSS Priority, Specificity & the Cascade

CSS Uses a **Layered Decision System** to Decide _Which Style Takes Control_ when Multiple Rules Target the SAME Element.

<br />

#### The Cascade Order (_Behind the Scenes_)

CSS Follows a **Strict Cascade Flow** to Determine the Final Style.

<blockquote style="scroll-x: auto; min-width: 300px; white-space: pre;">  1️⃣ Importance         (!important)
  2️⃣ Origin                   (Author > User > Browser)
  3️⃣ Cascade Layers (@layer)
  4️⃣ Specificity           (ID > Class > Tag)
  5️⃣ Source Order      (Last Rule Wins)
</blockquote>

- **Importance** → ANYTHING Marked `!important` Beats Normal Rules.

- **Origin** → Author (_You_) > User (_Custom CSS_) > Browser Defaults.

  > The Universal Selector `*` has a Specificity of **0**, Yet Can Still Override **Browser Defaults**.

- **Cascade Layers** → Introduced in CSS3 for Grouped Priorities (_e.g. `@layer base;`_).

- **Specificity** → Decides Conflicts _WITHIN_ the Same Layer.

- **Order of Appearance** → If ALL Else is Equal → The **Last Declared Rule Wins**.

<br />

#### The `!important` Override

```css
p {
  color: red !important;
}
```

`!important` **Overrides EVERYTHING**.

It’s the **Nuclear Option** in CSS → Powerful BUT Dangerous.

> **Use Sparingly**. Overusing `!important` Makes Debugging & Theming Painful.

<br />

#### Specificity Hierarchy

When Multiple Rules Compete from the **Same Layer**, CSS Calculates **Specificity** to Decide the Winner.

```txt
Inline Styles > #id > .class / [attribute] / :pseudo-class > <tag> / ::pseudo-element
```

> Logical Pseudo-Classes Add NO Specificity Weight on their Own.
>
> For `:is()`, the MOST Specific Selector within its Parentheses Sets the Overall Specificity.

```css
/* BOTH Target the Same Element */
p {
  color: red;
}
p {
  color: blue;
} /* This Wins */
```

If Two Selectors have the SAME Specificity → **The LAST One Defined Wins**.

<br />

#### The Source of Styles

When Styles Conflict, CSS Looks at **Where** They Come From.

```txt
Inline Styles > Internal / External Styles > HTML Attributes
```

- **Inline Styles** → Written Directly Inside the Element via `style=""`.

  > Have the **Highest Priority** (_UNLESS `!important` is Involved_).

- **Internal & External Styles** → Defined Inside a `<style>` Tag or Linked via `<link>`.

  > If BOTH Exist, the **Last One Loaded** **Wins**.

- **HTML Attributes** → Attributes like `width`, `height`, or `bgcolor` ONLY Set **Initial Defaults** and Have the **Lowest Weight**.

  ```html
  <img src="image.jpg" width="200" height="300" />
  ```

---

### 🌍 Global Values

CSS Provides a Set of **Universal Values** that Can be Used with _ANY Property_, Giving You Full Control Over How Styles Inherit, Reset, or Revert.

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 100px;">Value</th>
        <th style="min-width: 325px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>inherit</code></b></td>
        <td>Forces the Property to <b>Adopt the Value of Its Parent Element</b>.</td>
      </tr>
      <tr>
        <td><b><code>initial</code></b></td>
        <td>Resets the Property to Its <b>Default Value</b> <i>(Defined by the CSS Specification)</i>.</td>
      </tr>
      <tr>
        <td><b><code>unset</code></b></td>
        <td>Acts as <b><code>inherit</code></b> if the Property <i>Can be Inherited</i>, Otherwise Acts as <b><code>initial</code></b>.</td>
      </tr>
      <tr>
        <td><b><code>revert</code></b></td>
        <td>Reverts the Property to the <b>Browser’s <i>(User-Agent)</i> Default</b> Style.</td>
      </tr>
    </tbody>
  </table>
</div>

> These Values are Super Useful for “Resetting” or “Undoing” Styles WITHOUT Manually Rewriting Them.

---

### 🎨 Color Formats

Colors in CSS Can be Defined in **Multiple Ways**, EACH Offering Different Levels of **Readability, Control, and Precision**.

<br />

#### Hexadecimal (`#RRGGBB` or `#RGB`)

The MOST Common Format → Compact, Familiar, and Easy to Use.

- `#fff` → Same as `#ffffff` → Pure White.

- `#f2a` → Same as `#ff22aa`.

  > Great for **Quick Static Colors** and **Theme Palettes**.

<br />

#### HSL (`hsl(H, S%, L%)`)

Stands for **Hue**, **Saturation**, and **Lightness** → Making Color Adjustments _Human-Readable_.

```css
color: hsl(200, 80%, 50%);
```

- **Hue** → The Base Color (_0° = Red, 120° = Green, 240° = Blue_).

- **Saturation** → Intensity of the Color (_0% = Gray, 100% = Full Color_).

- **Lightness** → Brightness (_0% = Black, 50% = Normal, 100% = White_).

  > Commonly Used for Hover Animations → Slightly Adjust **Lightness (_±20%_)** for Smooth Color Transitions.

<br />

#### RGBA (`rgba(R, G, B, A)`)

Adds **Transparency Control** to the Classic RGB Model.

```css
color: rgba(255, 0, 0, 0.6); /* Semi-Transparent Red */
```

- The **A (_Alpha_)** Value Ranges From `0` (_Transparent_) → `1` (_Opaque_).

  > Perfect for Shadows, Overlays, and Layered Effects.

<br />

#### `currentColor`

Acts Like a **Built-In Variable**, Referencing the Element’s Computed `color`.

```css
button {
  color: royalblue;
  border: 2px solid currentColor; /* Inherits the Same Text Color */
}
```

> Keeps Colors **Consistent** and **Maintainable**, Especially in Theming Systems.

---

### 📏 CSS Units

CSS Units Define **How Size and Space are Measured** on a Web Page → from Font Sizes to Margins, Padding, and Layout Dimensions.

They’re Split into **Relative** and **Absolute** Units.

> ALWAYS Prefer **Relative Units** for Responsive, Scalable Designs.

<br />

#### Relative Units

Depend on **Other Elements** (_like the Parent or Root_), Making them More **Flexible** and **Dynamic**.

- **`rem`** → Relative to the **Root (`<html>`) `font-size`** (_Default = `16px`_).

  ```css
  font-size: 1.5rem; /* 24px if root is 16px */
  ```

  > Perfect for **Global Typography** → Scales Consistently Across the Page.

<br />

- **`em`** → Relative to the **Parent Element’s `font-size`**.

  ```css
  p {
    font-size: 1.2em; /* 1.2 × Parent Font Size */
  }
  ```

  > Great for **Nested Scaling**, but Be Careful → **Compounds Quickly**!

<br />

- **`%`** → Relative to the **Parent’s Dimensions** (`width`/`height`).

  ```css
  width: 80%; /* 80% of Parent Width */
  ```

  > Commonly Used for **Fluid Layouts**.

<br />

- **`vw` / `vh`** → `1vw` = 1% of Viewport Width; `1vh` = 1% of Viewport Height.

  ```css
  section {
    height: 100vh; /* Full Viewport Height */
  }
  ```

  > `vh` Often Breaks on **Mobile Browsers** (_due to Address Bar_).
  >
  > Use **`svh`** (_Small Viewport Height_) for Better Consistency:

  ```css
  height: 100vh;
  height: 100svh; /* Auto-Fallback */
  ```

<br />

- **`ch`** → Equal to the **Width of the Character `0`** in the Current Font.

  ```css
  max-width: 65ch;
  ```

  > Ideal for Setting **Readable Line Lengths** in Paragraphs.

<br />

- **`lh`** → Equal to the **Element’s `line-height`**.

  ```css
  .inline-icon {
    display: inline-block;
    width: 1lh;
    aspect-ratio: 1;
  }
  ```

  > Best for **Aligning Inline-Elements or Icons** to Text Baselines.

<br />

- **`calc()`** → Allows **Mathematical Expressions** Mixing Units.

  ```css
  width: calc(100% / 3 - 1rem);
  ```

  > Super Handy for **Dynamic Layout Adjustments**.

<br />

#### Absolute Units

Stay the **Same Regardless of Screen Size** → Great for **Precise Layouts**, but NOT for Responsive Design.

- **`px`** → Fixed Pixel Value (_Most Common Absolute Unit_).

  ```css
  border-width: 2px;
  ```

  > AVOID Using `px` for **Font Sizes** → Use **`rem`** or **`em`** Instead for Better Accessibility and Responsiveness.

---

### 📦 Box Model

EVERY Element in CSS is Treated as a **Rectangular Box** made up of Four Layers:

<img src="https://i.postimg.cc/QCJYSDPw/Picsart-25-10-24-21-36-23-791.jpg" alt="Box Model Diagram" style="max-width: 100%;" />

EACH Layer Affects the **Final Space** the Element Occupies on the Page.

<br />

By Default, the Browser Uses:

```css
box-sizing: content-box;
```

This Means the Declared `width` and `height` Apply **ONLY to the Content**, while `padding` and `border` are **Added on Top**, Increasing the Total Size.

> This Can Cause Layout Shifts and Alignment Issues when Padding or Borders are Added.

<br />

To Fix That, Apply a **Global Reset** Using:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

NOW, `padding` and `border` are **Included** within the Declared Dimensions → Making Layouts More **Predictable**, **Consistent**, and **Responsive**.

---

### 📐 Width & Height

Define How Wide and Tall an Element Appears in the Layout.

BOTH Values Can be Set in **Absolute** or **Relative Units**, and Their Behavior Changes Based on the **Display Type**.

<br />

#### Default in Block Elements

- **`width`** → Defaults to `auto`, which Makes the Element Stretch to Fill the **Available Horizontal Space** of its Parent.

  > `width: auto` = Adjusts Naturally (_Considers Margins, Borders, Padding_).
  >
  > `width: 100%` = Forces the Element to Fill **EXACTLY** the Parent’s Width (_Can Overflow if Padding or Borders Exist_).

  <div class="parent" style="width: 300px; background-color: #313640; color: white;">
    <div class="child-auto" style="box-sizing: border-box; width: auto; 
       padding: 20px; border: 4px solid red; margin: 10px;">
    width: auto
    </div>

    <div class="child-100" style="box-sizing: border-box; width: 100%; 
       padding: 20px; border: 4px solid green; margin: 10px;">
    width: 100%
    </div>
  </div>

<br />

- **`height`** → Depends ENTIRELY on the **Content Height**.

  - **Empty Block** → Height = `0` (_Invisible Box_).

  - **With Content** → Height Grows to Fit Content (`fit-content`).

    > `height: 100%` ONLY Works if the **Parent Has a Defined Height**.

<br />

#### Default in Inline Elements

- BOTH `width` and `height` are Set to `fit-content` by Default.

- They **CANNOT be Changed** Directly for Inline Elements (_like `<span>`_).

<br />

#### Hybrid Behavior with `inline-block`

Use to Keep Elements Inline **WHILE** Allowing Width & Height Control.

```css
span {
  display: inline-block;
  width: 100px;
  height: 30px;
}
```

<br />

#### `min-*` and `max-*`

```css
body {
  min-height: 100vh; /* Ensures Full Viewport Height */
  max-width: 100%; /* Prevents Unwanted Horizontal Scroll */
}
```

- **Width**

  - `min-width` → Sets the **Minimum Limit**, Expands if Content Requires More Space.

  - `max-width` → Sets the **Maximum Limit**, Prevents Unwanted Stretching.

<br />

- **Height**

  - `min-height` → Ensures the Element is NEVER Smaller than a Certain Height.

    > Prefer `min-height` Over Fixed `height` → it Adapts Gracefully to Dynamic Content.

  - `max-height` → Caps the Element’s Height and Clips Overflowing Content.

<br />

#### `width` Special Values

Control How an Element’s Width Responds to Its Content.

<br />

- **`fit-content`** → Expands Just Enough to Fit the Content (_NO Extra Space_).

  <p style="width: fit-content; background-color: #3973BF; color: white; padding: 5px;">
    Width <b>Adapts</b> to Content.
  </p>

- **`min-content`** → Shrinks UNTIL the **Longest Unbreakable Word** Fits (_Forces Line Breaks_).

  <p style="width: min-content; background-color: #3973BF; color: white; padding: 5px;">
    Lorem ipsum dol sit amet, consectetur adipiscing elit.
  </p>

- **`max-content`** → Keeps ALL Text on a **Single Line**, Ignoring Wrapping.

  <div style="width: 100%; overflow-x: auto;">
    <p style="width: max-content; background-color: #3973BF; color: white; padding: 5px;">
      This is a Long Sentence that will NOT Wrap, Even if the Screen Size is Small.
    </p> 
  </div>

<br />

#### `aspect-ratio`

Defines a **Proportional Relationship** Between Width and Height.

```css
/* Common Ratios */
aspect-ratio: 1; /* Perfect Square (1:1) */
aspect-ratio: 16 / 9; /* Widescreen Video */
aspect-ratio: 4 / 3; /* Classic Display */
aspect-ratio: 3 / 2; /* Photography Frame */
```

> `aspect-ratio` Applies ONLY to the **Content Box**, Ignoring `padding` and `border`;
>
> UNLIKE `width`/`height` under `box-sizing: border-box`.

<br />

#### Priority Rules

- If **BOTH** `width` **and** `height` are Defined → `aspect-ratio` is **Ignored**.

- If **ONE** Dimension is Defined → The Other is **Auto-Calculated** from the Ratio.

- If **NEITHER** is Defined → The Ratio is Based on the Element’s **Intrinsic Content Size**.

---

### 🔲 Padding & Margin

Control the **Spacing** Inside (`padding`) and Outside (`margin`) of an Element’s Box.

Used to Manage **Layout Flow**, **Visual Balance**, and **Whitespace**.

<br />

#### Shorthand Value Rules (_Clockwise Order_)

```css
padding: 10px 20px 30px 40px; /* T R B L */
margin: 10px 20px 30px; /* T L/R B  */
border-width: 5px 10px; /* T/B L/R  */
```

- **4 Values** → `Top` `Right` `Bottom` `Left`

- **3 Values** → `Top` `Right/Left` `Bottom`

- **2 Values** → `Top/Bottom` `Right/Left`

- **1 Value** → _Applies to ALL Sides_

  > **Percentage Values** are Calculated **Relative to the Element’s Width**;
  >
  > EVEN for **Top** and **Bottom** `padding`/`margin` → NOT Height!

<br />

#### Padding Vertical Centering

You can Create a **Visually Centered Effect** using Equal Vertical Padding:

```css
/* NO Fixed Height */
padding-block: 2rem; /* Equal top & bottom padding */
```

- Content Appears **Perfectly Centered** → Works **ONLY** if `height` is _NOT Explicitly Set_.

  > Avoid Setting `height` UNLESS Absolutely Needed → Padding Scales More Smoothly.

<br />

#### Responsive Padding

Use the **`min()`** Function for Dynamic, Scalable Spacing:

```css
padding-inline: min(10em, 10%); /* Left & Right padding */
```

- On **Large Screens** → `10em` (_smaller_) is Used.

- On **Small Screens** → `10%` (_smaller_) Takes Effect.

  > Ensures Consistent Padding Across Devices.

<br />

#### Margin Horizontal Centering

Centers a **Block-Level** Element Horizontally within its Container:

```css
.child-block-element {
  width: 70%;
  margin-inline: auto; /* Left & right margins */
}
```

- Element Occupies **70%** of the Parent’s Width.

- Remaining **30%** Splits EVENLY (_`15%` Left, `15%` Right_).

- Requires a Defined `width` (_< 100%_).

<br />

#### Margin Collapse

When Two **Vertical Margins Touch**, They **Merge into One**.

```css
div {
  margin-bottom: 30px;
}
p {
  margin-top: 20px;
}
```

Instead of `30px + 20px = 50px`,
ONLY the **Larger Margin** (`30px`) is Applied.

> Happens ONLY **Vertically** → Horizontal Margins NEVER Collapse.

---

### 🔳 Border & Outline

Used to **Visually Define** an Element’s Edges → Often for Emphasis, Focus States, or Layout Boundaries.

While **Borders** Affect Layout Size, **Outlines** do **NOT** (_They Sit *Outside* the Element Box_).

> **Debug Tip**:
>
> ```css
> *,
> *::before,
> *::after {
>   outline: 2px solid greenyellow;
> }
> ```

<br />

#### `-width`

Controls the **Thickness** of the Border or Outline.

```css
border-width: 2px;
outline-width: 4px;
```

> Default Browser Values May Vary, so Define it Explicitly for Consistency.

<br />

#### `-style`

Available Styles:

<div style="line-height: 2.5; vertical-align: middle;">
  <span style="border: 4px solid #3973BF;">solid</span> |
  <span style="border: 4px dotted #3973BF;">dotted</span> |
  <span style="border: 4px dashed #3973BF;">dashed</span> |
  <span style="border: 4px double #3973BF;">double</span> |
  <span style="border: 4px groove #3973BF;">groove</span> |
  <span style="border: 4px ridge #3973BF;">ridge</span> |
  <span style="border: 4px inset #3973BF;">inset</span> |
  <span style="border: 4px outset #3973BF;">outset</span> |
  <span style="border: 4px hidden #3973BF;">hidden</span> |
  <span style="border: 4px none;">none</span>
</div>

> Some 3D Styles (`groove`, `ridge`, `inset`, `outset`) Depend on **Color Brightness** to Create Light/Shadow Effects.

<br />

#### Shorthand Notation

Combine ALL Border Properties in **One Line** Using:

```css
border: 3px solid #313640;
```

**Order**: `width` → `style` → `color`

> The `style` Value is **MANDATORY** → Without it, the Border/Outline WON’T be Visible.

<br />

#### Border Individual Sides

You can Style **EACH Side Separately** using Directional Properties or Multiple Values.

```css
/* Top Right Bottom Left (Clockwise Order) */
border-width: 4px 6px 8px 10px;
border-style: solid groove dotted double;
border-color: DodgerBlue DarkOrange MediumSeaGreen Crimson;
```

Or Apply Borders **Individually** to Specific Sides:

```css
border-top: 4px solid DodgerBlue; /* Top Border */
border-right: 4px double Crimson; /* Right Border */
border-bottom: 4px dotted MediumSeaGreen; /* Bottom Border */
border-left: 4px groove DarkOrange; /* Left Border */
```

> Gives You Fine Control Over Each Side’s Appearance.

<br />

#### `border-radius`

Rounds the **Corners** of the Border Box.

- **Shorthand Order** → `top-left top-right bottom-right bottom-left`

  > `border-radius: 50%` on a **Square Element** → Creates a **Perfect Circle**.

<br />

Want Creative Asymmetry? Use the **Slash Syntax** to Separate _Horizontal_ and _Vertical_ Radii:

```css
border-radius: 30% 30% 30% 50% / 20% 40% 60% 80%;
```

> Great for Fancy Shapes & Smooth UI Design ([Try it Live here](https://9elements.github.io/fancy-border-radius/#30.30.30.52--.))

<br />

#### `outline-offset`

Creates **Space** Between the Element’s Border and Its Outline.

- **Positive Values** → Push the Outline **Away** (_Outset_)

- **Negative Values** → Pull It **Closer** (_Inset_)

  ```css
  button:focus {
    outline: 2px solid lime;
    outline-offset: 4px;
  }
  ```

  > Instead of `outline: none`, use **`outline-color: transparent`** for Accessibility-Friendly Focus States.

---

### ✂️ `overflow`

Defines **What Happens When Content Spills Out** of an Element’s Box → whether it’s **Clipped**, **Scrollable**, or **Visible**.

> The `overflow` Property Primarily Works on **Block-Level Elements**.
>
> It Requires a **Constrained Dimension** (_usually `height`_) for the **Vertical Axis**.

<br />

#### Common Values

Each Mode Controls How Extra Content is Displayed:

- **`overflow: visible;`** (_Default Behavior_)

  - Content Extends **OUTSIDE** the Element’s Box → NO Clipping, NO Scrollbars.

    <div style="overflow: visible; width: 150px; height: 50px; border: 1px solid #ddd; padding: 5px; background-color: #313640; margin-bottom: 1em; color: white;">
      This Content Overflows the Element's Box...
    </div>

<br />

- **`overflow: hidden;`**

  - Extra Content is **Clipped** and **NOT Visible** Outside the Element’s Bounds.

    <div style="overflow: hidden; width: 150px; height: 50px; border: 1px solid #ddd; padding: 5px; background-color: #313640; color: white; margin-bottom: 1em;">
      This Content Overflows but is Clipped and Not Visible Outside the Box.
    </div>

    > `border-radius` Alone DOESN’T Crop Images → Use **`overflow: hidden;`** to Properly Clip Them.

<br />

- **`overflow: scroll;`**

  - ALWAYS Displays Scrollbars, **Even If NOT Needed**.

    <div style="overflow: scroll; width: 150px; height: 50px; border: 1px solid #ddd; padding: 5px; background-color: #313640; color: white; margin-bottom: 1em;">
      This Content Overflows and Scrollbars are Added to View the Rest.
    </div>

<br />

- **`overflow: auto;`**

  - Adds Scrollbars **ONLY When Necessary**, Keeping Layouts Clean and Adaptive.

    <div style="overflow:auto; width:150px; height:50px; border:1px solid #ddd; padding:5px; background-color:#313640; color:white; font-size:0.9em; margin-bottom:1em;">
      Scrollbars Appear ONLY when NECESSARY, Otherwise Content Behaves Normally.
    </div>

<br />

#### Axis-Specific Control

You Can Define Overflow **INDEPENDENTLY** for Horizontal and Vertical Axes:

```css
overflow-x: hidden; /* Hides Horizontal Overflow */
overflow-y: scroll; /* Forces Vertical Scrollbar */
```

> `overflow-x` and `overflow-y` **Override** the Shorthand `overflow` when BOTH are Present.

---

### 🎚️ [Scrollbar](https://youtu.be/lvKK2fs6h4I?si=gdi0ZWWsseJlSizS)

<img src="https://i.postimg.cc/1zRjL949/Picsart-25-10-25-21-36-36-675.jpg" style="display: block; max-width: 100%;" alt="Scrollbar Anatomy" />

Controls How Scrollbars **Look**, **Behave**, and **Affect Layout** Across Different Browsers.

> **Scrollbar Styling is Browser-Specific** → WebKit Pseudo-Elements Work in **Chrome**, **Edge**, and **Safari**.

<br />

#### `::-webkit-scrollbar`

Targets the **Entire Scrollbar Track Container**.

```css
::-webkit-scrollbar {
  width: 12px; /* Vertical Scrollbar Width */
  height: 12px; /* Horizontal Scrollbar Height */
}
```

> Acts as the **Base Layer** for Custom Scrollbar Styling.

<br />

#### `::-webkit-scrollbar-track`

Styles the **Background Track** on which the Scrollbar Thumb Slides.

```css
::-webkit-scrollbar-track {
  background-color: #313640;
  border-radius: 6px;
  margin: 4px; /* Adds Space Around the Track */
}
```

> Think of the Track as the **Scroll Path** → Providing Context and Breathing Room for the Thumb.

<br />

#### `::-webkit-scrollbar-thumb`

Styles the **Draggable Handle** of the Scrollbar.

```css
::-webkit-scrollbar-thumb {
  background-color: #60656f;
  background-clip: padding-box;
  border: 2px solid transparent; /* Creates Inner Padding */
  border-radius: 6px;
}

::-webkit-scrollbar-thumb:hover {
  background-color: #7b8090;
}
```

> ALWAYS Add Interactive States like `:hover` and `:active` for a More **Responsive Feel**.

<br />

#### `scrollbar-gutter`

Prevents **Layout Shifts** when Scrollbars Appear or Disappear by Reserving Space for them.

> `scrollbar-gutter` is a **Modern CSS Standard** Supported More Broadly.

```css
.container {
  overflow: auto;
  scrollbar-gutter: stable; /* Keeps Scrollbar Space Reserved */
}
```

<div style="max-width: 100%; overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 200px;"><b>Value</b></th>
        <th style="min-width: 275px;"><b>Description</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>auto</code></b></td>
        <td>Default → Space Appears <b>ONLY When Needed</b>.</td>
      </tr>
      <tr>
        <td><b><code>stable</code></b></td>
        <td><b>ALWAYS Reserves</b> Scrollbar Space → Prevents Layout Jumping.</td>
      </tr>
      <tr>
        <td><b><code>stable both-edges</code></b></td>
        <td>Reserves Space on <b>BOTH Sides</b>, Ideal for <b>Centered Layouts</b>.</td>
      </tr>
    </tbody>
  </table>
</div>

> Using `scrollbar-gutter: stable;` Keeps Content from Shifting When Scrollbars Toggle (_a **Subtle but Vital UX Upgrade**_).

---

### 📍 `position`

Defines **How an Element is Placed in the Layout Flow** and **How it Responds to Positioning Properties**.

- **Default Value** → `static`

- When You Use **ANY Value Other than `static`**, the Element becomes **“Positioned”**, Meaning it Can Now Use `top`, `right`, `bottom`, and `left`.

  > Think of `position` as the Switch that _Activates_ Manual Control Over an Element’s Location.

<br />

#### Positioning Properties

These Properties Control **How Far an Element Shifts** Relative to its **Reference Point** (_Its Parent, Itself, or The Viewport → Depending on the `position` Type_).

| Property     | Effect                                              |
| ------------ | --------------------------------------------------- |
| **`top`**    | Moves the Element **DOWNWARD** from the Top Edge.   |
| **`bottom`** | Moves the Element **UPWARD** from the Bottom Edge.  |
| **`left`**   | Moves the Element **RIGHTWARD** from the Left Edge. |
| **`right`**  | Moves the Element **LEFTWARD** from the Right Edge. |

> **Negative Values** Move Elements in the **Opposite Direction**.

**Priority Rules**:

- If **BOTH `top` and `bottom`** are Defined → **`top` Wins**.

- If **BOTH `left` and `right`** are Defined → Depends on the **`direction`** Property (_`ltr` vs. `rtl`_).

<br />

#### `inset`

A Shorthand for Defining ALL Four Sides (`top`, `right`, `bottom`, `left`) **In One Go**.

```css
/* Top-Bottom | Left-Right */
inset: 1rem 2rem;

/* Skip a Side */
inset: auto 10px auto 10px;
```

> Using a **Negative `inset` Value** Creates an “Outward Push” → like a **Border Illusion**.

---

### 🧭 Position Types

Defines **HOW an Element Behaves** and **WHERE it Anchors** within the Layout.

EACH Type Determines its **Reference Point**, **Flow Behavior**, and **Responsiveness** to Offsets (`top`, `right`, `bottom`, `left`, or `inset`).

> Think of it Like Different _MODES_ of Spatial Behavior → from Flowing Naturally to Breaking Free from the Layout Grid.

<br />

#### `relative`

- Moves **Relative** to Its **Original Position**.

- Keeps Its Original Space in the Layout (_**Doesn’t Disrupt** the Flow_).

  > Commonly Used on **Parent Elements** for `position: absolute` **Children** to Reference.

<br />

#### `absolute`

Positions the Element **Relative to the Nearest Positioned Ancestor** (`position ≠ static`).

- If **NONE Exists**, It Falls Back to the **Viewport**.

- **Removed** from Normal Document Flow → **Doesn’t Occupy Space**.

- `width` Defaults to `fit-content` (NOT the Parent’s `width`).

<br />

**Centering Trick**:

```css
.element {
  position: absolute;
  inset: 0;
  margin: auto;
}
```

> Perfect for **Modal Boxes**, **Popups**, or **Centered Overlays**.

<br />

#### `fixed`

- Behaves Like `absolute`, BUT **Anchored to the Viewport**.

- Remains **Visible WHILE Scrolling**.

  ```css
  .loading-screen {
    position: fixed;
    inset: 0; /* Fills the Viewport */
    background: rgba(0, 0, 0, 0.6);
  }
  ```

  > Great for **Sticky Headers**, **Floating Buttons**, or **Fullscreen Loaders**.

<br />

#### `sticky`

Acts as a **Hybrid** Between `relative` and `fixed`.

- Starts in `relative` Mode → Scrolls Normally.

- **Becomes Fixed** Once It Hits the Defined Offset (_`top`, `left`, etc._).

- **Stays Stuck** UNTIL Its **Parent Container Ends**.

  > `sticky` ONLY Works Inside Scrollable Containers (`overflow: auto / scroll`).

<br />

#### Percentage (`%`) Values

How `%` Offsets are Calculated Depends on the **Position Type**:

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 200px;">Type</th>
        <th style="min-width: 225px;"><code>%</code> Relative To</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>relative</code></b> / <b><code>sticky</code></b></td>
        <td>Element’s <b>Own Dimensions</b></td>
      </tr>
      <tr>
        <td><b><code>absolute</code></b> / <b><code>fixed</code></b></td>
        <td><b>Parent’s Dimensions</b></td>
      </tr>
    </tbody>
  </table>
</div>

> `inset: 0;` Stretches the Element to **Fill Its Parent** (_for `absolute` / `fixed`_).

---

### 📚 `z-index`

Controls the **Stacking Order** of Elements Along the _Z-Axis_ → Which Element Appears **In Front** or **Behind** Others.

> Think of It Like Layers in Photoshop.

- **Higher Value** → Element Appears **Above**.

- **Lower Value** → Element Appears **Below**.

- **Default** → `auto` (_Treated as `0` When Compared_).

  > **`z-index` Has NO Effect** Unless the Element is **Positioned** (`position ≠ static`).

<br />

#### Stacking Context

A **Stacking Context** is a **3D Layering System** that Determines How Elements Overlap Along the Z-Axis.

> EACH Context is Independent → A Child’s `z-index` is [Limited by Its Parent’s Layer](https://www.youtube.com/watch?v=xBPgSc_62rw).

<br />

#### How Stacking Contexts are Created

A New Stacking Context Forms When an Element:

- Has a **Position Value ≠ `static`** and a **Defined `z-index`**.

- [Features Creating Stacking Context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Stacking_context).

  > If Two Elements Have the **Same `z-index`**, the One that Appears **Later in the HTML** Stacks on Top.

<br />

#### The `isolation` Property

`isolation` Controls Whether an Element **Creates Its Own Stacking Context** (_WITHOUT Needing a Transform or `z-index`_).

```css
.container {
  isolation: isolate; /* Forces a New Stacking Context */
}
```

- `isolation: isolate` → Creates a **New Layer**, Preventing Child Elements from Mixing with Outer Layers.

- `z-index: 0` → Also Creates a Context, **BUT Affects the Element’s Order** in Its Parent Layer.

  > Use `isolation: isolate` When You Want to **Contain z-index Chaos** WITHOUT Disturbing the Parent’s Layout Order.

---

### 🌊 `float`

Originally Designed for **Text Wrapping Around Images** → Think _Magazine or Newspaper Layouts_.

Today, `float` is **Rarely Used for Layouts**, but still Handy for **Specific Wrapping Effects**.

<br />

#### Basic Values

| Value   | Behavior                                                              |
| :------ | :-------------------------------------------------------------------- |
| `none`  | Element Stays in the Normal Flow (_Default_).                         |
| `left`  | Element Floats to the **Left** → Next Content Wraps on the **Right**. |
| `right` | Element Floats to the **Right** → Next Content Wraps on the **Left**. |

<br />

#### `clear`

Defines How the **Next Element** Should Behave Relative to Floating Elements.

| Value   | Effect                                              |
| :------ | :-------------------------------------------------- |
| `left`  | Moves Element below **Left** Floats.                |
| `right` | Moves Element below **Right** Floats.               |
| `both`  | Moves Element below **ALL Floats** (_Most Common_). |

> Think of it as an _Invisible Barrier_ that Prevents Content from Wrapping Around Floats.

<br />

#### Clearfix Hack

When Elements Inside a Container are Floated, the Parent often **Collapses** (_since Floats DON’T Expand its Height_).

To Fix that, Apply the **Clearfix Hack** → it Forces the Parent to _Acknowledge its Floated Children_.

```css
.clearfix::after {
  content: "";
  display: table;
  clear: both;
}
```

> The Pseudo-Element Behaves like an Invisible Block that “Clears” the Floats, Keeping the Container Intact.

<br />

#### `shape-outside`

<img src="https://cdn-media-1.freecodecamp.org/images/vQzt1aSIC6nhjSedXPFo3fFGZkCshyK0jwTj" style="display:block; margin:12px 0; max-width:100%;" />

Enables Text to **Flow Around Custom Shapes**, NOT just Rectangles → Perfect for Creative Layouts.

> MUST be Used on a **Floated Element**, or it WON’T Work!

```css
img {
  float: left;
  width: 200px;
  aspect-ratio: 1;
  shape-outside: circle(50%);
  clip-path: circle(50%); /* OPTIONAL: Matches Visual Shape */
}
```

**Accepts**:

- `circle()` → Circular Wrapping.

- `polygon()` → Complex Shapes (_Defined by Coordinates_).

- `url()` → Uses an Image Mask to Define Wrapping Area.

<br />

#### `shape-margin`

Adds **Extra Padding** Between Text and the Defined Shape → like a Margin that Follows the Curve.

```css
img {
  shape-outside: circle(50%);
  shape-margin: 10px;
}
```

> If the Spacing DOESN’T Behave as Expected, Fall Back to `margin` for Consistent Results.

---

### 🎪 Flexbox

---

### 📊 Grid

---

### 🌅 Background

Defines How an Element’s **Background Layer** is **Rendered** (_including **Colors**, **Images**, and their **Placement**_).

It’s one of CSS’s Most Creative Properties, Blending BOTH **Design** and **Functionality**.

<br />

#### `background-color`

Sets the **Base Color** behind the Element’s Content and Images.

```css
background-color: crimson;
```

- **Default** → `transparent`

- Accepts **Named Colors**, **HEX**, **RGB**, **HSL**, and even **CSS Variables**.

<br />

#### `background-image`

Applies an **Image**, **Gradient**, or **Pattern** as the Background.

> If You Use BOTH **`background-color`** and **`background-image`**, the Color Will **Show Through Transparent Areas** of the Image.

```css
background-image: url("./images/texture.png");
```

- **Usage** → Define the Source with `url('')`

- It’s Best to Use **Relative Paths** (`./` or `../`) and Wrap them in **Quotes** for Consistency.

  > You can Layer Multiple Images by Separating them with Commas — the **First One** Listed is **On Top**:
  >
  > ```css
  > background-image: url("overlay.png"), url("base.jpg");
  > ```

<br />

#### `background-position`

Defines **Where** the Background Image is **Placed** within the Element.

```css
background-position: center; /* Centers Horizontally & Vertically */
```

- **Default** → `left top`

- **Keywords** → `top`, `center`, `bottom`, `left`, `right`

- **Coordinates** → You can use Lengths or Percentages:

  ```css
  background-position: 50% 30%; /* X Y */
  ```

  > If You Provide **One Value**, the Other **Defaults to `center`** (_e.g. `background-position: right;` = `right center`_).

<br />

#### `background-size`

Controls **How the Image Scales** to Fit Its Container.

<div style="max-width: 100%; overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 125px"><b>Value</b></th>
        <th style="min-width: 325px"><b>Description</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>auto</code></b></td>
        <td>Keeps the image’s <b>Natural Size</b> (<i>Default</i>).</td>
      </tr>
      <tr>
        <td><b><code>cover</code></b></td>
        <td><b>Fills</b> the Container Completely → May <b>Crop</b> but Preserves <b>Aspect Ratio</b>.</td>
      </tr>
      <tr>
        <td><b><code>contain</code></b></td>
        <td>Fits the Entire Image <b>WITHIN</b> the Container → May <b>Leave Gaps</b>.</td>
      </tr>
      <tr>
        <td><b><code>&lt;length&gt;</code> / <code>&lt;percentage&gt;</code></b></td>
        <td>
          Manually Define the Image’s Width/Height.<br />
          If ONLY One Value is Given, the Other Defaults to <b><code>auto</code></b>.
        </td>
      </tr>
    </tbody>
  </table>
</div>

> **`cover`** is Ideal for Full-Screen Backgrounds.
>
> **`contain`** is Best when the Full Image MUST Remain Visible.

<br />

#### `background-repeat`

Defines **How** and **Where** a Background Image is **Repeated** within its Container.

<div style="max-width: 100%; overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 125px;"><b>Value</b></th>
        <th style="min-width: 325px;"><b>Description</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>no-repeat</code></b></td>
        <td>The Image Appears <b>Once ONLY</b> (<i>NO Tiling</i>).</td>
      </tr>
      <tr>
        <td><b><code>repeat-x</code></b></td>
        <td>Repeats <b>Horizontally</b> Across the X-Axis.</td>
      </tr>
      <tr>
        <td><b><code>repeat-y</code></b></td>
        <td>Repeats <b>Vertically</b> Down the Y-Axis.</td>
      </tr>
      <tr>
        <td><b><code>repeat</code></b></td>
        <td>Repeats in <b>BOTH Directions</b> (<i>default</i>).</td>
      </tr>
    </tbody>
  </table>
</div>

> Combine it with `background-size: cover` or `contain` for Perfect Scaling and Alignment.

<br />

#### `background-attachment`

Controls Whether the **Background Image Scrolls** with the Page or Stays **Fixed** in Place.

```css
background-attachment: fixed;
```

- **Default** → `scroll` (_Moves with the Element_)

- **Common Value** → `fixed` (_Locks to the Viewport_)

  > The **`fixed`** Value DOESN’T work on ALL Mobile Browsers (_Use it Carefully_).

<br />

#### [`mask-image`](https://youtu.be/L1yU9-QRO48?si=5rkbLgeVOCvS61Cu)

Applies a **Mask Layer** to Reveal or Hide Parts of an Element, Based on the **Transparency** of the Mask Image.

```css
mask-image: url("./mask-shape.png");
mask-size: cover;
mask-position: center;
mask-repeat: no-repeat;
```

- Works **SIMILARLY** to `background-image`, and You Can Also Control its **Size**, **Position**, and **Repeat**.

- Great for **Revealing Shapes**, **Logo Reveals**, or **Creative Transitions**.

  > Think of it Like an **Invisible Stencil** → the Visible Parts of the Mask Remain; the Transparent Ones Disappear.

<br />

**Helpful Tools**:

- **Free Assets** → [Pexels](https://www.pexels.com/) | [Pixabay](https://pixabay.com/) | [Vecteezy](https://www.vecteezy.com/)

- **Video Cutter** → [123Apps](https://online-video-cutter.com/)

- **Video to GIF Converter** → [EzGIF](https://ezgif.com/)

<br />

#### `linear-gradient()`

Creates a **Smooth Color Transition** Between Two or More Colors (_Often Used as a Background_).

```css
background-image: linear-gradient(to right, #ff6b6b, #4ecdc4);
```

- **Default** → `to bottom`

- **Directions** → `to top`, `to left`, `to right`

- **Diagonal** → Combine Two Keywords for a **Diagonal Effect** (_e.g. `to bottom right`_) or Use a **Specific Angle** (_e.g. `45deg`, `135deg`_).

  ```css
  background-image: linear-gradient(45deg, red, blue);
  ```

- **Color Stops** → Define Colors with **OPTIONAL Position Values** (_Percentages or Lengths_):

  ```css
  background-image: linear-gradient(to right, red, yellow 30% 70%, green);
  ```

  > The **First** and **Last** Colors Default to `0%` and `100%` Respectively, So You ONLY Need to Specify Positions for **Intermediate Stops**.

---

### ✏️ Text

Used to Control the **Look, Flow, and Emphasis** of Typography across Your Design.

<br />

#### Text Color

Specifies the **Color of the Text** inside an Element.

```css
p {
  color: #333;
}
```

> You Can Use **Named Colors**, **HEX**, **RGB**, **HSL**, or Even **CSS Variables**.

<br />

#### Gradient Text Effect

Apply a **Smooth Gradient** to Text Using `background-clip` and `text-fill-color`.

> Perfect for **Hero Headers**, **Logos**, or **Highlight Words**.

```css
h1 {
  background-image: linear-gradient(45deg, #12c2e9, #c471ed, #f64f59);

  /* Text Takes on its Own Background Gradient */
  color: transparent;
  background-clip: text;
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

> `-webkit-text-fill-color` is Needed for FULL Browser Support.

<br />

#### `text-align`

Controls the **Horizontal Alignment** of Text and Inline-Level Elements inside a **Block Container**.

| Value         | Description                                                    |
| :------------ | :------------------------------------------------------------- |
| **`left`**    | Aligns Text to the **Left** (_Default_).                       |
| **`center`**  | Centers Text within its Container.                             |
| **`right`**   | Aligns Text to the **Right** Edge.                             |
| **`justify`** | Expands Text so **BOTH Edges** Align Evenly (_like in Print_). |

> Use `justify` for **Long Paragraphs** → it Gives a Clean, Newspaper-Like Look.

<br />

#### `direction`

Defines the **Flow Direction** of Text (_Especially Important for **Multilingual Content**_).

| Value     | Description                                              |
| :-------- | :------------------------------------------------------- |
| **`ltr`** | Left-to-Right (_Default, Used in English, French, etc._) |
| **`rtl`** | Right-to-Left (_Used in Arabic, Hebrew, Persian, etc._)  |

> When using `direction: rtl;`, also Consider Adding `text-align: right;` for Proper Layout Alignment.

<br />

#### `text-decoration`

Adds or Removes **Decorative Lines** to Text Such as **Underlines, Overlines, or Strikethroughs**.

| Value              | Description                                           |
| :----------------- | :---------------------------------------------------- |
| **`none`**         | Removes ALL Decoration (_Default for Most Elements_). |
| **`underline`**    | Draws a Line Below the Text.                          |
| **`overline`**     | Draws a Line Above the Text.                          |
| **`line-through`** | Draws a Strike Through the Middle of the Text.        |

> Avoid Underlining **Non-Link Text**, as it Can Confuse Users Who Expect Underlined Text to be Clickable.

<br />

#### `text-transform`

Controls How the **Text Capitalization** Appears (_Useful for **Buttons, Headings**, or **Uniform Formatting**_).

| Value            | Description                                |
| :--------------- | :----------------------------------------- |
| **`none`**       | Keeps Text As-Is (_Default_).              |
| **`uppercase`**  | Converts ALL Letters to Uppercase.         |
| **`lowercase`**  | Converts ALL Letters to Lowercase.         |
| **`capitalize`** | Capitalizes the First Letter of EACH Word. |

> Great for **Consistent Visual Styling** → ALL-Caps **Navigation Menus** or **Headline Emphasis**.

<br />

#### Text Spacing

Controls the **Distance between Letters, Words, and Lines**, Directly Influencing **Readability and Layout Rhythm**.

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px;">Property</th>
        <th style="min-width: 300px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>letter-spacing</code></b></td>
        <td>Adjusts Space <b>Between Individual Letters</b> <i>(Used to Improve Readability or Achieve a Certain Visual Tone)</i>.</td>
      </tr>
      <tr>
        <td><b><code>word-spacing</code></b></td>
        <td>Adjusts Space <b>Between Words</b>.</td>
      </tr>
      <tr>
        <td><b><code>line-height</code></b></td>
        <td>Defines the <b>Vertical Space</b> between Lines of Text <i>(the <b>Line Box</b>)</i>.</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### Vertical Centering with `line-height`

You Can Use `line-height` to **Vertically Center Text** if the Content is **ONLY One Line**.

```css
.center {
  height: 200px;
  line-height: 200px;
  text-align: center;
}
```

<br />

#### Understanding `line-height` Units

<div style="max-width: 100%; overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 200px;"><b>Syntax</b></th>
        <th style="min-width: 300px;"><b>Behavior</b></th>
     </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>line-height: 1.5</code></b></td>
        <td>Unitless → Relative to the Element’s Own <code>font-size</code> (<i>Recommended for Flexible, Scalable Layouts</i>).</td>
      </tr>
      <tr>
        <td><b><code>line-height: 150%</code></b></td>
        <td>Uses Percentage → Computed from the <b>Parent Element’s</b> <code>font-size</code>.</td>
      </tr>
      <tr>
        <td><b><code>line-height: 24px</code></b></td>
        <td>Fixed Height → Consistent Regardless of <code>font-size</code>, but Less Adaptable.</td>
      </tr>
    </tbody>
  </table>
</div>

> Use a **Unitless Value** like `1.5` for Consistent Vertical Rhythm Across Different Font Sizes.

<br />

#### `white-space` Control

Controls How **Spaces** and **Line Breaks** are Handled within an Element.

> Works Most Noticeably when the **Content Width Exceeds** the **Container Width** → that’s when Wrapping or Overflow Behavior Kicks in.

- **`white-space: normal`**

  <div style="white-space: normal; width: 200px; border: 1px solid #ddd; margin-bottom: 1em; padding: 5px;">
    <b>This Text</b> Collapses Multiple Spaces into a Single One and <b>WRAPS</b> onto New Lines as Needed.
  </div>

<br />

- **`white-space: nowrap`**

  Keeps Text **On a Single Line**, Even when it Overflows the Container.

  <div style="white-space: nowrap; width: 200px; border: 1px solid #ddd; margin-bottom: 1em; padding: 5px;">
    <b>This Text</b> Collapses Whitespace but Stays on a <b>Single Line</b> → Even if it Overflows (<i>NO Wrapping</i>).
  </div>

<br />

- **`min-width: fit-content`**

  Makes an Element **Shrink to Fit** its Content → WITHOUT Forcing Overflow like `nowrap` Does.

  <div style="white-space: nowrap; min-width: fit-content; width: 200px; border: 1px solid #ddd; margin-bottom: 1em; padding: 5px;">
    I ONLY Take up the Space <b>I Need</b> → NO Extra Overflow Here!
  </div>

  > `min-width: fit-content` Adapts Better in Responsive Layouts since it Respects the Content Size _AND_ Available Space.

<br />

#### `word-break` vs `overflow-wrap`

Used to Handle **Long, Unbreakable Strings** that Might Overflow their Container.

- **`word-break: break-all`**
  Forces Breaks **Between any Characters** when Needed.

  <div style="width: 200px; word-break: break-all; border: 1px solid #ddd; padding: 5px; margin-bottom: 15px;">
    ThisIs@VeryLongWordThatWillBeBrokenIntoSmallerPiecesIfTheContainerIsSmaller.
  </div>

  > Aggressive, Breaks ANYWHERE.

- **`overflow-wrap: break-word`**
  Breaks **ONLY when Absolutely Necessary**, Keeping Text Neater.

  <div style="width: 200px; overflow-wrap: break-word; border: 1px solid #ddd; padding: 5px; margin-bottom: 15px;">
    ThisIs@VeryLongWordThatWillBeBrokenOnlyIfItHasToToFitTheContainer.
  </div>

  > Polite, Breaks ONLY when Needed.

<br />

#### `text-overflow`

Defines **How Text is Displayed when it Exceeds** the Container’s Width.

Commonly Used to **Truncate Overflowing Text** with an Ellipsis (`...`):

```css
.ellipsis {
  white-space: nowrap; /* Prevents Text Wrapping */
  overflow-x: hidden; /* Hides the Overflowing Text */
  text-overflow: ellipsis; /* Adds "..." to Indicate Cutoff */
}
```

> Combine this with the HTML `title=""` Attribute to Display the **Full Text as a Tooltip** when Hovering.

---

### ✍🏻 Font

Defines How **Text is Displayed**, Controlling its **Typeface**, **Size**, **Weight**, and **Style**.

> Fonts Shape NOT Only _Readability_ but Also _Visual Personality_.

<br />

#### `font-family`

Specifies the **Typeface** Used to Render Text.

- **Web Safe Fonts** → [List of Web Safe Fonts](https://www.w3schools.com/CSSref/CSS_websafe_fonts.php)

  > These Fonts are Commonly Available on Most Devices, Ensuring Consistent Display Across Platforms.

- **Font Fallbacks** → You Can Specify **Multiple Fonts** as Fallbacks, Separated by Commas.

  ```css
  p {
    font-family: Tahoma, Verdana, sans-serif;
  }
  ```

  > ALWAYS Include at Least One **Generic Family** (_like `serif`, `sans-serif`, or `monospace`_) at the End;
  >
  > This Ensures the Text Remains Legible Even if Custom Fonts Fail to Load.

<br />

- **Google Fonts** → [Explore Google Fonts](https://fonts.google.com/)

  The Easiest Way to Use Free, Optimized Web Fonts.

  - **Link Method** (_Add inside `<head>` of Your HTML File_)

    ```html
    <link
      href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap"
      rel="stylesheet" />
    ```

    > The **Link Method** Loads Fonts _FASTER_ and is Recommended for Production.

  - **@import Method** (_Place at the Top of Your CSS File or `<style>` Block_)

    ```css
    @import url("https://fonts.googleapis.com/css2?family=Poppins:wght@400;600&display=swap");

    body {
      font-family: "Poppins", sans-serif;
    }
    ```

    > The **`@import` Method** is Simpler but Slightly _SLOWER_, as It Waits for CSS to Load First.

<br />

#### `font-size`

Determines the **Visual Size** of Text.

- **Default Value** → `1rem` = Browser Default, Usually `16px`.

  ```css
  p {
    font-size: 1.125rem; /* Scales with User Settings */
  }
  ```

  > For Better **Accessibility** and **Responsiveness**, Use _Relative Units_ (`rem`, `em`) Instead of Fixed Pixels (`px`).

<br />

#### Responsive `font-size`

Allows Dynamic Scaling Across Screen Sizes (_Ideal for Headings and Hero Text_).

```css
font-size: clamp(1.8rem, calc(7vw + 1rem), 5rem);
```

- **`vw`** → Makes Font Scale Fluidly with Viewport Width.

- **`clamp()`** → Sets a **Min**, **Preferred**, and **Max** Value → Prevents Over- or Under-Scaling.

- **`calc()`** → Adds Mathematical Control (_Blend `vw` and `rem` for Smarter, More Natural Sizing_).

  > Combine `clamp()` with `line-height` for a Perfectly Balanced Layout That Adapts Gracefully on ANY Screen.

<br />

#### `font-weight`

Controls the **Thickness** (_or Boldness_) of Text Characters.

- Ranges from `100` to `900` in Steps of `100`.

  > Some Fonts DON’T Support ALL Intervals → They’ll Snap to the Closest Available One.

- **`normal`** → Equivalent to `400` (_Default Weight_).

- **`bold`** → Equivalent to `700`.

  > To Use Multiple Weights from Google Fonts, Import Them Explicitly (_Otherwise, ONLY `400` Is Loaded by Default_).

<br />

#### `font-style`

Defines Whether the Text Should Be Displayed in **Italic**, or **Normal** Form.

- **`normal`** → Default, Upright Style (_NO Italics_).

- **`italic`** → Uses a True Italic Typeface (_If Available_).

  > ALWAYS Prefer **True Italic** Variants When Possible → _Oblique Simulation_ Can Look Awkward, Especially in Serif Fonts.

---

### 🔏 `@font-face`

Allows You to **Load Custom Fonts Locally** (_WITHOUT Depending on **CDNs** or External Sources_).

> Ideal for **Performance Optimization** and **Guaranteed Availability**, Even Offline.

<br />

#### How It Works

- **Download** the Desired Font from [Google Fonts](https://fonts.google.com/) or Any Reliable Source.

- Use [Kombu](https://kombu.kanejaku.org/) to **Convert** Fonts to `.woff2` or `.woff`.

  > These Formats Are **Lightweight**, **Web-Optimized**, and Preferred Over `.ttf` or `.otf`.

<br />

#### Define Font Faces

```css
@font-face {
  font-family: "CustomFont";
  src: url("./assets/fonts/font-regular.woff2") format("woff2"), url("./assets/fonts/font-regular.woff")
      format("woff");
  font-weight: 400; /* normal */
  font-style: normal;
}
```

<br />

#### Key Rules

- **`font-family`** → Give the Font a Custom Name (_e.g., `"CustomFont"`_) to Reference Later in CSS.

- **`src`** → Lists the Font Files; the Browser Uses the **First Supported Format** (_Prioritize `.woff2`_).

- **`font-weight` / `font-style`** → Labels the File’s Variant.

  > Always Match the **Actual Font Weight/Style** (_e.g., a Thin Font Shouldn’t be Labeled as `bold`_).
  >
  > Declare **EACH Variant Separately** (_`regular`, `bold`, `italic`, etc._) → Missing Definitions Force Browsers to **Fake Styles** (_and It Looks Awful_).

---

### 🌘 Shadows

Add **Depth**, **Dimension**, and a Touch of **Realism** to Elements and Text.

Shadows Help Differentiate Layers, Making the Interface Feel More _Tactile_ and _Dynamic_.

<br />

#### `box-shadow`

Applies Shadow to **Block-Level Elements** like Cards, Buttons, and Containers.

**Value Order**:

```txt
h-shadow v-shadow blur spread color inset
```

- **`spread`** → Controls How Far the Shadow Expands.

- **`inset`** → Converts the Shadow from **Outer** to **Inner**.

- [Box Shadow Generator](https://html-css-js.com/css/generator/box-shadow/)

  > You Can Apply **Multiple Shadows** by Separating Them with Commas (`,`).

<br />

#### `drop-shadow`

Unlike `box-shadow`, **`filter: drop-shadow()`** Applies Shadows **ONLY to the Visible (_Non-Transparent_) Parts** of an Image or SVG.

<img src="https://css-irl.info/drop-shadow-01.jpg" style="max-width: 100%;" alt="drop-shadow vs. box-shadow">

```css
svg {
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.6));
}
```

> Perfect for **PNG Images**, **SVGs**, and **Icons** with Transparent Backgrounds.

<br />

#### `text-shadow`

Applies Shadow to **Text** for Emphasis or Depth.

**Value Order**:

```txt
h-shadow v-shadow blur color
```

- [Text Shadow Generator](https://html-css-js.com/css/generator/text-shadow/)

- Supports **Multiple Shadows** (_`,` Separated_).

  > Subtle Shadows Improve Readability Against Complex Backgrounds (_But AVOID Heavy Blur or High Opacity for Body Text_).

---

### 👻 Pseudo-Elements

Used to **Style or Inject Virtual Elements** that DON’T Exist in the HTML (_PERFECT for **Decorations**, **Overlays**, or **Content Enhancements**_).

```css
selector::pseudo-element {
  property: value;
}
```

<blockquote>
  Pseudo-Elements <b>CAN’T be <mark>Highlighted or Selected</mark></b> by the User (<i>like Real Text Can</i>).
</blockquote>

<br />

#### `::before` & `::after`

Used to Insert Virtual Content **Before** or **After** an Element’s Content (_Commonly for **Icons**, **Shapes**, or **Visual Effects**_).

> Replaced Elements (_like `<img>`_) **Do NOT Support** Pseudo-Elements.

```css
.card::before {
  content: "";
  position: absolute;
  inset: 0;
  background-color: rgba(0, 0, 0, 0.3);
  pointer-events: none; /* Prevents Blocking Clicks */
}
```

**Requirements**:

- MUST Include a `content` Property (_Even if Empty → `content: ''`_).

- Set a `display` Value (`block` / `inline-block`).

- Define Dimensions (`width`, `height`) → Default Collapses to `0`.

- Position with `position: absolute` for Overlays or Effects.

  > `%` Values are Relative to the **Parent Element**.

<br />

#### `::selection`

Styles the **Portion of Text** Selected by the User.

```css
::selection {
  background: gold;
  color: black;
}
```

**Supported Properties**:

- `color`

- `background-color`

- `text-shadow`

- `text-decoration`

  > Used for **Branding** or **Readability Enhancements** during Text Selection.

<br />

#### `::first-letter` & `::first-line`

Target Specific **Typographic Portions** of Text (_Perfect for Editorial Styling_).

> Work ONLY on **Block-Level Elements** (_NOT Inline Text_).

```css
p::first-letter {
  font-size: 2rem;
  font-weight: bold;
  color: crimson;
}
```

<div style="max-width: 100%; overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px"><b>Pseudo-Element</b></th>
        <th style="min-width: 225px"><b>Affects</b></th>
        <th style="min-width: 200px"><b>Example Use</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>::first-letter</code></td>
        <td>The <b>First Character</b> in a Block</td>
        <td>Stylized Drop Caps</td>
      </tr>
      <tr>
        <td><code>::first-line</code></td>
        <td>The <b>First Line</b> of Text</td>
        <td>Fancy Paragraph Intros</td>
      </tr>
    </tbody>
  </table>
</div>

---

### 🎩 `transform`

Applies **2D or 3D Visual Changes** Such as **Movement**, **Rotation**, or **Scaling** (_WITHOUT Altering the Document’s Layout Flow_).

> When Used, `transform` **Creates a New Stacking Context**, Which Can Affect How `z-index` and Positioning Behave.

<br />

#### `translate(x, y)`

Moves an Element **Along the X and Y Axes** → Perfect for Creating Slide-In Effects, Dynamic Hovers, or Active States.

```css
.item {
  transform: translate(50px, 20px);
}

.item-alt {
  transform: translate(30px); /* = 30px, 0 (Y Defaults to 0) */
}
```

> Percentages in `translate()` are Based on the **Element’s Own Size**, _NOT_ Its Parent’s (_`translateX(50%)` = Half of the Element’s Width_).

<br />

#### `rotate(angle)`

Rotates an Element Around its Origin → Great for **Spinners, Loaders,** and **Dynamic Animations**.

```css
.loader {
  transform: rotate(45deg);
}
```

- **Positive Values** → Rotate **Clockwise**.

- **Negative Values** → Rotate **Counterclockwise**.

<br />

#### `scale(x, y)`

Changes the **Size** of an Element → Perfect for Hover Effects, Emphasis, or Transitions.

```css
.image {
  transform: scale(1.2, 0.9);
}

.icon {
  transform: scale(1.5); /* Y inherits X = scale(1.5, 1.5) */
}
```

> Using a **Negative Value** Flips the Element Across that Axis, Creating a **Mirror Reflection**.

<br />

#### Individual Transform Properties

You Can Now Use **Individual Transform Functions** Directly → NO Need to Wrap them in `transform`.

```css
.element {
  translate: 10px; /* = 10px 0 */
  scale: 2; /* = 2 2 */
  rotate: 90deg; /* Clockwise */
}

/* Equivalent To: */
.element {
  transform: translateX(10px) scale(2) rotate(90deg);
}
```

> This Approach Improves **Readability**, **Layering**, and **Composability**;
>
> Browsers Handle EACH Transform Independently for Better Performance.

<br />

#### `transform-origin`

Defines the **Anchor Point** (\_or Pivot$) Around Which Transformations Occur.

```css
.box {
  transform-origin: top left;
  transform: rotate(45deg);
}
```

- **Default** → `center center`

- **Options** → `top`, `center`, `bottom` × `left`, `center`, `right`

  > **Example Use**: Rotating from a Corner Instead of the Center → Perfect for Hinges, Flaps, and Unfolding Animations.

---

### 🎭 Interactive Pseudo-Classes

Define **Element States** Triggered by **User Interaction** (_Whether through **Mouse**, **Keyboard**, or **Touch**_).

These Classes are Essential for **Accessibility**, **Focus Management**, and **Visual Feedback**.

<br />

#### Common Interactive Pseudo-Classes

<div style="max-width: 100%; overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px;"><b>Pseudo-Class</b></th>
        <th style="min-width: 225px;"><b>Trigger</b></th>
        <th style="min-width: 275px;"><b>Typical Use</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>:hover</code></b></td>
        <td>When a <b>Pointer</b> (<i>Mouse</i>) Hovers Over an Element.</td>
        <td>Highlight Buttons, Links, or Cards.</td>
      </tr>
      <tr>
        <td><b><code>:focus</code></b></td>
        <td>When an Element Gains <b>Focus</b> via Click or Keyboard.</td>
        <td>Show Focus Rings or Outlines for Input Fields.</td>
      </tr>
      <tr>
        <td><b><code>:focus-visible</code></b></td>
        <td>When Focus is Triggered via <b>Keyboard Navigation ONLY</b>.</td>
        <td>Improves Accessibility by Avoiding Focus Rings for Mouse Users.</td>
      </tr>
      <tr>
        <td><b><code>:active</code></b></td>
        <td>While an Element is <b>Being Clicked</b> (<i>Pressed</i>).</td>
        <td>Add Pressed or Toggled States.</td>
      </tr>
    </tbody>
  </table>
</div>

> Combine `:hover` + `:focus-visible` for Better Keyboard & Mouse Accessibility.
>
> ```css
> button:is(:hover, :focus-visible) {
>   background-color: #444;
>   transform: scale(1.03);
> }
> ```

> **`:focus-visible` is Smart** → it _AUTOMATICALLY Detects_ if the User is Navigating with a Keyboard, NOT a Mouse.

---

### ⏳ `transition`

Creates **Smooth Animations** When CSS Properties **Change Over Time**, like during a `:hover`, `:focus`, or `active` State.

> Great for Adding **Polish and Interactivity** Without JavaScript.

<br />

#### `transition-property`

Specifies **Which CSS Property** Should be Animated.

```css
.box {
  transition-property: transform;
}
```

- **Values** → `all` (_Default_) | Specific Property (_e.g., `scale`, `background-color`_)

  > AVOID Using `transition-property: all` → it Can Cause **Performance Overhead** and **Unexpected Behavior** when Multiple Properties Change Simultaneously.

<br />

#### `transition-duration`

Defines **How Long** the Transition Takes to Complete.

> Combine with `transition-property` to Control **Speed per Property** Precisely.

```css
.box {
  transition-duration: 0.4s;
}
```

- **Default**: `0` → NO Animation Occurs.

- Units → `s` (_seconds_) or `ms` (_milliseconds_).

  > `1s = 1000ms`

<br />

#### `transition-timing-function`

Defines the **Speed Curve** → How the Transition **Accelerates** and **Decelerates** Over Time.

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px;">Function</th>
        <th style="min-width: 325px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>linear</code></b></td>
        <td>Constant Speed Throughout.</td>
      </tr>
      <tr>
        <td><b><code>ease</code></b> <i>(Default)</i></td>
        <td>Slow Start → <b>Fast Midway</b> → Slow End.</td>
      </tr>
      <tr>
        <td><b><code>ease-in-out</code></b></td>
        <td>Slow Start → Linear Mid → Slow End <i>(Smoother than <code>ease</code>)</i>.</td>
      </tr>
      <tr>
        <td><b><code>ease-in</code></b></td>
        <td>Slow Start → Fast Finish.</td>
      </tr>
      <tr>
        <td><b><code>ease-out</code></b></td>
        <td>Fast Start → Slow End.</td>
      </tr>
      <tr>
        <td>
          <a href="https://youtu.be/aCWeVAu0v2U?si=6cHCFrD9I14Zgthd"><b><code>cubic-bezier()</code></b></a>
        </td>
        <td>
          Create a <a href="https://easingwizard.com/"><b>Custom Curve</b></a> for <b>Precise Motion Control</b>.
        </td>
      </tr>
      <tr>
        <td><b><code>steps(n)</code></b></td>
        <td>Breaks the Animation into <b>Equal Segments</b>, Perfect for “Frame-by-Frame” Effects like Sprite Animations.</td>
      </tr>
    </tbody>
  </table>
</div>

> Use **`cubic-bezier()`** for Custom Easing Curves and **Fine-Tuned Motion**.

<br />

#### `transition-delay`

Specifies **How Long to Wait** Before the Transition **Begins**.

```css
.card {
  scale: 1;
  transition: scale 0.3s ease-out; /* NO Delay Initially */
}

/* Delay Applies ONLY When Hovered */
.card:is(:hover, :focus-visible) {
  scale: 1.1;
  transition-delay: 0.4s; /* Delay Starts on Hover */
}
```

> Applying the Delay **Inside the Hover State** Ensures the Pause Happens **ONLY When Activating**, NOT When Returning to Normal.

<br />

#### `transition` Shorthand

```txt
transition: property duration timing-function delay;
```

Combines ALL **Transition Properties** into One Line for Cleaner Code.

> You Can Apply Multiple Transitions by Separating Them with Commas (`,`).

```css
transition: width 2s, height 4s;

/* Equivalent To */
transition-property: width, height;
transition-duration: 4s, 2s;
```

<br />

#### `interpolate-size: allow-keywords;`

```css
:root {
  interpolate-size: allow-keywords;
}
```

- Enables Smooth Animation Between **Keyword-Based Sizes** (_e.g., `auto` ↔ `100%`, `fit-content` ↔ `200px`_).

- Solves the Classic **“Jump” Problem** When Elements Resize from Keywords to Explicit Values.

  > Perfect for Accordions, Dropdowns, or Expanding Cards where Size Changes Dynamically.

<br />

#### `transition-behavior: allow-discrete;`

```css
*,
*::before,
*::after {
  transition-behavior: allow-discrete;
}
```

- Lets **Non-Interpolatable Properties** (_like `display`, `visibility`, or `position`_) Participate in Transitions.

- Adds a **Smooth Entry/Exit Effect** to Properties That Usually _Snap Instantly_.

  > Use Sparingly → While It Expands What Can be Animated, Overuse Can Lead to **Unexpected Behavior** Across Browsers.

---

### 🎬 [`animation`](https://youtu.be/_z_WUh-GuPM?si=8AJu-wxHywshzfN8)

Brings Elements to Life by Defining **Multi-Stage Motion Sequences** with Precise Timing, Direction, and Playback Control.

> Unlike `transition` (_Which Reacts to **State Changes**_), `animation` is **Predefined** and **Runs Automatically** Once Applied.

<br />

#### `@keyframes`

The **Blueprint** of an Animation → Defines **How Styles Change** at Specific Moments During the Sequence.

```css
/* Multi-Step Example */
@keyframes bounce {
  0%,
  100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-30px);
  }
}
```

> You Can Use **ANY Percentage Between `0%` and `100%`** to Define Intermediate Steps.

```css
/* Simple Two-Step Animation */
@keyframes slide-in {
  from {
    /* Alias to 0% */
    transform: translateX(-100%);
  }
  to {
    /* Alias to 100% */
    transform: translateX(0);
  }
}
```

<br />

#### Core Animation Properties

To Make an Animation Work, You **MUST** Define These Two Essentials (_Plus an Optional Trigger_):

**`animation-name`**

Links the Element to a Specific `@keyframes` Definition.

```css
.element {
  animation-name: slide-in;
}
```

> The `animation-name` MUST Match Exactly the Name Used in Your `@keyframes`.
>
> If You Misspell It → the Animation Simply WON’T Run.

<br />

**`animation-duration`**

Defines **How Long One Cycle** of the Animation Lasts.

```css
.element {
  animation-duration: 1.5s;
}
```

- **Default Value** → `0s` (_If You Forget It, the Animation Will NOT Play at ALL!_)

  > Use `s` for **Seconds** or `ms` for **Milliseconds** (_`1s` = `1000ms`_).

<br />

#### Animation Control & Behavior

Fine-Tunes **How**, **How Often**, and **WHEN** an Animation Runs → Controlling Its **Loops**, **Direction**, and **Final State**.

**`animation-iteration-count`**

Specifies **How Many Times** the Animation Sequence Repeats.

```css
.spinner {
  animation-iteration-count: infinite; /* Runs Forever */
}

.attention-grabber {
  animation-iteration-count: 3; /* Runs Exactly 3 Times */
}
```

- **Default Value** → `1`

- Can be ANY **Number** or the Keyword **`infinite`**.

  > Ideal for Continuous Motion Effects like Loaders, Pulses, or Looping Animations.

<br />

**`animation-direction`**

Defines the **Playback Direction** of EACH Animation Cycle.

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 200px;">Value</th>
        <th style="min-width: 300px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>normal</code></b> <i>(Default)</i></td>
        <td>Plays the Animation <b>Forward</b> Every Time.</td>
      </tr>
      <tr>
        <td><b><code>reverse</code></b></td>
        <td>Plays the Animation <b>Backward</b> Every Time.</td>
      </tr>
      <tr>
        <td><b><code>alternate</code></b></td>
        <td>Reverses Direction on <b>Each ODD Cycle</b> <i>(Forward → Backward → Forward...)</i>.</td>
      </tr>
      <tr>
        <td><b><code>alternate-reverse</code></b></td>
        <td>Reverses Direction on <b>Each EVEN Cycle</b> <i>(Backward → Forward → Backward...)</i>.</td>
      </tr>
    </tbody>
  </table>
</div>

> Combine **`alternate`** + **`infinite`** for a Smooth, Continuous **Ping-Pong Effect**.

<br />

**`animation-fill-mode`**

Controls the **Persistence** of Styles **Before** and **After** an Animation Runs.

```css
.final-state-stays {
  animation-fill-mode: forwards;
}
```

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 150px;">Value</th>
        <th style="min-width: 300px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>none</code></b> <i>(Default)</i></td>
        <td>NO Styles Persist Outside the Animation’s Runtime.</td>
      </tr>
      <tr>
        <td><b><code>forwards</code></b></td>
        <td>Keeps the <b>Final (<i>100%</i>) Keyframe Styles</b> After the Animation Ends.</td>
      </tr>
      <tr>
        <td><b><code>backwards</code></b></td>
        <td>Applies the <b>Initial (<i>0%</i>) Keyframe Styles</b> IMMEDIATELY <i>(Even During Delay)</i>.</td>
      </tr>
      <tr>
        <td><b><code>both</code></b></td>
        <td>Combines <b><code>forwards</code></b> + <b><code>backwards</code></b> for Full Coverage.</td>
      </tr>
    </tbody>
  </table>
</div>

> Use `animation-fill-mode: backwards` with a Delay to Show the **Starting Frame Instantly**;
>
> Making the Element Appear “Ready” before the Animation Begins.

<br />

#### Timing & Playback

Controls **When**, **How Fast**, and **How Smoothly** Your Animation Runs → Along with the Ability to **Pause** or **Resume** It ANYTIME.

**`animation-timing-function`**

Defines the **Speed Curve** of the Animation → How It **Accelerates** and **Decelerates** Over Time.

> Works Identically to `transition-timing-function`.

<br />

**`animation-delay`**

Specifies the **Wait Time** Before the Animation Starts.

```css
.staggered-item {
  animation-delay: 0.3s;
}
```

> Use Delays to **Stagger Animations** for a More Natural, Cascading Effect.

<br />

**`animation-play-state`**

Lets You **Pause** or **Resume** the Animation at Will.

```css
.animating-box:is(:hover, :focus-visible) {
  animation-play-state: paused;
}
```

- **Default Value** → `running`

- **Other Value** → `paused`

  > Perfect for Pausing Animations on Hover or When the Page isn’t Active (_e.g., via JavaScript_).

<br />

#### `animation` Shorthand

Combines ALL Animation Properties into One Compact Declaration.

```txt
animation: name duration timing-function delay iteration-count direction fill-mode play-state;
```

> When Using Two Time Values → the **First** Represents **`animation-duration`**, and the **Second** Represents **`animation-delay`**.

---

### 🎢 [Scroll-Based Animations](https://youtu.be/pFtxR-O78sY?si=bdodgSp9KQMaQMDO)

Trigger Animations as Elements **Enter** or **Exit** the **Viewport** (_Ideal for Creating **Dynamic, Immersive Layouts**_).

> Keep Scroll Animations **Minimal** and **Intentional** → Too Many Can **Distract More than Impress**.

<br />

#### Spin Element on Scroll

```css
.auto-rotate-element {
  animation: spinOnScroll linear;
  animation-timeline: view();
}

@keyframes spinOnScroll {
  from {
    rotate: 0deg;
  }
  to {
    rotate: 360deg;
  }
}
```

**How It Works**:

- The Scroll Itself Acts as the **Timeline** → NO `animation-duration` Needed.

- The **Top** of the Viewport Represents `100%`, While the **Bottom** Represents `0%`.

- As You Scroll, the Element Progressively Rotates.

  > Perfect for **Logos**, **Icons**, or **Visual Decor** that Animate Naturally with Scroll.

<br />

#### Reveal Element on Scroll (_MOST Common_)

```css
.scroll-show {
  animation: fadeInOnScroll both;
  animation-timeline: view(70% 5%);
  /* Starts When the Element is 70% visible and Finishes at 5% from the Bottom */
}

@keyframes fadeInOnScroll {
  from {
    opacity: 0;
    translate: 0 20px;
    scale: 0.9;
  }
  to {
    opacity: 1;
    translate: 0 0;
    scale: 1;
  }
}
```

**Key Settings**:

- **`view(end start)`** → Defines _WHEN_ the Animation Begins and Ends During Scrolling.

- **`both`** → Retains BOTH the **Initial** and **Final** Styles.

- You Can Adjust the `70% 5%` Values for Earlier or Later Activation.

  > Ideal for **Headings**, **Sections**, or **Feature Cards** that Fade and Slide in as You Scroll.

<br />

#### Highlight Element Mid-Scroll

```css
.scroll-highlight {
  animation: highlightOnScroll linear both;
  animation-timeline: view();
}

@keyframes highlightOnScroll {
  0% {
    filter: blur(40px);
    scale: 1;
  }
  45%,
  55% {
    filter: blur(0);
    scale: 1.1;
  }
  100% {
    filter: blur(40px);
    scale: 1;
  }
}
```

**How It Works**:

- The Animation “Peaks” Around the **Middle of the Viewport** (`45%–55%`).

- As You Scroll Past, It **Reverses Smoothly**, Creating a Focus-Then-Fade Effect.

  > Great for **Statistics**, **Quotes**, or **Call-to-Actions** that Need a Quick Spotlight.

---

### 🫥 Visibility, Transparency & Blending

Controls How Elements are **Displayed, Hidden, or Visually Combined** with Their Surroundings;

from Basic Visibility Toggles to **Creative Blending Effects** Used in Modern UI Design.

> Think of This Section as the “Visual Layer” of CSS → Where Layout Meets Aesthetics.

<br />

#### `visibility`

Determines Whether an Element is **Visible or Hidden**, While Still **Occupying Space** in the Document Flow.

```css
.hidden-element {
  visibility: hidden; /* Invisible but Still Affects Layout */
}

.visible-element {
  visibility: visible; /* Default Value */
}
```

> Useful When You Want to **Hide an Element WITHOUT Breaking Layout Consistency** (_like Toggling Tooltips or Placeholders_).

<br />

#### `opacity`

Sets the **Transparency Level** of an Element and Its Children.

```css
.faded {
  opacity: 0.5; /* 50% Transparent */
}

.invisible {
  opacity: 0; /* Fully Transparent but Still Interactive */
}
```

- **Range** → `0` (_Fully Transparent_) → `1` (_Fully Opaque_).

- Even at `opacity: 0`, the Element:

  - **Remains Clickable**

  - **Can Receive Hover Events**

  - **Still Affects Layout**

  > Any `opacity` Value Less Than `1` **Creates a New Stacking Context**.

<br />

#### `filter: blur()`

Applies a **Soft Gaussian Blur** Effect → Perfect for Backdrop Glows, Frosted Glass Effects, or Loading States.

> Combine `filter` with `transition` or `animation` for Smooth Entry/Exit Effects (_like Blur-to-Clear Reveals_).

```css
.soft-focus {
  filter: blur(5px);
}

.heavy-blur {
  filter: blur(20px);
}
```

- The Blur Effect **Extends Beyond** the Element’s Boundaries → Use `overflow: hidden` on the Parent Container to Prevent It from Bleeding Out.

  > `filter` Also **Creates a New Stacking Context** (_Just Like `opacity`_).

<br />

#### `mix-blend-mode`

Defines **How an Element’s Colors Interact** with the Background or Elements Behind It.

> Think of It Like Photoshop’s _Layer Blend Modes_ (_Great for Visual Depth or Creative Contrast_).

```css
.blended-text {
  mix-blend-mode: difference; /* Inverts Based on Background */
}

.light-overlay {
  mix-blend-mode: screen; /* Lightens the Underlying Layer */
}
```

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 150px;">Value</th>
        <th style="min-width: 250px;">Effect</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>normal</code></b> <i>(Default)</i></td>
        <td>Displays Without Any Blending.</td>
      </tr>
      <tr>
        <td><b><code>multiply</code></b></td>
        <td>Darkens by Multiplying Element & Background Colors.</td>
      </tr>
      <tr>
        <td><b><code>screen</code></b></td>
        <td>Brightens <i>(Opposite of <code>multiply</code>)</i>.</td>
      </tr>
      <tr>
        <td><b><code>overlay</code></b></td>
        <td>Mix of <code>multiply</code> + <code>screen</code> for Rich Contrast.</td>
      </tr>
      <tr>
        <td><b><code>difference</code></b></td>
        <td>Subtracts Colors → Creates a Striking Inverted Effect.</td>
      </tr>
    </tbody>
  </table>
</div>

> Any Value Other than `normal` **Creates a New Stacking Context**.

<br />

#### `display: none`

**Completely Removes** an Element from the Page → NO Space, NO Rendering, and NO Interaction.

```css
.removed-from-flow {
  display: none;
}
```

> Ideal for Dynamic UIs or Conditional Rendering (_e.g., Modals, Menus, Loaders_).

<br />

#### Animating `display` & `visibility`

**The Issue**: You **Can’t Animate** `display: none` Directly → it’s a _Discrete_ Property that Switches INSTANTLY.

**The Modern Fix**: Use `transition-behavior: allow-discrete` with `@starting-style` for Smooth Appear/Disappear Effects.

```css
.dialog {
  opacity: 0;
  display: none;

  transition: opacity 0.5s ease-out, display 0.5s ease-out;
  transition-behavior: allow-discrete; /* Enables Discrete Transitions */
}

.dialog[open] {
  opacity: 1;
  display: block;
}

/* Defines the Initial State for a Smooth Fade-In */
@starting-style {
  .dialog[open] {
    opacity: 0;
  }
}
```

> `@starting-style` is Perfect for Creating Entrance Animations (_like Modals, Toasts, and Dropdowns_).

<br />

#### For More Complex Animations

Use `@keyframes` When You Want **Precise Control** Over Visibility Changes.

```css
@keyframes gracefulExit {
  0% {
    opacity: 1;
    transform: scale(1);
  }
  90% {
    opacity: 0;
    transform: scale(0.5);
  }
  100% {
    opacity: 0;
    display: none; /* Fully Removed at the End */
  }
}

.vanishing-element {
  animation: gracefulExit 0.8s ease-in forwards;
}
```

> Use `animation-fill-mode: forwards` to Retain the Final Hidden State WITHOUT Snapping Back.

---

### 🧪 [CSS Variables](https://www.youtube.com/watch?v=UwNERAV-OiU)

CSS Variables (_aka **Custom Properties**_) Let You **Store Values** (_like Colors, Sizes, or Gradients_) and **Reuse them ANYWHERE** Across Your Styles.

They Make CSS **Dynamic**, **Scalable**, and Way Easier to Maintain.

> Think of them Like “CSS Functions with Memory” → Change Once, Update Everywhere.

<br />

#### `var()` Function

```txt
var(--custom-property-name, fallback-value)
```

Inserts the **Value of a Custom Property** into Another Property.

If the Variable ISN’T Defined, the **Fallback Value** (_if Provided_) is Used Instead.

```css
.element {
  color: var(--text-color, #333);
}
```

> Use `var()` to Build **Adaptive Themes**, **Reusable Color Palettes**, or **Dynamic Layouts**.

<br />

#### Custom Properties (`--*`)

Custom Properties are Declared Using the `--` Prefix and Can Live in Any Scope.

```css
/* Global Scope */
:root {
  --primary: blue;
}

/* Local Override for Container & Children */
.component {
  --primary: red;
}
```

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 125px;">Advantage</th>
        <th style="min-width: 225px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Global Updates</b></td>
        <td>Change ONCE, Reflects EVERYWHERE.</td>
      </tr>
      <tr>
        <td><b>Scoped Control</b></td>
        <td>Inherits from the Nearest Parent Definition.</td>
      </tr>
      <tr>
        <td><b>Cleaner Code</b></td>
        <td>Reduces Duplication → Keeps CSS DRY &amp; Maintainable.</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### Limitations

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 200px;">Limitation</th>
        <th style="min-width: 300px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>NO Inheritance Control</b></td>
        <td>Child Elements May NOT Always Receive Expected Values.</td>
      </tr>
      <tr>
        <td><b>NO Type Safety</b></td>
        <td>A Variable Can Switch between <code>100px</code> and <code>#fff</code> WITHOUT Warning.</td>
      </tr>
      <tr>
        <td><b>NO Animation Support</b></td>
        <td>CAN’T Animate Custom Props Inside <code>@keyframes</code>... <i>Yet</i>.</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### `@property` Rule (_to the Rescue!_)

`@property` **Upgrades** CSS Variables with **Type Definitions**, **Default Values**, and **Animation Support**.

This Makes Them _Predictable, Safe, and Animatable._

```css
@property --hue {
  syntax: "<number>"; /* Defines the Type */
  inherits: false;
  initial-value: 0; /* Fallback Value */
}

:root {
  --hue: 0;
}

.animated-box {
  background-color: hsl(var(--hue), 70%, 50%);
  animation: rotateHue 5s infinite linear;
}

@keyframes rotateHue {
  to {
    --hue: 360;
  }
}
```

> With `@property`, the Browser **Understands** What Kind of Value it’s Animating → Unlocking Truly _Custom Animations_.

---

### 📱 Media Queries

Used to **Apply Conditional Styles** Based on the **Device Type**, **Viewport Size**, or **Other Features** like Orientation or Resolution.

They Make Layouts **Responsive**, **Adaptive**, and **User-Friendly** Across ALL Devices.

```css
@media <media-type> and (<condition>) {
  /* Styles Applied When Condition is True */
}
```

> Think of Media Queries as **“If Statements”** for CSS (_“If Screen Width is Below 600px → Do This.”_)

<br />

#### Media Types

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 10px;">Type</th>
        <th style="min-width: 340px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>screen</code></b></td>
        <td>For Displays and Screens <i>(Default)</i></td>
      </tr>
      <tr>
        <td><b><code>print</code></b></td>
        <td>Used During Print or Print Preview</td>
      </tr>
      <tr>
        <td><b><code>all</code></b></td>
        <td>Applies to <b>ALL Media Types</b> <i>(Most Common)</i></td>
      </tr>
    </tbody>
  </table>
</div>

You Can Combine Multiple Conditions Using the **`and`** Keyword:

```css
@media all and (width < 40em) {
  /* Styles for Small Screens */
}
```

> You _CAN’T_ Use `var()` inside Media Queries
>
> Because **Media Queries are Evaluated Before CSS Variables are Resolved** → so Their Values aren’t Available Yet.

<br />

#### Breakpoints Reference

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px;">Viewport Range</th>
        <th style="min-width: 200px;"><code>rem</code>/<code>em</code> Equivalent</th>
        <th style="min-width: 150px;">Target Device</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>width &lt;= 320px</code></td>
        <td><code>width &lt;= 20rem</code></td>
        <td>Smartwatches</td>
      </tr>
      <tr>
        <td><code>width &lt;= 600px</code></td>
        <td><code>width &lt;= 37.5rem</code></td>
        <td>Phones</td>
      </tr>
      <tr>
        <td><code>width &lt;= 992px</code></td>
        <td><code>width &lt;= 62rem</code></td>
        <td>Tablets</td>
      </tr>
      <tr>
        <td><code>992px &lt; width</code></td>
        <td><code>62rem &lt; width</code></td>
        <td>Laptops / Monitors</td>
      </tr>
    </tbody>
  </table>
</div>

> Use **`rem`** or **`em`** Units for More **Consistent**, **Accessible**, and **User-Scalable** Breakpoints.

---
