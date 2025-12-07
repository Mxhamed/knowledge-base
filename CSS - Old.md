## 🛣️ **Three Ways to Insert CSS**

### 1. **Internal Styles** 📥 (_Useful for Single-Page Styling_)

Can be Placed Within the **`<head>`** Section of Your Document. Avoids the Need for External Files but Isn’t Ideal for Larger Projects.

```html
<style>
  div {
    color: #444;
  }
</style>
```

### 2. **External CSS File** 📂 (_Best for Large Projects_)

Keeps Styles Separate from _HTML_, Making it Easier to Maintain.

```html
<link rel="stylesheet" href="/style.css" />
```

### 3. **Inline Styles** ➡️ (_Quick Fixes, Less Maintainable_)

**Overrides** Other Styles and is Harder to Manage in Larger Codebases.

```html
<p style="color: blue; font-size: 16px;">This is a Styled Paragraph.</p>
```

<br>

## ✍️ **Syntax**

```css
selector {
  property: value;
  property: value; /* Optional `;` at the End */
}
```

The Above Code Block is Called a **CSS Rule**, Which Consists of:

- A **`Selector`** that Targets the _HTML_ Element You Want to Style.

- A **Declaration Block** Containing One or More Declarations, Enclosed in **`{}`**.

- Each **Declaration** Consists of a CSS **Property Name** and a **Value**, Separated by **`:`**.

- Multiple Declarations **Should** Be Separated by **`;`**. (_You Can Omit It on the Last One, but It’s Recommended for Consistency_).

- For **Comments** Use: `/* ... */`

</br>

## 🎯 **Selectors**

Define **Which Elements** a _CSS Rule_ **Applies To**, Allowing Precise Styling and Targeting.

### 🌌 **Universal Selector**

- **`*`**: Selects **All Elements**.

<br>

### 🏷️ **Element and Grouping Selectors**

- **`div`**: Targets ALL `<div>` Tags.

- **`div, p`**: Targets Both `<div>` and `<p>` Tags.

<br>

### 🎨 **Class and ID Selectors**

- **`.class-name`**: Selects Elements with the Specified Class.

- **`#id-name`**: Selects the Element with the Specified ID.

- **`div.class-name`**: Selects `<div>` Elements with the Specified Class.

- **`div#id-name`**: Selects the `<div>` Element with the specified ID.

<br>

### 🔀 Combinators

1. 🌳 **Descendant Combinator**

- **`div p`**: Selects `<p>` Elements that are **Nested** (_**Children** and **Grandchildren**_) of `<div>` Elements.

  ```html
  <div>
    <p>Direct Paragraph</p>
    <!-- Selected -->

    <section>
      <p>Nested Paragraph</p>
      <!-- Selected -->
    </section>
  </div>
  ```

</br>

2. 👦🏻 **Child Combinator**

- **`div > p`**: Selects `<p>` Elements that are **Direct Sons** (_**Children ONLY**_) of `<div>` Elements.

  ```html
  <div>
    <p>Direct Paragraph</p>
    <!-- Selected -->

    <section>
      <p>Nested Paragraph</p>
      <!-- Not selected -->
    </section>
  </div>
  ```

<br>

3. ➕ **Next Sibling Combinator**

- **`div + p`**: Selects the `<p>` Element **Immediately Following** a `<div>` Within the **Same Parent**.

  ```html
  <section>
    <div>Div1</div>
    <p>Immediate Paragraph</p>
    <!-- Selected -->

    <p>Another Paragraph</p>
    <!-- Not selected -->
  </section>

  <section>
    <p>Paragraph inside a Section</p>
    <!-- Not selected -->
  </section>
  ```

<br>

4. 🔗 **General/Subsequent-Sibling Combinator**

- **`div ~ p`**: Selects **ALL** `<p>` Elements **After** the `<div>` Within the **Same Parent**.

  ```html
  <section>
    <div>Div1</div>
    <p>Immediate Paragraph</p>
    <!-- Selected -->
    <p>Another Paragraph</p>
    <!-- Selected -->
  </section>

  <section>
    <p>Paragraph That is not a Sibling to the Div</p>
    <!-- Not selected -->
  </section>
  ```

<br>

### 🔍 **Attribute Selectors**

**Syntax**: **`tag[attribute="value"]`**

Useful for Selecting Elements Based on Attributes Like **`<input type="submit">`**.

- **Some Selector Variations:**

  - **`*=`**: Matches if the Attribute **Contains** the Value as a Substring.

  - **`|=`**: Matches if the Attribute **Starts With** or Equals the Value.

  - **`$=`**: Matches if the Attribute **Ends With** the Value.

<br>

### 🌐 **Nested Selectors**

- **`#idname *`**: Selects **All Elements** Inside the Element with `id="idname"`.

  ```html
  <div id="idname">
    <p>Paragraph Inside</p>
    <!-- Selected -->
    <span>Span Inside</span>
    <!-- Selected -->
  </div>

  <div>
    <p>Paragraph Outside</p>
    <!-- Not selected -->
  </div>
  ```

</br>

## 📝 **Naming Rules for Identifiers/Classes**

1. **Starts With**

   - A Valid Identifier Begins with an Underscore (**`_`**), a Hyphen (**`-`**), or a Letter (**`a-z`**/**`A-Z`**). 💡

   - **Examples**: `myClass`, `_myClass`, `-myClass`

<br>

2. **Allowable Characters**

   - Identifiers **Can Include** Letters, Digits, Hyphens, and Underscores. 🔓

   - Spaces and Special Characters like `!`, `@`, `#` are **NOT Allowed**. 🔒

   - **Examples**: `my-class`, `my_class`, `myClass1`

<br>

3. **Case Sensitivity**

   - `.class` and `#ID` Names are **Case-Sensitive**. 🔠

   - **Example**: `myClass` and `myclass` are **Different**. ⚠️

<br>

4. **Descriptive and Meaningful**

   - Choose Names that Clearly Describe the Element's Purpose or Content. 🌟

   - **Examples**: `wrapper`, `main-nav`, `footer-content`.

<br>

5. **Avoid Reserved Keywords**

   - Do **NOT** Use _HTML_ Tags or Reserved Words Like `class`, `id`, `div`, `span` as Identifiers. ⚠️

<br>

6. **Kebab-Case Convention**

   - In Kebab-Case, Multi-Word Identifiers are Formed by Removing Spaces and Replacing them with a Hyphen (`-`). 🌟

   - **Example**: `main-nav`, `footer-section`.

</br>

## ⚖️ **Styles Priority & Specificity**

Determines Which _Styling_ and _CSS Rule_ **Wins** When **_Multiple Rules_** Target the **Same Element**.

### 📌 **Styles Priority**

CSS Follows a **Specific Order** When Applying Styles:

    Inline Styles > Internal/External Styles > HTML Attributes

**Inline Styles**: Applied Directly Inside an Element (**`style="..."`**).

**Internal & External Styles**

> If Both Exist, the **Last One** Defined **Wins**. ⚠️

**HTML Attributes**:

- Some HTML Attributes Only Set **Initial Values** but Have the **Lowest Priority** in the CSS Cascade.

  ```html
  <img src="image.jpg" width="300" />
  ```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🎯 **Specificity**

Specificity is **Calculated** as:

    Inline Styles > #id > .class > <tag> > HTML Attributes

**`#id` Selectors** Have the **Highest** Priority.

**`.class` Selectors** Have **Medium** Priority.

_HTML_ **`<tag>` Selectors** Have the **Lowest** Priority.

<br>

> When Selectors Have the Same Specificity, the **Last One** Defined **Wins**. ⚠️
>
> The Universal Selector (**`*`**) has a Specificity of **`0`**. ⚠️

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🚨 **`!important` (Highest Priority Override)**

```css
!important > *
```

**Overrides All Other Rules**, Even If They Have **Higher Specificity**.

```css
p {
  color: red !important; /* This Will ALWAYS Be Applied */
}
```

> **Use With Caution**: Overusing `!important` Can Make Debugging Difficult. ⚠️

<br>

## 🖌️ **Measurement & Colors**

Defines How **Sizes**, **Distances**, and **Colors** Are Represented in CSS.

### 🌍 **Global CSS Values**

| Value         | Description                                                               |
| ------------- | ------------------------------------------------------------------------- |
| **`inherit`** | Takes the Property Value from the Parent.                                 |
| **`initial`** | Resets to the **CSS Default Value** (_Defined by the CSS Specification_). |
| **`unset`**   | Acts as `inherit` if the Property is Inheritable, Otherwise `initial`.    |
| **`revert`**  | Rolls Back to the **User-Agent/Browser Default**.                         |

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🎨 [**Color Formats**](https://www.w3schools.com/CSS/CSS_colors.asp)

- **`#hexadecimal`**: Simple & Compact.

  - `#fff` = `#ffffff` (_White_)

  - `#f2a` = `#ff22aa`

<br>

- **`hsl(H, S%, L%)`**:

  - Used for `:hover` and `transition` Effects, by Adjusting **`L`** ightness by ±`20%` for a Smooth Transition.

<br>

- **`rgba(R, G, B, A)`**:

  - Mainly Used for `box-shadow` and Transparency Effects.

  - The **`A`** lpha Channel Controls Opacity Ranging between `0-1` (_`0` = Transparent, `1` = Opaque_).

<br>

- **`currentColor`**:

  ```css
  .button {
    color: blue; /* Text color */
    border: 2px solid currentColor; /* Border Uses the Same `blue` */
  }
  ```

  - A Keyword that Acts as a Variable Referring Element's Computed `color`.

  - Great for Reusing Color Without Hardcoding — Makes Styling More Maintainable. 🌟

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### **📏 CSS Units**

#### 🔗 **Relative Units**

- **`rem`**: Based on the **`:root` / `<html>`**'s `font-size` (_`16px` by Default_).

- **`em`**: Based on the **Parent** Element’s `font-size`.

- **`%`**: Relative to the Parent’s `width`/`height`.

- **`vw`/`vh`**: 1% of the **Viewport**’s `width`/`height`.

  > **`vh`** **Fails on Mobile** Because Browsers Reserve Space for the _Search Bar_. ⚠️

  - **Solution:** Use **`svh`** (_Small Viewport Height_) for Better Compatibility. ✅

    ```css
    /* The Supported One Will Be Applied Automatically. */
    height: 100vh;
    height: 100svh;
    ```

- **`ch`**: Equivalent to the `width` of the Character **`0`** in the **Current Font**.

  - **Best Practice**: A **Line Length of `65ch`** is Generally Considered **Optimal** for **Readability** in Text Content. 🌟

- **`lh`**: Equivalent to the Size of the **`line-height`**.

  > Best Used with **Inline-Icons** to Align them Vertically:

  ```css
  .inline-icon {
    display: inline-block;
    height: 1lh;
    aspect-ratio: 1;
  }
  ```

- **`calc(expression)`**: Enables **Mathematical Operations** in CSS Values, Allowing the **Mixing of _Units_**.

  ```css
  width: calc(100% / 3);
  ```

#### 📍 **Absolute Unit**

- **`px`**: Fixed Pixels.

  - **NOTE**: Avoid `px` for Text.. Use **Relative Units** (`rem`/`em`) Instead for Better Responsiveness.

<br>

## 🗃️ **Box Model**

<img src="https://www.simplilearn.com/ice9/free_resources_article_thumb/CSS-Box-Model.png" alt="Box-Model" style="max-width: 100%;">

### 📐 **Width & Height**

#### 🟦 **Default in `display: block` Elements**

- **Width**: `auto` (_100% of Parent's Width_)

  - Example: If a `<div>`'s Width is `300px`, the Content Inside Will **ALSO BE** `300px` Wide.

- **Height**: **Depends on Content**

  - **No Content** → Height = `0` (_Container Becomes Invisible_)

  - **With Content** → Height Defaults to `fit-content`

<br>

#### ➡️ **Default in `display: inline` Elements**

- **Width & Height** → **ALWAYS** Set to `fit-content`

- **NOTE**: You **Can NOT** Change the `width` or `height` of **Inline Elements**. ⚠️

<br>

#### 🟦➡️ **Inline-Block Elements**

To Keep Elements on the **Same Line** While Allowing `width` & `height` Adjustments, Use:

```css
display: inline-block;
```

<br>

#### ✂️ **`width` Special Values**

- **`fit-content`**: Adapts to the Content's Size.

  <p style="width: fit-content; background-color: Tomato; padding: 5px;">
    Width <b>Adapts</b> to Content.
  </p>

- **`min-content`**: Shrinks to the `width` of the **Longest Word** and **Applies Wrapping**.

  <p style="width: min-content; background-color: Tomato; padding: 5px;">Lorem ipsum dol sit amet, consectetur adipiscing elit.</p>

- **`max-content`**: Keeps the Whole Content on **One Line** With **NO Wrapping**.

  <div style="width: 100%; overflow-x: hidden;">
    <p style="width: max-content; background-color: Tomato; padding: 5px;">
      This is a Long Sentence that will NOT Wrap, Even if the Screen Size is Small.
    </p> 
  </div>

  <br>

#### ⚖️ **`min-` and `max-`**

- **`width`**:

  - `min-width` → Ensures a Minimum Width (_Expands if Content **Needs** More Space_).

  - `max-width` → Limits the Maximum Width (_Prevents **Overexpansion**_).

- **`height`**:

  - `min-height` → Sets a Minimum Height (_Content **Can Expand** Beyond This_).

  - `max-height` → Sets a Maximum Height (_Content is **Clipped** if It **Exceeds** This_).

- **Application**:

  ```css
  body {
    min-height: 100vh; /* Ensures Full Viewport Height */
    max-width: 100%; /* Prevents Unwanted Horizontal Scrolling */
  }
  ```

  > Avoid Using `height` and Instead Use **`min-height`** to Avoid Future Headaches. 🌟

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🔲 **Margin & Padding**

#### **🕒 Shorthand Value Rules (_Clockwise Order_)**

```css
padding: 10px 20px 30px 40px; /* T R B L */
margin: 10px 20px 30px; /* T L/R B */
border-width: 5px 10px; /* T/B L/R */
```

**4 Values** → `Top` `Right` `Bottom` `Left`

**3 Values** → `Top` `Right/Left` `Bottom`

**2 Values** → `Top/Bottom` `Right/Left`

**1 Value** → _Applies to ALL Sides_.

<br>

#### 🎯 **Margin _Horizontal_ Centering**

`margin` Can Be Used to **Center** a **_Block-Level_** Element **Horizontally** Within Its **Container**.

```css
.child-block-element {
  width: 70%;
  margin-inline: auto; /* Left & Right Margins */
}
```

The Element Takes `70%` of its Parent's Width.

The Remaining `30%` is Split Equally → `15%` Left & `15%` Right.

> You Must Set the `width` to Be **Less Than 100%** for This to Work. ⚠️

<br>

#### 🎯 **Padding _Vertical_ Centering**

`padding` Can Be Used to **Create the Illusion** of **Vertical Centering**.

```css
/* No Fixed Height */
padding-block: value; /* Top & Bottom Paddings */
```

Since the **Top & Bottom Paddings** are **Equal**, the Content Appears **Visually Centered**.

> This Only Works if Element's **`height`** is **NOT** Specified ~~`height: value;`~~ .⚠️

<br>

#### 💥 **Margin Collapse**

When Two **Vertical Margins** Meet (_from Different Elements_), They **Collapse** into **One**. ⚠️

```css
div {
  margin-bottom: 30px;
}

p {
  margin-top: 20px;
}
```

- Instead of `30px + 20px = 50px`, the **Larger Margin Wins** → `30px`.

<br>

#### 📲 **Responsive Padding**

Using **`min()`** Ensures that `padding` **Adapts** to the **Screen Size**:

```css
padding-inline: min(10em, 10%); /* Left & Right Padding */
```

On **Larger Screens**, `10em` is **Smaller** than `10%`, So It is Used.

On **Smaller Screens**, `10%` is **Smaller**, So It Takes Effect.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🔳 **Border & Outline**

#### 📏 **`-width`**

Sets the **Thickness** of the Border/Outline.

<br>

#### 🎭 **`-style`**

<div style="line-height: 2.5; vertical-align: middle;"><span style="border: 4px solid DodgerBlue;">solid</span> | <span style="border: 4px dotted DodgerBlue;">dotted</span> | <span style="border: 4px dashed DodgerBlue;">dashed</span> | <span style="border: 4px double DodgerBlue;">double</span> | <span style="border: 4px groove DodgerBlue;">groove</span> | <span style="border: 4px ridge DodgerBlue;">ridge</span> | <span style="border: 4px inset DodgerBlue;">inset</span> | <span style="border: 4px outset DodgerBlue;">outset</span> | <span style="border: 4px hidden DodgerBlue;">hidden</span> | <span style="border: 4px none;">none</span></div>

#### ✍️ **Shorthand Notation**

**Order**: `width style color`

> **`style`** is **Required** for the Border/Outline to Appear. ⚠️

#### 🔁 **Border - Individual Sides**

- You Can Set **Different** `border-width`, `border-style`, & `border-color` for **Each Side**.

  ```css
  /* Top Right Bottom Left (Clockwise Order) */
  border-width: 4px 6px 8px 10px;
  border-style: solid groove dotted double;
  border-color: DodgerBlue DarkOrange MediumSeaGreen Crimson;
  ```

- Applying Borders to Specific Sides:

  ```css
  border-top: 4px solid DodgerBlue; /* Top Border */
  border-right: 4px double Crimson; /* Right Border */
  border-bottom: 4px dotted MediumSeaGreen; /* Bottom Border */
  border-left: 4px groove DarkOrange; /* Left Border */
  ```

  - This Allows Custom Styling for Each Side **Individually**.

<br>

#### ⏺️ **`border-radius`**

Rounds the **Corners** of the Border Box.

- **Shorthand Order**: `top-left top-right bottom-right bottom-left`

  > A `border-radius` of `50%` on a **Square Element** Will Create a **Circle**. 💡

- [**Dividing Corners**](https://9elements.github.io/fancy-border-radius/#30.30.30.52--.): You Can Specify Top and Bottom Radii for Each Corner Using a Slash (`/`) to Separate Them, and Make Creative Shapes.

<br>

#### 📍 **`outline-offset`**

Adds Space Between the `outline` and the `border` of an Element (_The Space Between an Element and its `outline` is **Transparent**_).

**Positive Values** → **Push** the Outline **Away** (_Outset)_.

**Negative Values** → **Bring It Closer** (_Inset_).

> For Debugging in CSS, Use:
>
> ```css
> *,
> *::after,
> *::before {
>   outline: 2px solid greenyellow;
> }
> ```

> Instead of Using `outline: none` to Remove an **Outline**, OPT for **`outline-color: transparent`** for Better Accessibility. 🌟

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🎁 **`box-sizing`**

By Default, `padding` and `border` Are **Added** to the Element’s Dimensions (`box-sizing: content-box`).

This Often Results in Elements Being Larger than their Specified `width` and `height`.

> To **Prevent** This, Use:
>
> ```css
> box-sizing: border-box;
> ```

This **Includes** `padding` and `border` in the Element’s **Total Size**, Ensuring its Size Stays **Consistent**.

<br>

## 🧩 **Core Layout Concepts**

### 🧭 **`position`**

Defines How an Element Is Positioned in the Document.

- **Default Value**: **`static`**

- Assigning Any Value Other Than **`static`** Enables you to Use: **`top`**, **`right`**, **`bottom`**, and **`left`** Properties
  and Makes the Element **Positioned** (_Creates a New **Stacking Context**_).

#### 🏷️ **Properties**:

Control an **Element’s Placement Relative** to **Itself**, its **Parent** or the **Viewport**.

| Property     | Effect                  | Priority Rules                            |
| ------------ | ----------------------- | ----------------------------------------- |
| **`top`**    | Moves Element **Down**  | **`top` > `bottom`** If Both are Defined. |
| **`bottom`** | Moves Element **Up**    |                                           |
| **`left`**   | Moves Element **Right** | Depends on **`direction`** Property.      |
| **`right`**  | Moves Element **Left**  |                                           |

> **Negative Values** Move the Element in the **Opposite Direction**. 💡

<br>

- 📊 Percentage (**`%`**) Values On:

  - **`relative`**/**`sticky`**: Calculated from the **Element’s Own Dimensions**.

  - **`absolute`**/**`fixed`**: Calculated from the **Parent’s Dimensions**.

<br>

#### 🧰 **`inset`**

is a Shorthand for `top`, `right`, `bottom`, and `left`.

> Use `auto` to Skip a Side. 💡
>
> **`inset: 0`** → Stretches the Element to **FILL** its **Whole Parent** (_For **`absolute`**/**`fixed`**_). 💡
>
> Negative `inset` Mono-Value will Create the Effect of a Border.

<br>

### 🗺️ **Positioning Types**:

#### 👧 **`relative`**

- Moves **Relative** to Its **Original Position** Without Affecting Other Elements.

- Keeps its Original Place **Untouched** (_Does NOT Disrupt Layout_).

  > Commonly Used On Parents for `position: absolute` Children.

<br>

#### 👨 **`absolute`**

- Moves Based on the **Nearest Positioned Parent** (_Any `position ≠ static`_).

  - If **None Exists**, it Moves **Relative to the Viewport**.

- Completely **Removed** from **Normal Flow** (_Loses its Original Space_).

> `width` Defaults to `fit-content` (_Not Paren'ts `width`_). ⚠️

> To **Center** an **Absolutely-Positioned** Element, Use:
>
> ```css
> position: absolute;
> inset: 0;
> margin: auto;
> ```

<br>

#### 📌 **`fixed`**

- Behaves Like `absolute` But **Locks to the Viewport** (_Stays Visible While Scrolling_).

- Ideal for **Headers**, **Floating Buttons**, and **Loading Screens**.

  ```css
  .loading-screen {
    position: fixed;
    inset: 0; /* Covers Viewport */
  }
  ```

<br>

#### 🧲 **`sticky`**

Hybrid of `relative` and `fixed`:

- Starts as `relative`, But **Sticks** Once it Reaches the **Specified Offset** (_e.g., `top: 10px`_).

- **Sticks Within:**

  1. **Its Parent** → If Inside a **Scrollable** Ancestor (_e.g.,`overflow-y: scroll`_).

  2. **The Viewport** → If **NO** Scrollable **Ancestors Exist**.

- **Keeps** Its Original Place in the Layout.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🪜 **`z-index`**

Controls the **Stacking Order** of Elements:

- **Higher Value** → Element Appears **On Top**.

- **Lower Value** → Element Moves **Underneath**.

- **Default Value**: `auto` (_Treated as `0` Unless Defined_).

<br>

### 📚 **Stacking Context**

- **`z-index`** Only Works on **Positioned Elements** (_Non-`static`_) and Other [Features Creating Stacking Context](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_positioned_layout/Stacking_context).

- **`z-index`** Affects Elements Within the **Same [_Stacking Context_](https://www.youtube.com/watch?v=xBPgSc_62rw) ONLY.**

- A Child’s **`z-index`** is **Limited** by **Its Parent's `z-index`** (_Even if the Child Has a Higher Value_).

- If Multiple Elements Have the **Same `z-index`** in the **Same _Stacking Context_**, Their **Order** (_in the HTML_) Determines Which One Appears on Top (_Later Elements Overlap Earlier Ones_).

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🪶 **`float`**

Primarily Used for Wrapping Text Around Images (_e.g., Magazine-Style Layout_).

- **Values**:

  - `none` (_Default Value_): Element Stays in Normal Flow.

  - `left`: Element **Floats to the Left**.

  - `right`: Element **Floats to the Right**.

<br>

### ⛔ **`clear`**

Controls the Behavior of the **Next Element** Relative to a **Floating Element** (_Acts as a “Wall” to Stop Wrapping Around a Floated Element_).

- **Values**:

  - `both` (_Most Common_): **Clears Both** Left and Right Floats.

  - `left`/`right`: Clears Only Left or Right Floats.

<br>

### 🧹 **Clearfix Hack**

_Floated Elements_ Are **Removed** from the Normal Document Flow,
which Can Cause Their **Parent Containers** to **Collapse** if No `height` is Set.

> To Prevent This, the **Clearfix Hack** Ensures the _Container_ **Wraps Around** Its _Floated Children_ Properly:
>
> ```css
> .clearfix::after {
>   content: "";
>   display: table;
>   clear: both;
> }
> ```

<br>

### 🐍 [**`shape-outside`**](https://www.youtube.com/watch?v=Bp3sEXCYnSM)

<img src="https://cdn-media-1.freecodecamp.org/images/vQzt1aSIC6nhjSedXPFo3fFGZkCshyK0jwTj"  style="display: block; margin-bottom: 10px; max-width: 100%">

Allows Text to **Wrap** Around _Images_ and _Custom Shapes_.

> For `shape-outside` to Work, the Element **MUST** be **Floated**! ⚠️

**Takes:**

- **`circle()`** → Wraps Text Around a **Circular Shape**.

- **`polygon()`** → Allows **Complex Shapes** (_Defined by Points_).

- **`url()`** → Uses an **Image Mask** to Determine the Shape.

  ```css
  img {
    width: 200px;
    aspect-ratio: 1;

    float: left;
    shape-outside: circle(50%);
    clip-path: circle(50%); /* Optional: Visually Clips Image to Match */
  }
  ```

<br>

### 🪐 **`shape-margin`**

Adds **Extra Space** Around the Defined Shape,
Creating a **Margin** That Matches the Text Flow.

> If `shape-margin` Doesn't Work as Expected, Use **`margin`** Instead. 💡

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### ✂️ **`overflow`**

Defines How to Handle Content That **Exceeds an Element’s Dimensions**.

**NOTE**: The `overflow` Property Only Works for **Block Elements** with a Specified **`height`**. ⚠️

**Values**:

<div>
  <h4>overflow: visible; (<i>Default Value</i>)</h4>
  <div style="overflow: visible; width: 150px; height: 50px; border: 1px solid #ddd; padding: 5px; background-color: tomato;">
    This Content Overflows the Element's Box and Renders Outside.
  </div>

  <h4>overflow: hidden;</h4>
  <div style="overflow: hidden; width: 150px; height: 50px; border: 1px solid #ddd; padding: 5px; background-color: tomato; margin-top: 1em;">
    This Content Overflows but is Clipped and Not Visible Outside the Box.
  </div>

  <h4>overflow: scroll;</h4>
  <div style="overflow: scroll; width: 150px; height: 50px; border: 1px solid #ddd; padding: 5px; background-color: tomato; margin-top: 1em;">
    This Content Overflows and Scrollbars are Added to View the Rest.
  </div>

  <h4>overflow: auto;</h4>
<div style="overflow:auto; width:150px; height:50px; border:1px solid #ddd; padding:5px; background:tomato; margin-top:0.5em; font-size:0.9em;">
  Scrollbars Appear ONLY when NECESSARY, Otherwise Content Behaves Normally.
</div>

#### ➕ **Axis-Specific Overflow**

You Can Control Overflow **Individually** for Each Axis:

```css
overflow-x: hidden;
overflow-y: scroll;
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🏛️ **`:pseudo-class`**

Is Used to Define a **Special State** of an Element.

**Syntax**:

```css
selector:pseudo-class {
  property: value;
}
```

<br>

#### 🔧 **General Pseudo Classes**

- **`:hover`** → Triggered When the Mouse Hovers Over an Element.

  > For **Better Accessibility**, Use `:focus-visible` (_Keyboard Navigation_) **Alongside** `:hover`. 🌟
  >
  > ```css
  > button {
  >   background: #333;
  >   color: white;
  > }
  >
  > button:is(:hover, :focus-visible) {
  >   background: #555;
  > }
  > ```

- **`:active`** → Triggered When an **Element** is **Clicked** (_Pressed and Held_).

- **`:empty`** → Matches Elements with **No Children** (_No Inner Content, **Not Even Whitespace**_).

- **`:is(selector1, selector2, ...)`**: Used to Apply the **Same Style** to **ALL the Elements** Inside the Parentheses, at the Same Time.

  ```css
  /* instead of */
  .btn:hover,
  btn:focus-visible {
    color: #fff;
  }

  /* Use this Instead */
  .btn:is(:hover, :focus-visible) {
    color: #fff;
  }
  ```

- **`:not(selector)`**: Matches Any Element that is **NOT Represented** by its Argument.

- **`:first-child`** → Matches the **First Child** Element of a **Parent**.

- **`:last-child`** → Matches the **Last Child** Element of a **Parent**.

- **`:nth-child(n)`** → Matches Any Element that is the **Nth Child** of Its **Parent**.

  - **Supports**: a **Number** Value, **`odd`** / **`even`** Keywords, or a Function (e.g., `:nth-child(an+b)`).

    ```html
    <style>
      li:nth-child(odd) {
        background: lightgray;
      }
    </style>

    <ul>
      <li>Item 1</li>
      <!-- Selected ✅ -->
      <li>Item 2</li>
      <li>Item 3</li>
      <!-- Selected ✅ -->
      <li>Item 4</li>
    </ul>
    ```

  - **`n of <selector>`** Syntax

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
      <!-- Selected ✅ -->
      <p>Lorem ipsum dolor sit amet.</p>
    </article>
    ```

- **`:nth-of-type(n)`** → Matches the **Nth Element** of Its **Type** Among Siblings.

  - **Supports**: a **Number** Value, **`odd`** / **`even`** Keywords, and Functions (_e.g., `:nth-of-type(an+b)`_).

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
      <!-- Selected ✅ -->
      <p>Third Paragraph</p>
    </div>
    ```

<br>

### 👻 **`pseudo-element`**

Is Used to **Style Specific Parts** of an Element.

**Syntax**:

```css
selector::pseudo-element {
  property: value;
}
```

> Pseudo Elements' Content **Cannot Be Selected** by the User. 💡

<br>

#### 🔮 **`::before` / `::after`**

Are Used to Insert Content **Before** or **After** an Element’s Content.

**For `::before` / `::after` to Appear, You MUST:**

1. **Include** `content` Property (_Even if Empty `content: ''`_).

2. Set `display: block` (_Or `inline-block`_).

3. Define `width` and `height`

Default is `auto` (_Collapses to `0` if Empty_).

**`%` Values** Are Relative to the **Parent’s Size**.

Set a **`position`** (_Commonly `absolute`_ ) for Precise Placement (_if Needed_).

> Add `pointer-events: none` On Pseudo Elements to **Prevent Them from Blocking Clicks** on Elements Behind Them When Used as **Overlays**. 💡

<br>

#### 🖍️ **`::selection`**

Targets the Portion of an Element that the **User Has Selected** (_Highlighted Text_).

```css
::selection {
  background: yellow;
  color: black;
}
```

<br>

#### 1️⃣ **`::first-letter` / `::first-line`**

Styles the **First Letter**/**Line** of Text inside a **Block-Level** Element.

<br>

## 🌌 **Background**

Defines How the **Background** of an Element Behaves, Including **Color, Images, Position**, and More.

### 🎨 **`background-color`**

Sets the **Background Color** of an Element.

```css
background-color: red;
```

<br>

### 🖼️ **`background-image`**

Specifies an **Image** as the Background.

```css
background-image: url("./path.extension");
```

- **Usage**: Specify the Image's Path Using **`url()`**.

  > When Using `url()`, It's **Better** to Put the **Path** Inside Single Quotes (`''`) Followed by `./` or `../`. 🌟

<br>

### 📍 **`background-position`**

Sets the **Starting Position** of the **`background-image`**.

```css
background-position: center; /* Centered Both Horizontally and Vertically */
```

- **Default Value**: `left top`.

- **Other Values**: `left`, `center`, `right`, **AND** `top`, `center`, `bottom`

- **Partial Values**: If only **One** Keyword is Provided, the Other **Defaults** to **`center`**.

<br>

### 📏 **`background-size`**

Controls How the `background-image` is **Scaled** Relative to **its Container**.

```css
background-size: cover;
```

**Values**:

- **`auto`** (_Default Value_): The **Intrinsic Size** of the Image.

- **`cover`**: **Stretches** the Image to **Fill the Entire Container**, Cropping Excess While **Maintaining the `aspect-ratio`**.

- **`contain`**: **Fits** the Entire Image Within the Container, Preserving `aspect-ratio`. May **Leave Empty Space** in the Container **Uncovered**.

- **`<length>`**/**`<percentage>`**

  - Specifies **Size** using **Units** (_`px`, `rem`, etc._) or `%` (_Relative to its Container_).

  - If only **One** Value is given, the **Second** is set to `auto`.

<br>

### 🔁 **`background-repeat`**

Controls **Repetition** of the **`background-image`** When Space is Available.

```css
background-repeat: no-repeat;
```

- **Default Value**: **`repeat`** (_Repeats Horizontally & Vertically_).

- **Other Values**:

  - **`no-repeat`** → No Repetition.

  - **`repeat-x`** → Horizontal Only.

  - **`repeat-y`** → Vertical Only.

<br>

### 🔗 **`background-attachment`**

Controls How a **`background-image`** Behaves when Scrolling.

- **Default Value**: `scroll`.

  - The Background Scrolls Along with the Element (_Normal Behavior_).

- **Most Common Value**:

  - **`fixed`** → The Background Stays Locked to the Viewport (_Creates a Cool **Parallax Effect**_).

<br>

### 🎭 **`mask-image`**

Applies a **Mask Layer** Over an Element to **Visually Crop** the `background-image` Based on the Shape of the Mask.

Behaves Similarly to `background-image` — You Can Control its **Size, Position, and Repetition**.

```css
mask-image: url("./path.extension");
mask-size: cover;
mask-position: center;
mask-repeat: no-repeat;
```

> Commonly Used for **Creative Effects**, Like Revealing Only Part of an Image Based on a **Shape** or **Opaqueness**. 🌟

**Free Images and Videos Sites**: [Pexels](https://www.pexels.com/) | [Pixabay](https://pixabay.com/) | [Vecteezy](https://www.vecteezy.com/)

**Video Cutter Tool**: [123Apps](https://online-video-cutter.com/)

**Video to GIF Tool**: [EzGIF](https://ezgif.com/)

<br>

### 🌅 **`linear-gradient()`**

Creates a Smooth Gradient that Transitions from One Color to Another.

```css
background-image: linear-gradient({direction}, color-1, color-2, ...);
```

- **Default {direction}**: `to bottom`.

- **Other {directions}**: `to top`, `to left`, `to right`.

- **Diagonal**: Specify Two Values for a **Diagonal Direction** Effect (e.g. `to bottom right`) or a Specific **Degree** (_e.g., `20deg`_).

- **Color Stops**: Specify Color, `start%`, and `end%` Values.

  > No need to Specify `start%` and `end%` for the First and Last Colors, As They're `0%` and `100%` By Default Respectively.

<br>

## ✏️ **Text**

Defines How Text Appears and Behaves, Controlling Alignment, Spacing, Decoration, and More.

### 🖍️ **Text Color**

Use **`color`** to Specify the **Text** Color.

### 🌈 **Gradient Text Effect**

Apply a **Gradient Color Effect** to Text using `background-clip` and `text-fill-color`.

```css
h1 {
  background-image: linear-gradient(45deg, #12c2e9, #c471ed, #f64f59);

  /* Text Uses its Own Background Gradient */
  color: transparent;
  background-clip: text;
  -webkit-text-fill-color: transparent;
}
```

> Great for Headings, Hero Text, or Logo Styling. 💡
>
> `text-fill-color` Needs the `-webkit-` Prefix for Proper Browser Support. ⚠️

<br>

### 📝 **Text Alignment**

#### ↔️ **`text-align`**

Controls the **Horizontal** Alignment of **Text** or **Inline-Level Content** Within an **Element**.

- **Values**: <div style="display: inline-block; width: 150px; text-align: left; background: #38a169; color: white; padding: 5px; margin-bottom: 15px;">Left <b>(Default Value)</b></div> | <div style="display: inline-block; width: 150px; text-align: center; background: #38a169; color: white; padding: 5px; margin-bottom: 15px;">Center</div> | <div style="display: inline-block; width: 150px; text-align: right; background: #38a169; color: white; padding: 5px; margin-bottom: 15px;">Right</div>

- **Justify**: Stretches Each Line to Make Both the **Left** and **Right** Margins Straight, Like in **Magazines** and **Newspapers**.

  <div style="width: 200px; background: #38a169; color: white; padding: 5px; text-align: justify;">
    This is an example of justified text, where both sides align evenly.
  </div>

<br>

#### 📜 **`direction`**

Controls the Text Direction of an Element.

- **Default Value**: `ltr` (_Left-to-Right_)

- **Other Value**: `rtl` (_Right-to-Left, Useful for Languages like **Arabic**_)

<br>

### 🎀 **`text-decoration` (Used for `<a>`)**

Adds/Removes _Decoration Lines_ to/from Text.

**Values**: <div style="display: inline-block; background: #38a169; color: #fff; padding: 5px; margin: 0 5px 10px 0;">None <b>(Default Value)</b></div> <div style="display: inline-block; background: #38a169; color: #fff; padding: 5px; text-decoration: underline; margin: 0 5px 10px 0;">Underline</div> <div style="display: inline-block; background: #38a169; color: #fff; padding: 5px; text-decoration: overline; margin: 0 5px 10px 0;">Overline</div> <div style="display: inline-block; background: #38a169; color: #fff; padding: 5px; text-decoration: line-through;">Line-through</div>

> AVOID Underlining **Non-Link Text**, as it May Confuse Users. ⚠️

<br>

### 🔠 **`text-transform`**

Controls the Capitalization of Text.

- **Values**: `none` (_Default Value_) | <div style="line-height: 2.5; display: inline-block;"><span style="text-transform: uppercase;">uppercase</span> | <span style="text-transform: lowercase;">lowercase</span> | <span style="text-transform: capitalize;">capitalize</span></div>

<br>

### 📐 **Text Spacing**

- **`letter-spacing`**: <span style="letter-spacing: 2px;">Controls the Space Between Individual Letters.</span>

- **`word-spacing`**: <span style="word-spacing: 7px;">Controls the Space between Words.</span>

- **`line-height`**: Controls the Height of the **_Line Box_** (_the Vertical Space Above and Below Inline Elements_).

  - `line-height` Could be Used to **Center Text Vertically** by Setting it **Equal** to the **`height`**.

    ```css
    /* Works For Single Line Content */
    .center {
      height: 200px;
      line-height: 200px;
      text-align: center; /* To Align it Horizontally as Well */
    }
    ```

<br>

### ⬜ **`white-space` Control**

Controls How Whitespaces and Line-Breaks are Handled Within an Element.

> ONLY Works When the **`width`** is **Smaller** Than the **Content**. ⚠️

<div style="overflow: hidden;">
  <h4><code>white-space: normal;</code></h4>
  <div style="white-space: normal; width: 200px; border: 1px solid #ddd; margin-bottom: 1em; padding: 5px;">
  <b>This Text</b> Will Collapse   Multiple   Whitespaces   into   a   Single    Space and <b>Wrap</b>   Onto the Next Line as Needed.
  </div>

  <h4><code>white-space: nowrap;</code></h4>
  <div style="white-space: nowrap; width: 200px; border: 1px solid #ddd; margin-bottom: 1em; padding: 5px;">
    <b>This Text</b> Collapses Whitespace BUT Stays on a <b>Single Line</b>, Even If Overflowing. (<i>No Wrapping</i>)
  </div>

  <h4 style="line-height: 1.6;"><blockquote><code>min-width: fit-content</code> is <b>MUCH Better</b> than <code>white-space: nowrap 💡</code>
    
  <p style="margin-block-start: 20px;">As it Only Take Up the Space <b>it Needs</b>, <b>Preventing Unnecessary Overflow</b>.</p></blockquote>
  </h4>

  <div style="white-space: nowrap; min-width: fit-content; width: 200px; border: 1px solid #ddd; margin-bottom: 1em; padding: 5px;">
    I'm Much Better than <code>white-space: nowrap </code>
  </div>

  <h4><code>word-break: break-all;</code></h4>
  <p>To Manage Long, Unbreakable Words or Strings that Might Overflow their Container.</p>
  <div style="width: 200px; word-break: break-all; border: 1px solid #ddd; padding: 5px; margin-bottom: 15px;">
    ThisIs@VeryLongWordThatWillBeBrokenIntoSmallerPiecesIfTheContainerIsSmaller.
  </div>
</div>

<br>

### 📜 **`text-overflow`**

Controls How Overflowing Text is Displayed When it Exceeds the Container's Width.

**Common Value**: `ellipsis` ⮕ Replaces Overflowing Text with `...`

```css
.ellipsis {
  white-space: nowrap; /* Prevents Text from Wrapping */
  overflow-x: hidden; /* Hides the Overflowing Text */
  text-overflow: ellipsis; /* Adds "..." to Indicate Cutoff */
}
```

> Use Alongside the **_HTML_ `title=""` Attribute** to Show Cutoff Text as a **Tooltip**. 🌟

<br>

## ✍️ **Font**

Defines How the **Text** Should Appear, Controlling Font Style, Size, Weight, and More.

### 🅰️ **`font-family`**

Specifies the Typeface for the Text.

- **Web Safe Fonts**: [List of Web Safe Fonts](https://www.w3schools.com/CSSref/CSS_websafe_fonts.php)

- **Font Fallbacks**: You can Specify Multiple Fonts as Fallbacks, Separated by Commas.

  ```css
  p {
    font-family: Tahoma, Verdana, sans-serif;
  }
  ```

- **Google Fonts**: [Explore Google Fonts](https://fonts.google.com/)

  - **Importing Google Fonts**:

    - **Link Method** (_Add in `<head>` of HTML_)

    - **@import Method** (_Use in Beginning of the CSS File or `<style>` Block_)

  > Always Include at Least One Fallback Font to Ensure Consistent Rendering Across Browsers. 🌟

<br>

### 🔢 **`font-size`**

Sets the Size of the Text.

- **Default Value**: `16px` (_`1em` = `100%` for Regular Text Elements_).

> To Allow Users to Adjust Text Size, Use _Relative Units_ (e.g. `rem` and `em`) Instead of `px` for Better Accessibility. 🌟

<br>

### 🏋️‍♂️ **`font-weight`**

Controls the Thickness of Characters.

- **Values**:

  - **`normal`**: `400` (_Default Value_)

  - **`bold`: `700`**

  - Can Range from `100` to `900` for Various Weight Levels.

<br>

### 🖋️ **`font-style`**

Specifies Whether the Text Should Be Displayed in Italic or Not.

- **Values**:

  - **`normal`**: Default Style (No Italics).

  - **`italic`**: <i>Italicized Text</i>.

<br>

### 🎭 **`@font-face`**

Lets You **Load Custom Fonts Locally** Without Relying on **CDN**s or External Services.

> Perfect for Optimizing Load Times and Ensuring Font-Availability. 🌟

**How to Use It**:

1. **Download** the Font from [Google Fonts](https://fonts.google.com/) or Any Trusted Source.

2. Use [Font Squirrel Generator](https://www.fontsquirrel.com/tools/webfont-generator) to Convert Fonts to `.woff2` or `.woff` (_Preferred Formats for Web_) as they're Much Smaller in Size (_Compared to `ttf` and `otf`_).

3. Define Font Faces

   ```css
   @font-face {
     font-family: "CustomFont";
     src: url("./assets/fonts/font-regular.woff2") format("woff2"), url("./assets/fonts/font-regular.woff")
         format("woff");
     font-weight: 400; /* normal */
     font-style: normal;
   }

   @font-face {
     font-family: "CustomFont";
     src: url("./assets/fonts/font-bold.woff2") format("woff2"), url("./assets/fonts/font-bold.woff")
         format("woff");
     font-weight: 700; /* bold */
     font-style: normal;
   }

   @font-face {
     font-family: "CustomFont";
     src: url("./assets/fonts/font-italic.woff2") format("woff2"), url("./assets/fonts/font-italic.woff")
         format("woff");
     font-weight: 400; /* normal */
     font-style: italic;
   }
   ```

**Key Rules**

**`font-family`**: Assign Any Name (_e.g., `"CustomFont"`_). Use this Later in Your CSS.

**`src`**: Points to the Font Files. The Browser Selects the **First Supported Format** (_prioritize `.woff2`_).

**`font-weight`/`font-style`**:

- Acts as a **"label"** for the Browser. When you use `font-weight: bold` in your CSS, the Browser Fetches the File with `font-weight: 700` defined in `@font-face`.

- **Must match** the Actual Font File’s Style (_e.g., Don’t Label a Thin Font as `bold`_).

  > Declare **ALL Variants** (_`regular`, `bold`, `italic`_) Separately. Missing Definitions Force Browsers to Fake Styles (_Ugly and Inconsistent_). 🔥

<br>

### 📲 **Responsive `font-size`**

```css
font-size: clamp(1.8rem, calc(7vw + 1rem), 5rem); /* Adjust Accordingly */
```

**`vw`** Ensures Large Headings Scale Smoothly on Smaller Screens.

**`clamp()`** Prevents Text from becoming **Too Large** on _Ultra-Wide Screens_ or **Too Small** on _Narrow Ones_.

**`calc()`** to Add Flexibility Combining `vw` with `rem`, Improving Readability when Zooming In and Out.

<br>

## 🥷 **Shadows**

### 🌑 **`box-shadow`**

Adds Shadow to **_Block-Level_** Elements.

**Values Order**: `h-shadow v-shadow blur spread color inset`

- The **`spread`** Parameter Defines the Spread Radius.

- The **`inset`** Parameter Changes the Shadow from an Outer Shadow (Outset) to an **Inner Shadow**.

  > More than One Shadow Can be Applied Using Commas (`,`). 💡

[🔗 Box Shadow Generator](https://html-CSS-js.com/CSS/generator/box-shadow/)

<br>

### 🌘 **`text-shadow`**

Adds Shadow to **Text**.

**Values**: `h-shadow v-shadow blur color`

> More than One Shadow Can be Applied Using Commas (`,`). 💡

[🔗 Text Shadow Generator](https://html-css-js.com/css/generator/text-shadow/)

<br>

### 🖼️ **`drop-shadow`**

<img src="https://css-irl.info/drop-shadow-01.jpg" style="max-width: 100%;">

Unlike `box-shadow`, **`filter: drop-shadow()`** Applies a Shadow ONLY to **Non-Transparent Parts** of an Image or Icon.

> `drop-shadow()` is the **Best Option** for _PNG_ Images, _SVGs_, and _Icons_. Since they have No Background (_Transparent Pixels_). 💡
>
> ```css
> svg {
>   filter: drop-shadow(5px 5px 5px rgba(0, 0, 0, 0.3));
> }
> ```

<br>

## 📦 **Flexbox**

A Layout Model Designed for Arranging Elements in a **Single Row** or **Single Column** Efficiently.

Siblings Sit Next to One Another and The Container Occupies **100%** of its Parent's `width`.

<!-- Display Flex vs Block vs Inline-Flex -->
<div id="displayFlex" style="margin: 20px 0; background-color: #323741; padding: 15px; border-radius: 8px;">

  <!-- Button Container -->
  <div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 10px; box-sizing: border-box;">
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setDisplay('flex')">Display: Flex</button>
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setDisplay('block')">Display: Block</button>
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setDisplay('inline-flex')">Display: Inline-Flex</button>
  </div>

  <!-- Display Example -->
  <div id="displayExample" style="display: flex; flex-wrap: wrap; gap: 15px; border: 2px dashed #4A5568; padding: 10px; background-color: #282C34; border-radius: 5px; overflow: hidden; box-sizing: border-box;">
    <div style="padding: 20px; margin: 10px 0; background-color: #ff6f61; color: white; text-align: center; border-radius: 4px;">1</div>
    <div style="padding: 20px; margin: 10px 0; background-color: #4caf50; color: white; text-align: center; border-radius: 4px;">2</div>
    <div style="padding: 20px; margin: 10px 0; background-color: #2196f3; color: white; text-align: center; border-radius: 4px;">3</div>
  </div>

</div>
<script>
  function setDisplay(displayType) {
    const example = document.getElementById('displayExample');
    example.style.display = displayType;
  }
</script>

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🏠 **Flex Parent Properties**

#### 🛣️ **`flex-direction`**

Defines in Which Direction the Container Stacks the Flex Items.

**Values**: `row` (_Default Value_) | `column` | `row-reverse` | `column-reverse`

> When Using `row`, Items Follow the Page's `direction` (`ltr` or `rtl`). ⚠️

<!-- Flex Direction -->
<div id="flexDirection" style="margin: 20px 0; background-color: #323741; padding: 15px; border-radius: 8px;">

  <!-- Button Container -->
  <div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 10px; box-sizing: border-box;">
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setFlexDirection('row')">Flex Direction: Row (Default Value)</button>
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setFlexDirection('row-reverse')">Flex Direction: Row-Reverse</button>
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setFlexDirection('column')">Flex Direction: Column</button>
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setFlexDirection('column-reverse')">Flex Direction: Column-Reverse</button>
  </div>

  <!-- Flex Direction Example -->
  <div id="directionExample" style="display: flex; flex-wrap: wrap; gap: 15px; border: 2px dashed #4A5568; padding: 10px; background-color: #282C34; border-radius: 5px; overflow: hidden; box-sizing: border-box;">
    <div style="padding: 20px; margin: 10px 0; background-color: #ff6f61; color: white; text-align: center; border-radius: 4px;">1</div>
    <div style="padding: 20px; margin: 10px 0; background-color: #4caf50; color: white; text-align: center; border-radius: 4px;">2</div>
    <div style="padding: 20px; margin: 10px 0; background-color: #2196f3; color: white; text-align: center; border-radius: 4px;">3</div>
  </div>
</div>
<script>
  function setFlexDirection(direction) {
    const example = document.getElementById('directionExample');
    example.style.flexDirection = direction;
  }
</script>

</br>

#### 🎁 **`flex-wrap`**

Controls Whether Items Wrap to a New Line If They Exceed the Container's Width.

**Values**:

- **`nowrap`** (_Default Value_) → All Items Stay in a **Single Line** (_Even If They Overflow_).

- **`wrap`** → Items Move to a **New Line** (_If Needed_).

<!-- Flex Wrap -->
<div id="flexWrap" style="margin: 20px 0; background-color: #323741; padding: 15px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);">

  <!-- Button Container -->
  <div style="display: flex; flex-wrap: wrap; gap: 10px; margin-bottom: 10px;">
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setFlexWrap('nowrap'); this.style.backgroundColor='#1E222A'; setTimeout(() => this.style.backgroundColor='#282C34', 150)">
      Flex Wrap: No Wrap (Default)
    </button>
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setFlexWrap('wrap'); this.style.backgroundColor='#1E222A'; setTimeout(() => this.style.backgroundColor='#282C34', 150)">
      Flex Wrap: Wrap
    </button>
    <button style="padding: 8px 16px; border: 1px solid #4A5568; background-color: #282C34; cursor: pointer; color: #E2E8F0; border-radius: 6px; transition: all 0.2s; white-space: nowrap;"
            onmouseover="this.style.borderColor='#DDD'" 
            onmouseout="this.style.borderColor='#4A5568'"
            onclick="setFlexWrap('wrap-reverse'); this.style.backgroundColor='#1E222A'; setTimeout(() => this.style.backgroundColor='#282C34', 150)">
      Flex Wrap: Wrap-Reverse
    </button>
  </div>

  <!-- Flex Wrap Example -->
  <div id="wrapExample" style="display: flex; flex-wrap: nowrap; gap: 15px; border: 2px dashed #4A5568; padding: 10px; background-color: #282C34; border-radius: 5px; max-width: 100%; overflow: hidden;">
    <div style="padding: 20px; margin: 5px 0; min-width: 100px; flex-grow: 1; background-color: #ff6f61; color: white; text-align: center; border-radius: 4px;">1</div>
    <div style="padding: 20px; margin: 5px 0; min-width: 100px; flex-grow: 1; background-color: #4caf50; color: white; text-align: center; border-radius: 4px;">2</div>
    <div style="padding: 20px; margin: 5px 0; min-width: 100px; flex-grow: 1; background-color: #2196f3; color: white; text-align: center; border-radius: 4px;">3</div>
    <div style="padding: 20px; margin: 5px 0; min-width: 100px; flex-grow: 1; background-color: #fbc02d; color: white; text-align: center; border-radius: 4px;">4</div>
  </div>
</div>
<script>
  function setFlexWrap(wrapType) {
    const example = document.getElementById('wrapExample');
    example.style.flexWrap = wrapType;
  }
</script>

<br>

#### ➖ **`justify-content`**

Aligns Items Along the **Main Axis**.

`justify-content`: `start` (_Default Value_) | `center` | `end` | `space-between` | `space-around` | `space-evenly`

**Main Axis**:

- **For `flex-direction: row`** → Moves Items **Horizontally**.

- **For `flex-direction: column`** → Moves Items **Vertically**.

<!-- Justify Content -->
<div id="justifyContent" style="margin: 20px 0; background-color: #323741; padding: 15px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);">

  <!-- Direction Toggle (Grouped) -->
  <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; background-color: #282C34; padding: 8px; border-radius: 6px; border: 1px solid #4A5568;">
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="toggleDirection('row')">Row (Horizontal)</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="toggleDirection('column')">Column (Vertical)</button>
  </div>

  <!-- Justify Content Buttons (Grouped) -->
  <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; background-color: #282C34; padding: 8px; border-radius: 6px; border: 1px solid #4A5568;">
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setJustifyContent('flex-start')">Start</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setJustifyContent('center')">Center</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setJustifyContent('flex-end')">End</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setJustifyContent('space-between')">Space-Between</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setJustifyContent('space-around')">Space-Around</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setJustifyContent('space-evenly')">Space-Evenly</button>
  </div>

  <!-- Justify Content Example -->
  <div id="justifyExample" style="display: flex; flex-direction: row; justify-content: flex-start; align-items: center; gap: 15px; border: 2px dashed #4A5568; padding: 10px; background-color: #282C34; border-radius: 5px; min-height: 120px; height: auto;">
    <div style="padding: 20px; margin: 5px 0; background-color: #ff6f61; color: white; text-align: center; border-radius: 4px; min-width: 60px;">1</div>
    <div style="padding: 20px; margin: 5px 0; background-color: #4caf50; color: white; text-align: center; border-radius: 4px; min-width: 60px;">2</div>
    <div style="padding: 20px; margin: 5px 0; background-color: #2196f3; color: white; text-align: center; border-radius: 4px; min-width: 60px;">3</div>
  </div>
</div>

<script>
  // Set justify-content property
  function setJustifyContent(value) {
    document.getElementById('justifyExample').style.justifyContent = value;
  }

  // Toggle flex direction (row/column) with proper height management
  function toggleDirection(direction) {
    const example = document.getElementById('justifyExample');
    example.style.flexDirection = direction;
    
    // Reset to default height in row mode
    if (direction === 'row') {
      example.style.height = 'auto';
      example.style.minHeight = '120px';
    } 
    // Set taller height in column mode
    else {
      example.style.height = '350px';
    }
  }
</script>

<br>

#### 🥊 **`align-items` v.s. `align-content`**

| Property          | When It Works?                             | Space Between Items? | Axis Handled   | Requires `flex-wrap`? |
| ----------------- | ------------------------------------------ | -------------------- | -------------- | --------------------- |
| **Align Items**   | Works When Items Are **In a Single Line**  | ✅ **Keeps Space**   | **Cross Axis** | ❌ No                 |
| **Align Content** | Works When Items Are **In Multiple Lines** | ❌ **Removes Space** | **Cross Axis** | ✅ Yes                |

**Cross Axis**:

- **For `flex-direction: row`** → Moves Items **Vertically**.

- **For `flex-direction: column`** → Moves Items **Horizontally**.

<br>

**`align-items`**: Aligns Individual Items Along the **Cross Axis**.

**Values**: `stretch` (_Default Value_) | `start` | `center` | `end`

</br>

**`align-content`**: Controls the Alignment of **Multiple Rows** (_Or Columns in Case of `flex-direction: column`_) of Items When There's Extra Space Between Them.

**Values**: `stretch` (_Default Value_) | `start` | `center` | `end` | `space-between` | `space-around` | `space-evenly`

<br>

<!-- Align Items & Align Content -->
<div id="alignItemsContent" style="margin: 20px 0; background-color: #323741; padding: 15px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);">

  <!-- Control Buttons (Grouped) -->
  <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; background-color: #282C34; padding: 8px; border-radius: 6px; border: 1px solid #4A5568;">
    <button id="wrapToggle" style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="toggleWrap()">Flex-Wrap: Off</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="toggleDirection2('row')">Row (Horizontal)</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="toggleDirection2('column')">Column (Vertical)</button>
  </div>

  <!-- Align Items Buttons (Grouped) -->
  <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; background-color: #282C34; padding: 8px; border-radius: 6px; border: 1px solid #4A5568;">
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignItems('flex-start')">Align Items: Start</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignItems('center')">Align Items: Center</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignItems('flex-end')">Align Items: End</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignItems('stretch')">Align Items: Stretch</button>
  </div>

  <!-- Align Content Buttons (Grouped) -->
  <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; background-color: #282C34; padding: 8px; border-radius: 6px; border: 1px solid #4A5568;">
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignContent('flex-start')">Align Content: Start</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignContent('center')">Align Content: Center</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignContent('flex-end')">Align Content: End</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignContent('space-between')">Align Content: Space-Between</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignContent('space-around')">Align Content: Space-Around</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignContent('space-evenly')">Align Content: Space-Evenly</button>
  </div>

  <!-- Example Container -->
  <div id="alignExample" style="display: flex; flex-wrap: nowrap; flex-direction: row; gap: 15px; border: 2px dashed #4A5568; padding: 10px; background-color: #282C34; border-radius: 5px; max-height: 300px; overflow: auto; box-sizing: border-box; justify-content: center;">
    <div style="padding: 20px; background-color: #ff6f61; color: white; text-align: center; border-radius: 4px; min-width: 60px;">1</div>
    <div style="padding: 20px; background-color: #4caf50; color: white; text-align: center; border-radius: 4px; min-width: 60px;">2</div>
    <div style="padding: 20px; background-color: #2196f3; color: white; text-align: center; border-radius: 4px; min-width: 60px;">3</div>
    <div style="padding: 20px; background-color: #ffc107; color: white; text-align: center; border-radius: 4px; min-width: 60px;">4</div>
    <div style="padding: 20px; background-color: #9c27b0; color: white; text-align: center; border-radius: 4px; min-width: 60px;">5</div>
    <div style="padding: 20px; background-color: #E91E63; color: white; text-align: center; border-radius: 4px; min-width: 60px;">6</div>
  </div>
</div>

<script>
  // Set align-items property
  function setAlignItems(value) {
    const example = document.getElementById('alignExample');
    example.style.alignItems = value;
    // Reset align-content when align-items is changed
    example.style.alignContent = 'normal'; 
  }

  // Set align-content property
  function setAlignContent(value) {
    document.getElementById('alignExample').style.alignContent = value;
  }

  // Toggle flex-wrap
  function toggleWrap() {
    const example = document.getElementById('alignExample');
    const wrapButton = document.getElementById('wrapToggle');
    const isWrapped = example.style.flexWrap === 'wrap';
    
    example.style.flexWrap = isWrapped ? 'nowrap' : 'wrap';
    wrapButton.textContent = `Flex-Wrap: ${isWrapped ? 'Off' : 'On'}`;
    wrapButton.style.backgroundColor = isWrapped ? '#1E222A' : '#4CAF50';
  }

  // Toggle flex-direction
  function toggleDirection2(direction) {
    const example = document.getElementById('alignExample');
    example.style.flexDirection = direction;
    example.style.height = direction === 'column' ? '500px' : '300px';
  }
</script>

<br>

#### 🕳️ **`gap`**

Defines the Space Between Rows and Columns (_Acts like `margin`_).

Works as a Shorthand for `row-gap` and `column-gap`.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🧱 **Flex Children Properties**

#### 🧍 **`align-self`**

Overrides the `align-items` Property for a Specific Item.

**Values**: `stretch` (_Default Value_) | `start` | `center` | `end`

<!-- Align Self: Stretch, Start, Center, End -->
<div id="alignSelfDemo" style="margin: 20px 0; background-color: #323741; padding: 15px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);">

  <!-- Control Buttons (Grouped) -->
  <div style="display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 12px; background-color: #282C34; padding: 8px; border-radius: 6px; border: 1px solid #4A5568;">
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignSelf('stretch')">Align Self: Stretch</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignSelf('flex-start')">Align Self: Start</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignSelf('center')">Align Self: Center</button>
    <button style="padding: 8px 12px; border: 1px solid #4A5568; background-color: #1E222A; cursor: pointer; color: #E2E8F0; border-radius: 4px; transition: all 0.2s; flex-grow: 1; min-width: 120px; font-size: 14px;"
            onclick="setAlignSelf('flex-end')">Align Self: End</button>
  </div>

  <!-- Example Container -->
  <div id="alignSelfExample" style="display: flex; gap: 15px; border: 2px dashed #4A5568; padding: 10px; background-color: #282C34; border-radius: 5px; height: 150px; width: 100%; box-sizing: border-box;">
    <div style="flex-grow: 1; padding: 20px; background-color: #ff6f61; color: white; text-align: center; border-radius: 4px;">1</div>
    <div style="flex-grow: 1; padding: 20px; background-color: #ffc107; color: white; text-align: center; border-radius: 4px;" id="itemToAlign">Align Me</div>
    <div style="flex-grow: 1; padding: 20px; background-color: #2196f3; color: white; text-align: center; border-radius: 4px;">3</div>
    <div style="flex-grow: 1; padding: 20px; background-color: #4caf50; color: white; text-align: center; border-radius: 4px;">4</div>
  </div>
</div>

<script>
  function setAlignSelf(value) {
    const item = document.getElementById('itemToAlign');
    item.style.alignSelf = value;
  }
</script>

<br>

#### ⚡ **`flex` Shorthand**

Combines `flex-grow`, `flex-shrink`, and `flex-basis`.

```CSS
.children {
  flex: 1;
}
```

**Equivalent To**:

- **`flex-grow: 1`**: Allows the Flex Item to Grow and Take Up Any Available Space in the Flex Container.

- **`flex-shrink: 1`**: Allows the Flex Item to Shrink if Necessary (_When the Container is Too Small_).

- **`flex-basis: 0%`**: Sets the **Initial Size** of the Flex Item to **`0%`** Before Free Space is Distributed, This Means the **Item's Size** is Primarily **Determined** by **`flex-grow`**.

<br>

#### 🔢 **`order`**

- Defines the Order of Items in the Flex Container.

  **Default Value**: `0`

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🛳️ **`display: inline-flex`**

Acts Like `flex`, But Behaves Like an **Inline-Level Element** (_Similar to `inline-block`_).

- Still Supports All Flexbox Features (`align-items`, `gap`, etc.)

- Flows with Text, Making It Ideal for _Inline UI Elements_.

  ```css
  .badge {
    display: inline-flex; /* Stays Inline with Text */
    align-items: center; /* Vertically Aligns Content */
    gap: 0.5rem;
  }
  ```

<br>

> Great for **Icon + Text Combos**, **Badges**, or **Buttons** Inside Paragraphs.

</br>

## 🌐 **Grid**

Ideal for Complex Layouts Involving **Rows and Columns Together**.

<img src="https://assets.awwwards.com/awards/element/2023/11/6557e6420213c468237972.jpg" style="max-width: 100%">

### 🏠 **Grid Parent Properties**

Enabling Grid Layout on the **Parent Container**.

```css
.parent {
  display: grid;
}
```

#### 🏗️ **`grid-template-columns/rows`**

Defines the Number and Size of **Columns** or **Rows**.

```css
grid-template-columns: 100px 50% auto;
grid-template-rows: repeat(3, 1fr);
```

- **Values**: `px` | `%` | `auto` | `fr`

- **Functions**: `repeat()` | `minmax()` | **Combinations**

<br>

#### 🏆 **`fr` vs `auto`**

- **`fr`** = **Fractional Unit** → Distributes **Remaining Space** Evenly, and **Dominates** `auto` (_If Both Exist_).

- **`auto`** = Fits Content Based on **Intrinsic Size**, and Expands to **Fill Extra Space** (_Only if no `fr` Units Compete_).

**When Used Together**:

```css
grid-template-columns: auto 1fr;
/* auto Column -> Sizes itself to Fit its Content,
     fr Column -> Takes All Remaining Space Left */
```

**NOTE**: In `grid-template-rows`, `auto` and `fr` Only Work Properly When the **Parent Height is Defined** (As it is `fit-content` by Default). ⚠️

<br>

#### 🔄 **`repeat()` Function**

```css
grid-template-columns: repeat(auto-fill, minmax(100px, 1fr));
/* Or grid-template-rows */
```

The `repeat()` Function **Simplifies** Repeating Column/Row Patterns.

- **First Parameter** (_Defines Number of Columns/Rows_):

  - A Number → Fixed Amount of Tracks (_e.g., `3`_)

  - `auto-fill` → Fills the Space with **As Many Columns/Rows as Possible** (_Even if Some Are **Empty**_).

  - `auto-fit` → Fills the Space with **As Many Columns/Rows as Needed** (_Does NOT Leave Anything Empty_).

- **Second Value** (_Size of Each Column/Row_):

  - A Fixed Size (_e.g., `200px` or `20%`_)

  - `auto` and `fr` Units

  - A Range Using `minmax(min, max)`

  <br>

  > `auto-fill` and `auto-fit` Only Work with `minmax()` in Responsive Grids. ⚠️

<br>

#### 🤹 [**`auto-fill` v.s. `auto-fit`**](https://www.youtube.com/watch?v=HOUMF5qMAbA)

```html
<div class="parent">
  <div>Child 1</div>
  <div>Child 2</div>
  <div>Child 3</div>
  <div>Child 4</div>
  <div>Child 5</div>
</div>

<style>
  .parent {
    display: grid;
    width: 750px;

    grid-template-columns: repeat(
      auto-fill,
      minmax(100px, 1fr)
    ); /* or auto-fit */
  }
</>
```

#### 🌊 **`auto-fill`**

- **750px / 100px** = <span style="color: DarkMagenta; font-weight: bold">7</span>R0.5

- <b><span style="color: DarkMagenta; font-weight: bold">7</span> Columns</b> (_5-Filled + 2-Empty_)

- **Each Column Width**: 750px / <span style="color: DarkMagenta; font-weight: bold">7</span>

#### 🥛 **`auto-fit`**

- <b>Only <span style="color: cornflowerblue; font-weight: bold">5</span> Children Exist</b> (_Discards 2-Empty Columns_)

- **Each Column Width**: 750px / <span style="color: cornflowerblue; font-weight: bold">5</span>

<br>

#### 🧭 **`justify-content` / `align-content`**

Used to Align Grid Content.

`justify-content`: Aligns **Horizontally** (_X-Axis_)

`align-content`: Aligns **Vertically** (_Y-Axis_)

**Default Value**: `stretch`

> Only Works if **Total Track (_Elements_) Sizes** < **Container Size**.
>
> Both **WON'T Work** if `fr` is Used (_Tracks are Already Stretched_).
>
> When Using `auto`, the Content Defaults to `fit-content`.
>
> `align-content` Won’t Work if the Parent Doesn’t Have a Defined `height` (_as it is Set to `auto`/Expands by Default_).

<br>

#### 🕳️ **`gap`**

Sets the Spaces Between Rows and Columns (_Similar to `margin`_).

Works as a Shorthand for `row-gap` and `column-gap`.

<br>

#### ⚡ [**`grid-auto-*`**](https://www.youtube.com/watch?v=yAO5hsNuGZA) **(_Implicit Behavior_)**

Controls How **Extra Items** Are Placed When There Are **More Children Than Defined Tracks**.

Great For Dividing Sections Evenly (_e.g., Halves, Thirds, etc_).

```html
<style>
  .parent {
    display: grid;
    grid-template-columns: 500px 400px;
    gap: 1em;

    grid-auto-flow: column;
    grid-auto-columns: 1fr;
  }
</style>

<div class="parent">
  <div>Item 1</div>
  <div>Item 2</div>
  <div>Item 3</div>
  <!-- Overflow Item -->
</div>
```

- **`grid-auto-flow`**

  - `row` _(Default Value_): New items Flow into **New Rows** (_Vertically_).

  - `column`: New items Flow into **New Columns** (_Horizontally_).

- **`grid-auto-columns`** / **`grid-auto-rows`**: Define the **Size of Extra Columns/Rows**.

<br>

### 👶 **Grid Children Properties**

#### 🧮 **`grid-column` / `grid-row`**

Used to Merge/Span Across Columns or Rows by Referencing **Grid Lines**.

```css
grid-column: start / end;
grid-row: start / end;
```

<img src="https://i.sstatic.net/0Uc8D.png"  style="display: block; margin-block-end: 15px; max-width: 100%;">

_Lines are Numbered, Tracks are the Spaces Between Lines._

```css
grid-column: 1 / 4; /* Starts at Line 1, Ends at Line 4 */
```

Use `-1` to Reference the **Last Line**:

```css
grid-column: 1 / -1; /* Merge All Columns, Takes Up One Complete Row */
```

<br>

### 🗺️ **Named Grid Areas**

1. **Assign a Name to Each Child**

   ```css
   header {
     grid-area: head;
   }
   ```

   > _Or Use Inline Style_:
   >
   > ```html
   > <header style="grid-area: head">Header</header>
   > ```

2. **Define the Layout in the Parent Element**

   ```css
   .parent {
     display: grid;
     grid-template-areas:
       "head head head"
       "nav  main side"
       "nav  main ."
       "foot foot foot";
   }
   ```

   > Use `.` for Empty Cells. 💡
   >
   > Children Without a **Matching** `grid-area` Won’t Show Up. ⚠️

<br>

### 🧱 [**Masonry Layout**](https://www.youtube.com/watch?v=x1qlKvJdHzI&t=155s)

<img src="https://www.freecodecamp.org/news/content/images/2024/06/masonry-layout.png" style="max-width: 100%;">

Used to Create _Pinterest-Style_ Grids with Items Flowing **Vertically** in Columns.

- **`column-count`**: Sets the **Number of Columns** You Want.

- **`column-width`**: Defines the **Minimum Width per Column**. Browser Will Auto-Adjust the Count Based on Container Size.

  - If there's Extra Space that Won't Fit Another Column this Space will be Distributed Across Other Columns.

- **`columns`**: Shorthand for `column-width` and `column-count`.

  ```css
  .gallery {
    columns: 3 250px;
  }
  ```

- **`column-gap`**: Sets the **Horizontal Spacing** Between Columns.

  > Use `margin-block-end` on Items to Create **Vertical Spacing** Between Them.
  >
  > ```css
  > .gallery {
  >   column-gap: 1rem;
  > }
  >
  > .gallery-item {
  >   margin-block-end: 1rem;
  > }
  > ```

<br>

> This Layout **Does Not Preserve Item Order** Like Grid or Flexbox.
>
> Items Are Placed _Top-to-Bottom_ Then _Left-to-Right_ Based on **Column Height**.
>
> Use for Image Galleries or Cards with Varying Heights Where Order Isn't Crucial. 🌟

<br>

## 🌀 **Dynamic Effects**

### 🎩 **`transform`**

Applies One or More Visual Changes to an Element like Position, Scale, or Rotation.

**Functions**:

- **`translate(x, y)`**: Moves an Element. 🚶

  - **NOTE**: If **`y`**'s Value is **Omitted**, it will be Treated like **`0`**. ⚠️

- **`rotate(x)`**: Rotates an Element. 🔄

  - Takes Only **One Value**. ⚠️

  - **`+`ve Value** → Rotate in the **Clockwise** Direction.

  - **`-`ve Value** → Rotate in the **Anti-Clockwise** Direction.

- **`scale(x, y)`**: Scales an Element. 🔍

  - if `y`'s Value is **Omitted**, Defaults to **`x`**'s Value (_Unlike `translate`_). ⚠️

  - A **Negative Value** Results in a **Point Reflection** in that **Dimension**. 💡

<br>

> Use **`transform-origin`** to Specify the **Pivot Point** of Transformations.
>
> **Default Value**: `center center`.
>
> **Possible Values**: `top` | `center` | `bottom` **AND** `left` | `center` | `right`.

> You Can Use `translate/rotate/scale: x y;` Properties Without Needing to Call `transform`. 💡
>
> ```css
> .element {
>   translate: 10px; /* = 10px 0 */
>   scale: 2; /* = 2 2 (Uniform Scale) */
>   rotate: 90deg; /* 90deg in the Clockwise Direction */
> }
>
> /* Equivalent To */
> .element {
>   transform: translate(10px) scale(2) rotate(90deg);
> }
> ```

<br>

### ⏳ **`transition`**

Smoothly Animate **Changes** in _CSS_ Properties (_e.g., `:hover` Effects_).

```css
btn {
  color: #0078ff;
  background-color: #fff;
  transition: color 0.3s, background-color 0.3s;
}
btn:is(:hover, :focus-visible) {
  color: #cde1f8;
  background-color: #0078ff;
}
```

**To Create a Transition Effect, You MUST Specify Two Things**:

1. The **_CSS_ Property** You Want to Add an Effect to **`transition-property`**:

   -> `all` (_Default Value_) | Specific Property (_e.g., `width`_)

   > **Avoid** Using `transition-property: all` As it Can Cause **Performance Issues** and **Unwanted** Side Effects. ⚠️

<br>

2. The **Duration** of the Effect **`transition-duration`**:

   -> Default Value is `0`, Which Means No Effect.

   -> You Can Use Both **`s`** and **`ms`** Where `1s = 1000ms`

<br>

**Other Properties**:

- **`transition-timing-function`**: Defines the _Speed Curve_ of the Transition, **Takes the Following Functions**:

  | Function                                                               | Description                                                                   |
  | ---------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
  | **`ease`** (_Default Value_)                                           | Slow Start → **Fast** Midway → Slow End                                       |
  | **`ease-in-out`**                                                      | Slow Start → Linear Mid → Slow End (_Smoother than `ease`_)                   |
  | **`linear`**                                                           | Constant Speed Throughout                                                     |
  | **`ease-in`**                                                          | Slow Start → Fast Finish                                                      |
  | **`ease-out`**                                                         | Fast Start → Slow End                                                         |
  | [**`cubic-bezier`**](https://youtu.be/aCWeVAu0v2U?si=6cHCFrD9I14Zgthd) | Create a [_Custom Curve_](https://easingwizard.com/)                          |
  | **`steps(n)`**                                                         | Divides the `transition-duration` into `n` Intervals that are Equal in Length |

- **`transition-delay`**: Sets a Wait Before the Transition Starts.

  > Apply transition-delay Inside the `:hover` Block (_Not on the Default State_).
  >
  > ```css
  > .figure {
  >   scale: 1;
  >   transition: scale 0.3s ease-out; /* No Delay Here */
  > }
  >
  > /* Hover state (Delay ONLY On Hover) */
  > .figure:is(:hover, :focus-visible) {
  >   scale: 1.2;
  >   transition-delay: 0.5s; /* 0.5s Delay ONLY Triggers On Hover */
  > }
  > ```
  >
  > This Ensures the Delay Happens Only on Hover, Not Both Ways.

<br>

- **`transition` Shorthand**

  ```css
  transition: property duration timing-function delay;
  ```

  > More than one Property Can be Selected Using a Comma (`,`) Separator. 💡
  >
  > ```css
  > transition: width 2s, height 4s
  > /* OR */
  > transition-property: width, height;
  > transition-duration: 4s, 2s;
  > ```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🎞️ [**`animation`**](https://youtu.be/_z_WUh-GuPM?si=8AJu-wxHywshzfN8)

Creates a **Complex, Multi-Step** Animations with **Full Control**.

```css
/* The Element to Apply the Animation to */
div {
  animation-name: example;
  animation-duration: 4s;
}

/* The Animation Code */
@keyframes example {
  from {
    background-color: red;
  }
  to {
    background-color: yellow;
  }
}
```

> For **Two-Point** Animations You Can Use Both **from{}** and **to{}**, But In Case You Wanna Specify More Points You Can Use **% Values**. 💡

**In Order for the Animation to Work, You MUST Specify Three Things**:

1. **`animation-name`**: Binds the Element with the Animation.

2. **`animation-duration`**: Specifies How Long Should the Animation Take.

   - **Default Value**: `0`, Which Means **No Effect**.

3. **`@keyframes`**: The Animation to Run.

[**Other Properties**](https://www.w3schools.com/CSS/CSS3_animations.asp):

- **`animation-delay`**: Sets a Wait Before the Animation Starts.

- **`animation-iteration-count`**: Specifies the **Number** of Times an Animation Should Run.

  - **Common Value**: **`infinite`**

- **`animation-direction`**: Defines the Playback Order.

  - **`normal`** (Default Value): The Animation is Played as Normal (_Forwards_).

  - **`reverse`**: The Animation is Played in Reverse Direction (_Backwards_)

  - **`alternate`** - The Animation is Played Forwards First, then Backwards`

- **`animation-timing-function`**: Controls the Speed Curve (Similar to that of _`transition`_).

- **`animation-fill-mode`**: Specifies the **Final Styling** Applied on the _Animated Element_

  - **`none`** (Default Value): Animation will NOT Apply any Styles to the Element Before or After it is Executing

  - **`forwards`**: Keeps **Final Frame Styles** After the Animation.

  - **`backwards`**: Applies **First Frame Styles** During the `delay`.

  - **both**: The Animation will Follow the Rules for Both Forwards and Backwards.

- **`animation` Shorthand**

  ```css
  animation: name duration timing-function delay iteration-count direction
    fill-mode play-state;
  ```

<br>

> Use the **`will-change` Property** to Optimize Animations, By Letting the Browser Know Which Properties and Elements are just about to be Manipulated. 🌟
>
> ```css
> .element {
>   will-change: transform, opacity;
> }
> ```

> To Stop the Animation On **`:hover`** Use: 💡
>
> ```css
> .box:is(:hover, :focus-visible) {
>   animation-play-state: paused;
> }
> ```
>
> **Default Value**: `running`.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🎢 [**Scroll-Based Animations**](https://youtu.be/pFtxR-O78sY?si=bdodgSp9KQMaQMDO)

Trigger Animations as Elements **Enter**/**Exit** the **Viewport** (_Ideal for Dynamic, Engaging Layouts_).

**There Key Techniques**:

1. **Spin Element on Scroll**

   ```css
   .auto-rotate-element {
     animation: spinOnScroll;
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

- **Top** of the _Viewport_ is `100%`, While the **Bottom** is `0%`.

- **No Need for `animation-duration`** as the Animation is Controlled by **How Fast the User Scrolls the Page** (_Scroll-Based Timeline_).

  > Perfect for Icons, Logos, or Decorative Visuals.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

2. **Reveal Element on Scroll (_Most Common_)**

   ```css
   .scroll-show {
     animation: fadeInOnScroll both;
     animation-timeline: view(70%, 5%);
     /* Ends 30% (100% - 30%) from Bottom, Starts 5% from Bottom */
   }

   @keyframes fadeInOnScroll {
     from {
       opacity: 0;
       translate: 0 20px;
       scale: 0.3;
     }
     to {
       opacity: 1;
       translate: 0 0;
       scale: 1;
     }
   }
   ```

**Key Settings**:

- **`view(endPos, startPos)`**: Adjust `70%`/`50%` to Control when the Animation Triggers.

- **`both`**: **Retains** its **Starting** and **Ending** Styles.

  > Great for Headings, Paragraphs, and Feature Blocks.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

3. **Highlight Element Mid-Scroll**

   ```css
   .scroll-highlight {
     animation: highlightOnScroll linear both;
     animation-timeline: view();
   }

   @keyframes highlightOnScroll {
     0% {
       filter: blur(40px);
     }
     45%,
     55% {
       filter: blur(0);
       scale: 1.1;
     }
     100% {
       filter: blur(40px);
     }
   }
   ```

- `45%, 55%` Creates the “Sweet Spot” Around the **Center**.

  > Ideal for Stats, Quotes or Punchy CTAs.

<br>

> Keep Scroll Animations **Minimal** and Intentional (_Too Many Can Distract More Than Impress_).

</br>

## 👀 **Hiding and Removing Elements**

### 🫥 **`visibility`**

Controls Whether an Element is **Visible** or **Hidden**, While Still **Occupying its Space and Position** in the Layout.

**Values**: `visible` _(Default Value)_ | `hidden`

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🌫️ **`opacity`**

Controls an Element’s **Transparency Level** Without Removing It from the Flow.

**Range**: `0` _(Fully Transparent)_ to `1` _(Fully Opaque)_

The Element Remains **Interactive** (_Text Can Still Be Selected, Events May Still Fire_). ⚠️

<br>

### 🍹 [**`mix-blend-mode`**](https://youtube.com/shorts/a78e9ctZWPU?si=1cNhtyOOhujGmA-S)

Defines **How an Element Blends** with the Content Behind It (_Like Photoshop Blending Layers, But in CSS_).

[**Some Values**](https://www.w3schools.com/cssref/playdemo.php?filename=playcss_mix-blend-mode): `normal` (_Default Value_) | `screen` | `difference` | `lighten` | `darken`

**Key Difference**:

- Unlike `opacity`, Which **Fades the Whole Element**, `mix-blend-mode` Adds **Creative Blending Options** Based on Background Content.

- It Gives **Visual Diversity** Without Hiding or Removing the Element.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### ⚰️ **`display`**

Defines Whether an Element **Exists in the Layout** or **Not**.

**`display: none`**: Completely Removes the Element from the Document Flow (No Space Reserved, No Interaction, Nothing).

#### [**Animating `display: none`**](https://www.youtube.com/watch?v=vmDEHAzj2XE)

```css
transition: display 0.3s; /* NOPE */
```

You **Can’t Animate** `display` Directly, it’s a _Discrete Property_, Which Means it Switches Instantly and Can’t be Interpolated Like `opacity` or `transform`.

**Workarounds**:

1. Use **`@starting-style`** for **Simple Transitions**:

   ```css
   dialog {
     display: none;
     opacity: 0;

     transition-property: opacity display;
     transition-duration: 0.6s;
     transition-behavior: allow-discrete;
   }

   dialog[open] {
     display: block;
     opacity: 1;
   }

   @starting-style {
     dialog[open] {
       opacity: 0;
     }
   }
   ```

2. **For Complex Animations**: Animate with `@keyframes` and Use `display` Inside:

   ```css
   @keyframes fadeOut {
     from {
       opacity: 1;
       display: block;
     }
     to {
       opacity: 0;
       display: none;
     }
   }
   ```

<br>

## 📱 **Responsive Design**

An Approach to Make Web Pages Render Well on All Screen sizes and Resolutions While Ensuring Good Usability.

### 📺 **Media Queries**

Used to Apply Styles Based on the **Viewport Size**.

```css
@media (48em <= width) {
  /* Styles for Screens Wider than 768px */
}
```

**Media Types**:

- `screen` → For Screens (_Default Type_)

- `print` → For Print Preview or Printing

- `all` → Applies to ALL Media Types

You Can Also Combine Conditions Using **`and`** Keyword:

```css
@media all and (width < 40em) {
  /* Styles for Small Screens */
}
```

### 🗃️ **Container Queries**

Target Styles Based on the **Container’s Size**, Not the Viewport.

Useful When Building **Reusable** or **Nested Components** That Should Adapt Based on Their Parent's Size.

**Requirements**:

1. Set `container-type` on the Element You Want to Observe:

   ```css
   .card {
     container-type: inline-size;
   }
   ```

2. Use `@container` Just Like `@media`:

   ```css
   @container (25em < width) {
     .card-content {
       flex-direction: row;
     }
   }
   ```

### 📊 **Breakpoints Reference**

| Viewport Range   | `rem`/`em` Equivalent | Target Device        |
| ---------------- | --------------------- | -------------------- |
| `width <= 320px` | `width <= 20rem`      | Smartwatches         |
| `width <= 600px` | `width <= 37.5rem`    | Phones               |
| `width <= 992px` | `width <= 62rem`      | Tablets              |
| `992px < width`  | `62rem < width`       | Laptops and Monitors |

> Use `rem` or `em` in `@media`/`@container` Queries for More Consistent & Accessible Breakpoints. 🌟

<br>

## 🎚️ [**Variables & `@property` Rule**](https://www.youtube.com/watch?v=UwNERAV-OiU)

```css
:root {
  --accent-color: #1e90ff;
  --bg-color: #f1f1f1;
}

.element {
  color: var(--accent-color);
  background-color: var(--bg-color);
}
```

### 👍 **Variables – Pros**:

- Update Values **Globally** with Just **One Change**.

- Can Be Defined at **Different Scopes**, Inheriting from Closest Parent.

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

- Help **Reduce Duplication**, Keeping Code **DRY** and **Maintainable**.

### 👎 **Variables – Cons**:

- No Control Over **Inheritance** (_Children Might Not Get the Original Value_).

- **Type-Safe? Nope** → A Variable Can Flip from `100px` to `#fff` Without Warning.

- Cannot Be **Animated** or Used Inside `@keyframes`.

### 🧪 **`@property` to the Rescue!**

The `@property` Rule Gives Superpowers to _Variables_, **By**:

- Locking in a **Fixed Type** Using [**`syntax`**](https://developer.mozilla.org/en-US/docs/Web/CSS/@property/syntax).

- Defining Whether it **Inherits or Not**.

- Setting an **Initial/Fallback Value**.

  ```css
  @property --hue {
    syntax: "<number>";
    inherits: false;
    initial-value: 0; /* Default Fallback Value */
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

  > With `@property`, You Can Finally Animate Custom Values Using `@keyframes` Because the Browser **Knows** the Type.
