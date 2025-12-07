### 🏁 Getting Started

JavaScript is the **Core Language of the Web**, Built to Create **Dynamic**, **Interactive**, and **Smart** Behavior Inside Browsers and Beyond.

> Think of it as the **Brain of the Web** → It Makes Pages _Come Alive_.

<br />

#### JavaScript Key Characteristics

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 150px;">Feature / Property</th>
        <th style="min-width: 310px;">Meaning</th>
        <th style="min-width: 290px;">Why It Matters</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>High-Level</b></td>
        <td>You <b>DON'T</b> Handle Low-Level Tasks like Memory Allocation.</td>
        <td>Lets You Focus on <b>Logic</b>, <b>NOT</b> Hardware Details.</td>
      </tr>
      <tr>
        <td><b>Garbage-Collected</b></td>
        <td>JavaScript <b>AUTOMATICALLY</b> Removes Unused Objects from Memory.</td>
        <td>Prevents Memory Leaks & Keeps Apps Running Smoothly.</td>
      </tr>
      <tr>
        <td><b>Just-in-Time (<i>JIT</i>) Compiled</b></td>
        <td>Code is <b>Parsed & Interpreted First</b> → Allows Flexibility (<i>Run Code INSTANTLY</i>).<br />Then <b>Compiled on the Fly</b> →<br />Boosts Performance.</td>
        <td>You Get the <b>Best of BOTH Worlds</b> → Fast Development + Good Speed.</td>
      </tr>
      <tr>
        <td><b>Multi-Paradigm</b></td>
        <td>Supports <b>Procedural</b>, <b>Object-Oriented</b>, and <b>Functional</b> Styles.</td>
        <td>You Choose the Approach that <b>BEST</b> Fits the Problem.</td>
      </tr>
      <tr>
        <td><b>Prototype-Based Object-Oriented</b></td>
        <td>Objects Inherit Directly from <b>OTHER</b> Objects (<b>NOT</b> Classes).</td>
        <td>Gives JavaScript Its <b>Flexible, Extensible</b> Nature.</td>
      </tr>
      <tr>
        <td><b>Programming Language</b></td>
        <td>A Tool Used to Give Step-by-Step Instructions to a Computer.</td>
        <td>The Foundation of Writing Logic for <b>ANY</b> App or System.</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### What Can We Do With It?

JavaScript Powers **Almost EVERYTHING** Around Modern Software Development → Browser Apps, Servers, Mobile Apps, Desktop Apps, and Even Hardware.

<img src="https://i.postimg.cc/TwtyDNbk/Picsart-25-11-17-20-34-46-396.jpg" style="display: block; max-width: 100%;" alt="React, Angular, Vue, Node.js, React Native, Ionic & Electron" />

- **Frontend** → Build Interactive UI with React, Vue, Angular.

- **Backend** → Build Servers & APIs with **Node.js**.

- **Mobile Apps** → React Native & Ionic for Cross-Platform Development.

- **Desktop Apps** → Electron for Windows, macOS & Linux.

- **Full Stack** → One Language for the ENTIRE Application.

  > JavaScript is the ONLY Language that Runs **EVERYWHERE**.

<br />

#### Brief History

Here’s the Quick Essence:

<img src="https://i.postimg.cc/50G6NYLB/Picsart-25-11-17-21-11-48-340.jpg" style="display: block; max-width: 100%;" alt="JavaScript Timeline" />

> JavaScript Grew from a Simple Browser Scripting Tool to a **Global, Full-Stack Powerhouse**.

---

### 🍀 Four Ways to Run JavaScript

JavaScript Can Run in **Multiple Environments**, EACH Serving a Different Purpose → From Quick Testing to Full Application Development.

<br />

#### Internal (_Embedded_) JavaScript

Add JavaScript **Directly Inside Your HTML File** Using the `<script>` Tag.

```html
<script>
  alert("Hello World!");
</script>
```

Can be Placed Inside **`<head>`**, **`<body>`**, or BOTH.

> For Smoother Loading, Put Scripts **at the End of `<body>`** → Prevents Blocking the Page Render.

<br />

#### External JavaScript (_Recommended Approach_)

Reference a **Separate `.js` File** Using the `src` Attribute.

```html
<script defer src="./path/script.js"></script>
```

- **Advantages**:

  - **Cleaner Structure** → HTML Handles Layout, JavaScript Handles Logic.

  - **Browser Caching** → Faster Reloads & Better Performance.

  - **Reusability** → Same Script Can be Used Across Multiple Pages.

<br />

- **The `defer` Attribute**:

  - Loads the Script **in Parallel** While HTML is Parsing.

  - Executes **ONLY After** the Document is FULLY Parsed.

  - Helps Prevent Errors Like Accessing Elements Before They Exist.

<br />

#### Console Tab

Run JavaScript **INSTANLY** in Your Browser’s DevTools → Perfect for Quick Experiments, Debugging, or Inspecting Values WITHOUT Creating a File.

> **Open It Fast Using**:
>
> `Ctrl + Shift + J` (_Windows / Linux_)
>
> `Command + Option + J` (_macOS_)

<br />

#### `node` Terminal

Run JavaScript **OUTSIDE the Browser** Using the `Node.js` Runtime.

[Download `Node.js` LTS Version](https://nodejs.org/en)

Once Installed, You Can Execute JavaScript Files from ANY Terminal:

```bash
node main.js
```

Use `--watch` Mode to Automatically Re-Run the Script Whenever You Modify It.

```bash
node --watch main.js
```

> Great for **Backend Development**, **CLI Tools**, and **Automation**.

---

### 🔒 Strict Mode

Strict Mode Activates a **Stricter, Cleaner Version of JavaScript**, Helping You Avoid Hidden Mistakes Before They Turn Into Bigger Problems.

```js
"use strict";
```

Place It **at the Very Top** of Your Script to Enable It for the Entire File.

<br />

#### Benefits

- **Blocks Undeclared Variables** → EVERY Variable MUST be Explicitly Declared.

- **Throws Errors for Illegal Assignments** → Trying to Change **READ-ONLY Properties**, **Non-Writable Fields**, or **Reserved Keywords** IMMEDIATELY Fails (_Instead of Quietly IGNORING It_).

- **Prevents Duplicate Function Parameters** → Avoids Confusion and Hard-to-Track Bugs.

- **Reveals Silent Errors** → that Would Normally be Ignored in Non-Strict Mode.

  > Encourages Writing **More Robust, Predictable, and Maintainable Code**.

---

### 🎚️ Variables

Variables Allow You to **Store, Reuse, and Update Data** Throughout Your Program → Making Your Code Dynamic and Flexible.

<br />

#### Values vs. Variables

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 50px;">Term</th>
        <th>Definition</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Value</b></td>
        <td>A Fundamental Piece of Data<br />(<i>e.g., <code>"Mohamed"</code>, <code>23</code></i>).</td>
      </tr>
      <tr>
        <td><b>Variable</b></td>
        <td>A Named Container Used to <b>Store that Value</b> So You Can Access or Modify It <b>WHENEVER</b> Needed.</td>
      </tr>
    </tbody>
  </table>
</div>

> Think of It as a **Box (_Variable_)** Holding a **Pizza (_Value_)**.

<br />

#### Three Ways to Declare a Variable

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 50px;">Keyword</th>
        <th>Usage</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>var</code></b></td>
        <td>Old Legacy Keyword<br />(<i>AVOID Using It in Modern Code</i>).</td>
      </tr>
      <tr>
        <td><b><code>let</code></b></td>
        <td>For Variables Whose <b>Values WILL Change</b> Over Time.</td>
      </tr>
      <tr>
        <td><b><code>const</code></b></td>
        <td>For Values that <b>Stay the SAME</b> After Assignment.</td>
      </tr>
    </tbody>
  </table>
</div>

> **Use `const` by Default**, and Switch to `let` ONLY When You KNOW the Value MUST Change.

---

### ♻️ Variable Lifecycle

EVERY Variable in JavaScript Follows a Specific **Lifecycle** → How It’s Created, When It MUST be Initialized, and Whether You’re Allowed to Re-Declare or Reassign It.

This Behavior Changes Depending on Whether You Use **`var`**, **`let`**, or **`const`**:

<br />

<div style="overflow-x: auto;">
  <table style="text-align: center;">
    <thead>
      <tr>
        <th style="min-width: 50px;">Keyword</th>
        <th style="min-width: 200px;">Initialization Required?</th>
        <th style="min-width: 200px;">Re-Declaration Allowed?</th>
        <th style="min-width: 200px;">Reassignment Allowed?</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>var</code></td>
        <td>🚫 NO</td>
        <td>✅ YES</td>
        <td>✅ YES</td>
      </tr>
      <tr>
        <td><code>let</code></td>
        <td>🚫 NO</td>
        <td>🚫 NO</td>
        <td>✅ YES</td>
      </tr>
      <tr>
        <td><code>const</code></td>
        <td>✅ <b>YES</b></td>
        <td>🚫 NO</td>
        <td>🚫 <b>NO</b></td>
      </tr>
    </tbody>
  </table>
</div>

---

### 🏷️ Identifier Naming Rules

EVERY Variable Needs a **Valid, Unique Identifier** → a Name that Clearly Represents the Data It Holds.

<br />

#### General Rules

- Identifiers CAN Contain Letters (`a-z`, `A-Z`), Numbers (`0-9`), Underscores (`_`), and Dollar Signs (`$`).

- You **CANNOT** Start an Identifier with a **Number**.

- You **CANNOT** Use Reserved JavaScript Keywords (_e.g., `name`, `short`, `delete`_).

- Identifiers ARE **Case-Sensitive** → `myId` ≠ `MyID`.

<br />

#### Best Practices

- Use **camelCase** for Naming Variables (_e.g., `firstName`_).

- Choose **Meaningful Names** Based on the Data They Represent.

---

### 🖨️ Printing & Prompting

Quick, Handy Tools to **Display Information** or **Collect Input** While Running JavaScript Code.

<br />

#### `console.log()`

Prints ANY Value (_or Multiple Values_) to the Console → **EACH Call Adds a New Line AUTOMATICALLY**.

```js
console.log("Hello, World!");
// Hello, World!

console.log("Age:", 25, "Years");
// Age: 25 Years
```

- Accepts **Multiple Arguments**, Separated by Commas (`,`).

- Console AUTOMATICALLY Spaces Them Out.

<br />

#### `console.table()`

<img src="https://i.postimg.cc/3NPgcrBC/Picsart-25-11-17-22-17-32-563.jpg" style="display: block; max-width: 100%;" alt="console.table(obj) in Console Tab" />

Displays **Arrays**, **Objects**, or **Arrays of Objects** in a Clean, Structured Table Format.

- Great for **Debugging**.

- Helps Visualize Data Faster.

<br />

#### `prompt()`

Shows a Small Pop-Up Window Asking the User for Input → Returns that Input as a **String**.

```js
const userName = prompt("Enter Your Name:");
console.log(`Welcome, ${userName}!`);
```

---

### 💬 Template Literals

Template Literals Make Strings **More Powerful, Easier to Read**, and Far More **Flexible** than Traditional Quote-Based Strings.

They Use **Backticks** (<code>``</code>) to Wrap the Text and Unlock Several Extra Features.

<br />

#### String Interpolation

Insert Variables or Expressions Directly Inside Your String Using `${ ... }`.

```js
console.log(
  `My Name is ${firstName}, and I'm ${currentYear - birthYear} Years Old`
);
```

<br />

#### Mix Quotes Freely

Backticks Let You Use **Single** and **Double Quotes** WITHOUT Escaping Anything.

```js
console.log(`He Whispered, "Don't Worry, I'm Here."`);
```

<br />

#### Multi-Line Strings

Create Clean, Natural Line Breaks WITHOUT Using `\n`.

```js
console.log(`
  One
  Word
  Per
  Line
`);
```

---

### 🧬 Data Types

Data Types Define **What Kind of Value** You’re Working With and **What Operations** You Can Perform on It.

<br />

#### 7 Primitive Data Types

Think of Primitive Types as **Simple, Direct Values** (_NOT Built from Anything Else_).

- **`Number`** → Represents **ALL Numeric Values** (_Integers + Decimals_).

  ```js
  let age = 23;
  ```

- **`String`** → Represents **Textual Data** Made of Characters.

  ```js
  let secondName = "Tamer";
  ```

- **`Boolean`** → Represents **Logical States** (_`true` or `false`_).

  ```js
  let married = false;
  ```

- **`Undefined`** → a Variable that **Exists**, But has **NO Value Assigned Yet** (_JavaScript Sets this AUTOMATICALLY_).

  ```js
  let children;
  ```

- **`Null`** → an **INTENTIONAL Empty Value**.

  > **You Assign It to Show** → “This Should Have a Value… BUT NOT Right Now”.

- **`Symbol`** → a **Guaranteed-Unique Identifier**, Useful for Hidden Object Keys.

- **`BigInt`** → Represents **VERY Large Integers** Beyond the `Number` Limit.

<br />

#### Non-Primitive (_Reference_) Data Types

These Types Hold **Complex Structures**.

> They Store **References**, NOT the Value Itself.

- **`Object`** → a Flexible Structure of **Key-Value Pairs**, Great for Representing Real-World Entities.

- **`Array`** → an Ordered List of Values, Built on Top of Objects but Optimized for Sequence Operations.

- **`Function`** → a Callable Object that Wraps **Reusable Logic**.

<br />

#### Dynamic Typing

JavaScript Decides the **Type AUTOMATICALLY**, Based on **Whatever Value You Assign** (_NOT the Variable Name_).

```js
let x = 7;
// x Currently Holds a Number

x = "Hello World";
// NOW x Holds a String!
```

- You **DON'T** Specify Types Manually.

- A Variable Can **Change Its Type at ANY Time**, Because the **Type Belongs to the Value**, NOT the Variable.

<br />

#### `typeof` Operator

Use `typeof` to **Check the Type of ANY Value** at Runtime.

```js
typeof "hello"; // string
typeof 23; // number
typeof true; // boolean
```

<br />

#### Special Case: `typeof null`

```js
typeof null; // object
```

This is a **Long-Standing Bug** in JavaScript’s Design.

It Still Exists Today for [ **Backwards Compatibility**](<(https://medium.com/@mateusz.kirmuc/js-compatibility-6c59a8f21975)>) (_Changing It Would Break Existing Websites_).

---

### 🤫 Type Coercion

JavaScript **AUTOMATICALLY Converts Values** When an Operator Expects a Different Type.

EACH Operator Triggers Its **Own Conversion Rules**, which Can Lead to Interesting Results.

The `+` Operator has **Dual Behavior**:

- It **Adds Numbers**

- Or **Concatenates Strings**

<br />

#### String Trigger Rule

JavaScript Evaluates **Left to Right**, and the Moment a **String Enters the Expression**, the Entire Operation Shifts into **String Mode**.

```js
"1" + 0;
// "10"

1 + "2" + 3;
// "123" (1 + "2" = "12", then "12" + 3 = "123")

1 + 4 + "5";
// "55" (1 + 4 = 5, then 5 + "5" = "55")
```

A **Single String** (_Even an Empty One_) **Forces EVERYTHING Into a String**.

```js
const age = 25;
const ageString = age + "";
// "25" (Implicit Conversion to String)
```

<br />

#### Other Operators (`-`, `*`, `/`)

These Operators **ALWAYS Convert Values to Numbers**, Because Their Behavior is Strictly Arithmetic.

```js
"10" * 2;
// 20

"10" - 0;
// 10 (String → Number AUTOMATICALLY)
```

---

### 🗣️ Type Conversion

Developer **MANUALLY Changes a Value’s Type** Using Built-In Conversion Functions or Operators.

This Gives **Full Control**, Unlike Coercion Which Happens AUTOMATICALLY.

<br />

#### Convert to a Number

Use the **Unary Plus (`+`)** for Quick Conversion, or `Number(value)` for **Clearer Intent**:

```js
const y = "-1";
console.log(+y); // -1
```

<br />

#### Not a Number (`NaN`)

When a Value **Fails to Convert** into a Valid Number, JavaScript Produces `NaN`.

```js
console.log(Number("hello!"));
// NaN
```

It’s Still Considered a **Number**, But It’s **NOT Equal to ANYTHING →NOT Even Itself**.

```js
console.log(typeof NaN);
// number

console.log(NaN === NaN);
// false
```

<br />

#### `Number.parseInt()`

Extracts an **Integer** from a String or Number, and Gracefully Handles Mixed Content:

```js
Number.parseInt("16px");
// 16

Number.parseInt("  24  ");
// 24 (Trims Whitespace)

Number.parseInt("1.9em");
// 1 (Cuts Off After Integer Part)

Number.parseInt("xyz100");
// NaN (Fails if Starts with Letters)
```

**Supports Radix (_Base 2–36_)**:

```js
Number.parseInt("1010", 2); // 10
Number.parseInt("FF", 16); // 255
```

<br />

#### `Number.parseFloat()`

Reads a **Floating-Point Number** UNTIL Something Non-Numeric Appears:

```js
Number.parseFloat("2.5rem");
// 2.5

Number.parseFloat("3.14.15");
// 3.14 (Stops at Second Decimal)

Number.parseFloat("$12.34");
// NaN (Leading Symbol Breaks It)
```

<br />

#### Other Conversions

- **`String(value)`** → Converts ANY Value to **String**

- **`Boolean(value)`** → Converts to **Boolean** Based on Truthiness/Falsiness

---

### 🔧 Operators

Operators are **Tools** that Let You Process, Compare, or Transform Values.

They Take One or More Operands (_Variables or Raw Values_) and **Produce a New Result** Based on the Operation Performed.

> Operator Behavior Follows a **Priority System** → [**Operator Precedence**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_precedence)

<br />

#### Arithmetic Operators

Perform **Mathematical Calculations** on Numeric Values.

| Operator | Description            |
| :------: | ---------------------- |
|   `+`    | Addition               |
|   `-`    | Subtraction            |
|   `*`    | Multiplication         |
|   `**`   | Exponentiation (_a^b_) |
|   `/`    | Division               |
|   `%`    | Modulus (_Remainder_)  |
|   `++`   | Increment              |
|   `--`   | Decrement              |

<br />

#### Assignment Operators

Used to **Store** or **Update** a Value in a Variable.

Many of Them Provide a Shorter Syntax for Common Math Operations.

| Operator | Example   | Same As      |
| :------: | --------- | ------------ |
|   `=`    | `x = y`   | `x = y`      |
|   `+=`   | `x += y`  | `x = x + y`  |
|   `-=`   | `x -= y`  | `x = x - y`  |
|   `*=`   | `x *= y`  | `x = x * y`  |
|  `**=`   | `x **= y` | `x = x ** y` |
|   `/=`   | `x /= y`  | `x = x / y`  |
|   `%=`   | `x %= y`  | `x = x % y`  |

<br />

#### Comparison Operators

Compare **Two Values** and ALWAYS Return a **Boolean** (`true` or `false`).

Essential for Making Decisions Inside Conditions.

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 25px;">Operator</th>
        <th style="min-width: 225px;">Description</th>
        <th style="min-width: 100px;">Example</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>==</code></td>
        <td>Equal To (<i>Loose Check</i>)</td>
        <td><code>x == 5</code></td>
      </tr>
      <tr>
        <td><code>===</code></td>
        <td>Equal Value AND Equal Type</td>
        <td><code>x === 5</code></td>
      </tr>
      <tr>
        <td><code>!=</code></td>
        <td>NOT Equal (<i>Loose Check</i>)</td>
        <td><code>x != 5</code></td>
      </tr>
      <tr>
        <td><code>!==</code></td>
        <td>Strict NOT Equal</td>
        <td><code>x !== 5</code></td>
      </tr>
      <tr>
        <td><code>></code></td>
        <td>Greater Than</td>
        <td><code>x > 5</code></td>
      </tr>
      <tr>
        <td><code>>=</code></td>
        <td>Greater Than or Equal To</td>
        <td><code>x >= 5</code></td>
      </tr>
      <tr>
        <td><code><</code></td>
        <td>Less Than</td>
        <td><code>x < 5</code></td>
      </tr>
      <tr>
        <td><code><=</code></td>
        <td>Less Than or Equal To</td>
        <td><code>x <= 5</code></td>
      </tr>
    </tbody>
  </table>
</div>

> ALWAYS Prefer **Strict Checks** → `===` and `!==`.

---

### 🧮 Mathematical Operations & Utilities

JavaScript Gives You Two Powerful Toolsets for Working with Numbers:

- The **`Number` Constructor & Its Utilities** → For Validation and Type Handling

- The **`Math` Object** → For Calculations, Constants, Rounding, and Randomness

  > Together, They Cover EVERYTHING from **Basic Math** to **Advanced Numeric Utilities**.

<br />

#### Root Calculations

- **`Math.sqrt(x)`** → Returns the **Square Root** of `x`.

- **`Math.cbrt(x)`** → Returns the **Cube Root** of `x`.

- **`Math.pow(base, exponent)`** → Raises a `base` to a Given `exponent`.

  > Useful for Fractional Powers (_e.g., `Math.pow(x, 1/n)` for the `n-th` Root_).

<br />

#### Special Constants

- **`Math.PI`** → Value of **π** (_≈ 3.14159_)

- **`Math.E`** → Euler’s Number (_≈ 2.718_)

- **`Infinity` / `-Infinity`** → Values Beyond the **Largest** and **Smallest** Representable Finite Numbers

<br />

#### Value Comparisons

- **`Math.max(a, b, ...)`** → Returns the **Largest** Value

  ```js
  Math.max(4, -67, "777"); // 777
  ```

  > AUTOMATICALLY Coerces Strings → Numbers.

- **`Math.min(a, b, ...)`** → Returns the **Smallest** Value

  ```js
  Math.min(4, -67, "777"); // -67
  ```

<br />

#### Rounding Numbers

- **`Math.round(x)`** → Rounds `x` to the **Nearest Integer**.

  ```js
  Math.round(4.3); // 4
  Math.round(4.7); // 5

  Math.round(-4.5);
  // -4 (Rounds Toward +∞)
  ```

- **`.toFixed(digits)`** → Formats a Number Using **Fixed Decimal Places** (\*Returns a **String\***).

  ```js
  const pi = Math.PI;
  pi.toFixed(2); // "3.14"
  pi.toFixed(0); // "3"

  +pi.toFixed(3);
  // 3.142  (Convert Back to Number with +)

  // Number Literals Need ()
  (7.537).toFixed(2); // "7.54"
  ```

<br />

#### Random Numbers

- **`Math.random()`** → Returns a Random **Decimal** Between `0` (_Inclusive_) and `1` (_Exclusive_).

- Combine with **`Math.floor()`** to Produce a Random **Integer**:

  ```js
  Math.floor(Math.random() * 10); // 0 to 9
  ```

- Custom Function for a Random Integer in a **Range** (_**Inclusive** BOTH Ends_):

  ```js
  const getRandomInteger = (min, max) =>
    Math.floor(Math.random() * (max - min + 1)) + min;
  ```

  > Remove the `+ 1` if You Want the Upper Bound (`max`) to be **Exclusive**.

<br />

#### Number Validation

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 200px;">Method</th>
        <th style="min-width: 325px;">Purpose</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>Number.isInteger(value)</code></b></td>
        <td>Checks if Value is an <b>Integer</b></td>
      </tr>
      <tr>
        <td><b><code>Number.isNaN(value)</code></b></td>
        <td>Checks Specifically for <b><code>NaN</code></b></td>
      </tr>
      <tr>
        <td><b><code>Number.isFinite(value)</code></b></td>
        <td>Checks if Value is a <b>Finite Number</b><br />(<i>Rejects <code>NaN</code>, <code>Infinity</code>, <code>-Infinity</code></i>)</td>
      </tr>
    </tbody>
  </table>
</div>

> `typeof` Tells You the **Type**, BUT NOT Whether It’s Actually a **Valid Number** → `NaN` and `Infinity` BOTH Return `"number"`.

---

### 🔢 BigInt

**Dedicated Numeric Type** for Handling MASSIVE Integers **Far Beyond** JavaScript’s Safe Number Range.

You Create One by Adding an `n` Suffix or Using the `BigInt()` Constructor:

```js
const hugeNumber = 9007199254740991n;
const hugeFromString = BigInt("9007199254740991");
```

<br />

#### Key Limitations

- CAN'T Directly Mix BigInts with Regular Numbers → Convert First Using `BigInt()`:

  ```js
  10n + 5; // ❌ TypeError
  10n + BigInt(5); // ✅
  ```

- CAN'T Use ANY `Number.method()` OR `Math.method()` on BigInts → They’re **Completely Separate** Numeric Worlds:

  ```js
  Math.sqrt(16n);
  // ❌ TypeError

  16n.toFixed(2);
  // ❌ TypeError
  ```

---

### 🎭 Truthy & Falsy Values

JavaScript Evaluates EVERY Value as Either **Truthy** or **Falsy** When Used in a Boolean Context (_Logical Operators, Conditions, Loops, etc._).

<br />

#### The Six Falsy Values

These are the ONLY Values that Behave as **Falsy**:

- **`false`**

- **`0`**

- **`""`** (_Empty String_)

- **`undefined`**

- **`null`**

- **`NaN`**

  > Empty Arrays (`[]`) and Empty Objects (`{}`) **ARE Truthy**.
  >
  > (`Boolean([])` → `true`, `Boolean({})` → `true`).

---

### 🧠 Logical Operators & Short Circuiting

Used to Evaluate Conditions, Combine Expressions, and Control Execution Flow Based on **Truthiness**.

<br />

#### AND Operator (`&&`)

Returns the **First Falsy** Value
(_OR the Last Value if EVERYTHING is Truthy_):

```js
console.log(2 && "Hello"); // "Hello"
console.log(0 && "Hello"); // 0 (Stops at First Falsy)
```

> **Best For** → Running Code ONLY If the Left Side is Truthy

<br />

#### OR Operator (`||`)

Returns the **First Truthy** Value
(_OR the Last Value if Everything is Falsy_):

```js
const guests = restaurant.numGuests || -1;
// If restaurant.numGuests is 0 → Returns -1 (UNWANTED Behavior)
```

> **Best For** → Setting **Default Values**

<br />

#### Nullish Coalescing Operator (`??`)

Works Like `||` BUT ONLY Treats **`null`** and **`undefined`** as “Empty”.

Preserves Valid Values Like `0` and `""`.

```js
const guests = restaurant.numGuests ?? -1;
// If numGuests = 0 → Keeps 0
```

<br />

#### NOT Operator (`!`)

Converts the Value to Boolean and **Flips** It.

```js
console.log(!true); // false
console.log(!0); // true
console.log(!!"text"); // true (Double NOT → Explicit Boolean)
```

---

### ⚖️ Conditional Expression (_Ternary Operator_)

A Compact Way to **Choose between Two Values** Directly Inside an Expression.

Perfect When You Want **Quick, Inline Decisions**.

```js
condition ? expressionIfTrue : expressionIfFalse;
```

> It is the ONLY JavaScript Operator that Takes **Three Operands**.

<br />

#### Basic Usage

```js
let age = 20;
let status = age >= 18 ? "Adult" : "Minor";
console.log(status); // Adult

let isMember = false;
let discount = isMember ? 0.2 : 0;
console.log(discount); // 0
```

<br />

#### Key Characteristics

- **It Produces a Value** → This Makes It Great for Assignments, Return Statements, or Inline Logic.

- **Best Used for Simple Choices** → When Your Condition and BOTH Outcomes are Easy to Read at a Glance.

---

### 🔀 Conditional Statements

They Shape How a Program Reacts to Different Situations by **Controlling What Executes Next**.

<br />

#### Expression vs. Statement

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 50px;">Term</th>
        <th style="min-width: 375px;">Definition</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Expression</b></td>
        <td>ANY Piece of Code that <b>Produces a Value</b> → It Evaluates to Something You Can Use.</td>
      </tr>
      <tr>
        <td><b>Statement</b></td>
        <td>Performs an <b>Action</b> → it Influences Program Flow BUT <b>DOESN'T</b> Produce a Standalone Value.</td>
      </tr>
    </tbody>
  </table>
</div>

> Think of a Statement as the Full Sentence, and Expressions as the Words that Give It Meaning.

<br />

#### `if` / `else if` / `else` Statements

Used to Run Different Code Paths Depending on the Conditions Provided.

```js
if (condition1) {
  // Code to Execute if condition1 is true
} else if (condition2) {
  // Code to Execute if condition1 is false AND condition2 is true
} else {
  // Code to Execute if BOTH condition1 and condition2 are false
}
```

> Prefer Separate `if` Blocks When Conditions are INDEPENDENT → It Often Reads More Clearly.

<br />

#### Use `if...else` When

- You Have **Multiple Conditions or Complex Boolean Logic** (_e.g., `&&` / `||` Combinations_).

- You Need to **Run Different Code Blocks** Depending on Ranges or Multiple Possible Outcomes.

- The Logic Involves **Multiple Statements or Side Effects** (_e.g., Modifying Variables, Calling Functions_).

- **Readability and Explicitness Matter** → Nested Ternary Operators Would Become Messy.

  > Keep `if...else` for Situations Where Clarity and Control Flow are More Important than Brevity.

<br />

#### `switch` Statement

Checks an Expression Against **Multiple Cases** and Executes the Matching Code Block.

```js
switch (expression) {
  case value1:
    // Executes if expression === value1
    break;
  case value2:
  case value3:
    // Executes if expression === value2 OR value3
    break;
  // ... More Cases
  default: // Always Good Practice
  // Executes if NO Case Matches
}
```

> `switch` Uses **Strict Comparison** (`===`) AUTOMATICALLY (_NO Type Coercion_).

---

### 🌀 Basic Loops

Loops Allow You to **REPEATEDLY Execute a Code Block** Based on a Condition or a Set Number of Iterations.

They are Perfect for **Iterating Lists**, Performing **Repetitive Calculations**, or Handling **Unknown-Length Data**.

<br />

#### `for` Loop

Ideal When You Know **EXACTLY How Many Times** You Want to Run a Code Block.

```js
for (initialization; condition; increment / decrement) {
  // Code Executed in EACH Iteration
}
```

**Multiple Variables & Steps** → You Can Declare/Initialize Multiple Variables and Update Them Using the **Comma Operator `,`**:

```js
for (let i = 0, j = 10; i < 10; i++, j--) {
  console.log(`i: ${i}, j: ${j}`);
}
```

<br />

#### `while` Loop

Best When You **DON’T Know in Advance How Many Times** the Loop Will Run.

```js
while (condition) {
  // Code Block Executed
}
```

> Will Run **INDEFINITELY** UNTIL the Condition Becomes `false`.

<br />

#### `do...while` Loop

Executes the Code **At Least Once**, then Repeats While the Condition is True.

```js
do {
  // Code Executed At Least Once
} while (condition);
```

> Useful for **User Input Validation**, Menu Systems, or Retry Logic.

<br />

#### Loop Controls

| Keyword        | Behavior                                                |
| -------------- | ------------------------------------------------------- |
| **`break`**    | IMMEDIATELY Exits the Loop.                             |
| **`continue`** | Skips the **CURRENT Iteration**, Moves to the Next One. |

```js
for (let i = 1; i <= 5; i++) {
  if (i === 3) continue; // Skips 3
  console.log(i);
}
```

> BOTH `break` and `continue` Affect ONLY the **INNERMOST Loop** They are Placed In.

---

### ⚒️ Functions

Functions Allow You to **Reuse a Block of Code** Multiple Times WITHOUT Rewriting It, Keeping Your Code **DRY** (**\*D**on’t **R**epeat **Y**ourself\*).

> Ideally, EACH Function Should Do **ONLY One Thing**.
>
> Name Functions Descriptively (_Reflecting Their Purpose_).

<br />

#### Function Declaration

<img src="https://i.postimg.cc/G90sMkfs/Picsart-25-05-21-16-09-05-158.png" style="max-width: 100%; display: block; margin-block-end: 15px;" alt="Function Declaration Anatomy">

- **`return expression`** → IMMEDIATELY **Exits the Function** and Returns a Result.

  > Return the **Same Type** of Data Consistently.

- **`return`** → Exits the Function **WITHOUT Returning a Value** (_Useful for Guard Clauses_).

<br />

#### Function Expression

Assign a Function to a Variable, Enabling Dynamic Behavior.

```js
const variableName = function(parameter1, parameter2, ...) {
  // Function Body
  return value; // Optional
};
```

<br />

#### Arrow Function

Compact Form of Function Expression, Perfect for **Short Tasks** and **Callbacks**.

```js
const variableName = (parameter1, parameter2, ...) => {
  // Function Body
  return value; // Optional
};
```

- **Single Parameter?** → Parentheses `()` Can be Omitted.

- **Single Statement?** → Curly Braces `{}` and `return` Can be Omitted:

  ```js
  const toFahrenheit = (c) => c * 1.8 + 32;
  ```

  > Arrow Functions **DON'T Have Their Own `arguments` Object**.
  >
  > Use Arrow Functions ONLY When They **Improve Readability**.

---

### 📥 Parameters & Arguments

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 50px;">Term</th>
        <th style="min-width: 275px;">Definition</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Parameter</b></td>
        <td>Placeholder Defined in the Function<br />(<i>Essentially a Local Variable</i>).</td>
      </tr>
      <tr>
        <td><b>Argument</b></td>
        <td><b>Actual Value</b> You Pass When Calling the Function.</td>
      </tr>
    </tbody>
  </table>
</div>

> Try Not to Use More than **Three Parameters** to Keep Your Function Calls Clean and Easy to Read.

<br />

#### Default Function Parameters

A Parameter Can Have a **Fallback Value**, Used When NO Argument is Provided (_or When `undefined` is Passed_).

```js
const greet = function (name = "Guest", message = "Welcome!") {
  console.log(`${message}, ${name}!`);
};

greet(); // "Welcome!, Guest!"
greet("Alex"); // "Welcome!, Alex!"
greet("Alex", "Hello"); // "Hello, Alex!"
greet(undefined, "Hi"); // "Hi, Guest!"
```

- Defaults Are Set Using **`parameter = value`**.

- Defaults Can Depend on **Earlier Parameters**.

- Defaults ONLY Apply When Arguments Are **Missing** or Explicitly **`undefined`**.

  > Default Parameters Make Functions More Flexible and Reduce Extra Condition Checks.

<br />

#### Passing Primitive vs. Reference Types

<img src="https://i.postimg.cc/4yWmKHrS/Picsart-25-06-09-22-32-18-280.png" style="display: block; max-width: 100%;" alt="Stack vs. Heap & Pass-by-Value">

- **Primitive Types** → Passed as **Copies**, Changes DON’T Affect the Original Value.

- **Reference Types** → Passed as **References**, So Mutating Them **Changes the Original Object**.

  > JavaScript Uses **Pass-by-Value**, but When the Value _Is a Reference_, You Effectively Modify What It Points To.

---

### 🛠️ Advanced Function Concepts

JavaScript Treats Functions as **Regular Values**, Which Means They Can be Used ANYWHERE Other Data Types Can be Used.

Functions Can Be:

- Stored in Variables.

- Passed as Arguments (_Callbacks_).

- Returned from Other Functions.

- Assigned Properties, Since They’re Just **Objects with Executable Behavior**.

  > In JavaScript, a Function is Essentially an **Object that You Can Call**.

<br />

#### Higher-Order Functions

A Function that **Receives Another Function**, **Returns Another Function**, or **Does BOTH**.

```js
// Callback Function
const double = (n) => n * 2;

// Higher-Order Function
const process = (value, fn) => fn(value);

console.log(process(5, double)); // 10
```

<br />

#### Why Use Callbacks?

- Promote **Modularity** → Lets You Break Big Logic into Smaller, Reusable Pieces.

- Improve **Readability** → Functions Describe What Happens, NOT How.

- Create **Abstractions** → You DON’T Need to Know the Internal Details of the Callback.

  > You Focus on “What to Do” While the Higher-Order Function Handles “When and How”.

<br />

### IIFE

**I**mmediately **I**nvoked **F**unction **E**xpression → a Function that Executes **Exactly ONCE**, Right After It’s Created.

```js
// Regular IIFE
(function () {
  console.log("This will NEVER Run Again!");
})();

// Arrow IIFE
(() => console.log("This will ALSO Never Run Again!"))();
```

**Why Use an IIFE?**

They Give You a **One-Time Execution Sandbox**:

- Create a **Private Scope** → NOTHING Inside Leaks Into the Global Environment.

- Provide **Data Privacy** → Internal Variables Stay Hidden and Unreachable.

- Prevent **Naming Conflicts** → EVERYTHING Lives Inside Its Own Isolation Bubble.

- Add **Encapsulation** → Helpful for Grouping Related Setup Logic.

- Run **One-Shot Logic** Cleanly → Executes IMMEDIATELY, Leaves NO Trace.

<br />

### Closures

A Closure Happens When a Function **Remembers** the Variables From the Environment Where It was Created.

**Even After that Environment has Finished Executing**.

It Works Because JavaScript Stores the Function **with its Surrounding Variables**.

> Almost Like the Function Carries a “Backpack” of Data From Its Birthplace.

```js
function secureBooking() {
  let passengerCount = 0;

  return () => {
    passengerCount++;
    console.log(
      `${passengerCount} Passenger${passengerCount === 1 ? "" : "s"}`
    );
  };
}

const booker = secureBooking();

booker(); // 1 Passenger
booker(); // 2 Passengers
booker(); // 3 Passengers
```

> You NEVER Create Closures Manually → JavaScript Handles them **AUTOMATICALLY** Whenever an Inner Function Uses Outer Variables.

---

### 🔭 Scope & The Scope Chain

A Clean Way to Understand **How JavaScript Decides Which Variables Are Reachable** at ANY Given Line of Code.

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px;">Term</th>
        <th style="min-width: 300px;">Definition</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Scoping</b></td>
        <td>How JavaScript <b>Structures</b> and <b>Manages Access</b> to Variables Throughout Your Code.</td>
      </tr>
      <tr>
        <td><b>Lexical Scoping</b></td>
        <td>Scope is Determined by <b>Where Code is Written</b>, NOT by How or When It Runs.</td>
      </tr>
      <tr>
        <td><b>Scope</b></td>
        <td>The "Local Universe" Where a Variable Lives and is Known.</td>
      </tr>
      <tr>
        <td><b>Scope of a Variable</b></td>
        <td>The EXACT Region Where that Variable Can be Used WITHOUT Errors.</td>
      </tr>
    </tbody>
  </table>
</div>

> The Scope Chain NEVER Cares About Which Function Ran First → ONLY About Where Code Sits in the File.

<br />

#### 3 Types of Scope

<img src="https://i.postimg.cc/gJbXRpRJ/Picsart-25-11-18-17-38-43-068.jpg" style="display: block; max-width: 100%;" alt="Global Scope, Function Scope & Block Scope" />

<br />

#### The Scope Chain

<img src="https://i.postimg.cc/xTpPmkdH/Picsart-25-11-18-17-48-24-144.jpg" style="display: block; max-width: 100%;" alt="The Scope Chain" />

<br />

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 200px;">Concept</th>
        <th style="min-width: 300px;">Definition</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Variable Lookup</b></td>
        <td>If a Variable <b>ISN'T</b> Found Locally, JavaScript Climbs Through Its Parent Scopes UNTIL It Finds It.</td>
      </tr>
      <tr>
        <td><b>Scope Chain is One-Way</b></td>
        <td>Outer Scopes <b>ARE</b> Visible to Inner Ones, <b>BUT</b> Inner Scopes Stay Private.</td>
      </tr>
      <tr>
        <td><b>Scope Chain in a Scope</b></td>
        <td>A Stack of <b>ALL</b> Parent Variable Environments that a Scope Can "See".</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### Scope Chain vs. Call Stack

<img src="https://i.postimg.cc/x83my3bW/Picsart-25-11-18-17-59-54-417.png" style="display: block; max-width: 100%;" alt="Scope Chain vs. Call Stack" />

---

### 📡 Hoisting

JavaScript Lets Certain Variables and Functions be **Reachable EARLIER** than Where they Appear in the Code.

It’s like JavaScript **Prepares Your Variables and Functions Ahead of Time**, so the Engine Already “Knows About Them” Before Execution Starts → **BUT NOT ALL of Them are Usable Right Away**.

<br />

#### How It Works?

1. **Before Running the Code** → JavaScript Does a Full Pass Collecting ALL Declarations.

2. **For EACH Declaration** → It Adds an Entry Inside the Current **Variable Environment** (_the Internal Storage for that Scope_).

3. **What Gets Assigned** → Depends on the Declaration Type (_`var`, `let`, `const`, or a Function_).

<br />

#### Hoisting Behavior

<div style="overflow-x: auto; max-width: 100%;">
<table style="margin-block-end: 20px; text-align: center; max-width: 100%;">
  <tr>
    <th style="min-width: 200px;">Declaration Type</th>
    <th style="min-width: 175px;">Hoisted?</th>
    <th style="min-width: 200px;">Initial Value</th>
    <th style="min-width: 100px;">Scope</th>
  </tr>
  <tr>
    <td style="text-align: left;"><b><code>var</code> Variables</b></td>
    <td>✅ YES</td>
    <td><code>undefined</code></td>
    <td>Function</td>
  </tr>
  <tr>
    <td style="text-align: left;"><b><code>let</code> / <code>const</code> Variables</b></td>
    <td>⚠️<br />Hoisted Internally, But NOT Useable</td>
    <td>NO Initial Value<br /><code>RefrenceError</code><br />(<i>TDZ</i>)</td>
    <td>Block</td>
  </tr>
  <tr>
    <td style="text-align: left;"><b>Function Declarations</b></td>
    <td >✅ YES</td>
    <td>Actual Function</td>
    <td>Block</td>
  </tr>
  <tr>
    <td style="text-align: left;"><b>Function Expressions<br />and Arrow Functions</b></td>
    <td colspan="3">Depends if Using <code>var</code> or <code>let</code>/<code>const</code><br />¯\_(ツ)_/¯</td>
  </tr>
</table>
</div>

> `let` and `const` _ARE_ Hoisted, BUT they Remain “Uninitialized,” Which Means You **CAN’T Touch Them** UNTIL the Actual Line Where They're Declared.

<br />

#### Temporal Dead Zone (_TDZ_)

A TDZ is the **Gap Between Entering a Scope and Reaching the Variable’s Declaration**.

<img src="https://i.postimg.cc/1trCfMLv/Picsart-25-11-19-00-13-54-474.jpg" style="display: block; max-width: 100%;" alt="Temporal Dead Zone, var and let/const" />

Inside this Gap, the Variable **EXISTS**, But JavaScript Refuses to Let You Access It → Leading to a `ReferenceError`.

- Variable is **Known** (_Hoisted_).

- Variable is **NOT Ready** (_Uninitialized_).

- ANY Access → 🚫 Error.

<br />

#### Why TDZ Even Exists?

- It **Exposes Mistakes IMMEDIATELY** Instead of Silently Giving `undefined` like `var`.

- It ENSURES `const` Actually Behaves like a TRUE Constant → You **MUST** Assign it at the Declaration Line.

---

### 🛸 Objects

Objects Let You Store **Unordered Data** as **`key: value` Pairs**, Making Them Perfect for Representing Real-World Entities.

```js
const person = {
  firstName: "Mohamed",
  ["last" + "Name"]: "Abdelghani",
  birthYear: 2002,
};
```

EACH **Key** is ALWAYS a **String** Behind the Scenes, and EVERY Key Points to a **Value** → Which Can be **ANY Expression** (_Numbers, Strings, Functions, Other Objects…_).

<br />

#### Accessing Properties & Methods

Two Main Ways to Read Data from an Object:

- **Dot Notation** (_Member Access_) → Clean, Simple, and Ideal When Property Names Follow Normal Identifier Rules.

  ```js
  person.firstName; // "Mohamed"
  person.summary(); // Calls Method
  ```

- **Bracket Notation** (_Computed Access_) → Required When Keys have Special Characters, Spaces, or Need to be Built Dynamically at Runtime.

  ```js
  const key = "Name";
  person["first" + key]; // "Mohamed"
  person["last" + key]; // "Abdelghani"
  ```

  > Accessing a Missing Property ALWAYS Returns `undefined`.

<br />

#### Modifying Objects

**Objects are Flexible** → You Can Add, Change, or Remove Properties ANYTIME by Simply Assigning or Deleting Keys.

- **Adding Properties** → Just Assign a Value to a New Key:

  ```js
  const myObject = { name: "Tamer" };

  // Dot Notation
  myObject.age = 44;

  // Bracket Notation
  const newProperty = "city";
  myObject[newProperty] = "Cairo";
  ```

- **OVERRIDING Existing Properties** → Reassign the Property with a New Value:

  ```js
  const myObject = { name: "Ghada", age: 25 };

  myObject.age = 52;
  ```

- **Deleting Properties** → Use the `delete` Operator:

  ```js
  const myObject = { name: "Mohamed", occupation: "Engineer" };

  delete myObject.occupation;
  ```

<br />

#### Defining Methods

A Method is Simply a Function Stored Inside an Object → Letting the Object **Do Things**.

```js
const person = {
  firstName: "Sara",
  birthYear: 2000,

  // ES6 Method
  getAge() {
    return 2025 - this.birthYear;
  },
};

person.getAge(); // 25
```

<br />

#### Functions vs. Methods

| Term         | Definition                                                                 |
| ------------ | -------------------------------------------------------------------------- |
| **Function** | Stands Alone.                                                              |
| **Method**   | Lives Inside an Object and Can Use `this` to Access the Object’s Own Data. |

<br />

#### JSON Serialization

JSON is a Lightweight, Text-Based Format for Storing and Exchanging Data.

- **`JSON.parse()`** → Converts a JSON String **Into** a JavaScript Value.

- **`JSON.stringify()`** → Converts a JavaScript Value **Into** a JSON String.

---

### ❓ Optional Chaining (`?.`)

Lets You Safely Access **Properties**, **Methods**, or **Array Elements** WITHOUT Crashing if Something in the Chain is `null` or `undefined`.

If ANY Step is Missing → JavaScript Simply Returns `undefined` and Moves on (_NO more “Cannot Read Property of Undefined” Errors_).

> Commonly Used Together with **`??`** to Provide a Default Value.

<br />

#### with Properties

```js
const user = {
  profile: {
    firstName: "Ali",
  },
};

// WITHOUT Optional Chaining
const city1 = user.profile && user.profile.address;
// → undefined

// WITH Optional Chaining
const city2 = user.profile?.address ?? "NO Address";
console.log(city2); // "NO Address"
```

<br />

#### with Methods

```js
const user = {
  greet() {
    return "Hello!";
  },
};

console.log(user.greet?.() ?? "Method NOT Found");
// Calls greet() if it Exists → Otherwise Uses Fallback
```

<br />

#### with Arrays

```js
const scores = [10, 20, 30];

console.log(scores?.[1]); // 20
console.log(scores?.[5] ?? "NO Value");
```

---

### 👉🏻 `this` Keyword

Gives Functions a Way to Know **“Who They Belong To”** at the Moment They are Called.

Instead of Hard-Coding Object Names, `this` Adjusts Based on **HOW** the Function is Invoked.

<br />

#### Why Use `this`?

- Removes Hardcoded Object References.

- Helps Reuse the Same Function Across Multiple Objects.

- Makes Methods Cleaner and More Maintainable.

<br />

#### How `this` is Determined?

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px;">Context</th>
        <th style="min-width: 375px;"><code>this</code> Refers To</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Object Method</b></td>
        <td>The Object That <b>Called</b> the Method</td>
      </tr>
      <tr>
        <td><b>Event Listener</b></td>
        <td>The DOM Element That Fired the Event</td>
      </tr>
      <tr>
        <td><b>Simple Function Call</b></td>
        <td><code>undefined</code> (<i>Strict Mode</i>) / <code>window</code> (<i>Non-Strict</i>)</td>
      </tr>
      <tr>
        <td><b>Arrow Function</b></td>
        <td>Inherits from <b>Parent Scope</b></td>
      </tr>
    </tbody>
  </table>
</div>

> `this` is Decided at **Call Time**, NOT at the Place Where the Function Was Written.

<br />

#### Arrow Functions Lexical `this`

Arrow Functions DO NOT Create their Own `this`.

They **Capture** the `this` from their Surrounding Scope → Whatever `this` was **Outside**, Stays the Same **Inside**.

```js
const user = {
  name: "Sara",
  show() {
    console.log(this.name); // "Sara"

    // setTimeout Runs Later, BUT Arrow Function Keeps "this"
    setTimeout(() => {
      console.log(this.name); // Still "Sara"
    }, 500);
  },

  wrong: () => {
    console.log(this.name);
    // Arrow function Defined Globally → "this" is Global (NOT User)
  },
};

user.show();
user.wrong();
```

<br />

#### `call()` & `apply()` Methods

Let You **Manually Choose** What `this` Should Point to → and Run the Function **Right Away**.

```js
function.call(thisArg, arg1, arg2, ...);
function.apply(thisArg, [arg1, arg2, ...]);
```

| Method        | How Arguments are Passed             |
| ------------- | ------------------------------------ |
| **`call()`**  | Pass Arguments **One by One**        |
| **`apply()`** | Pass Arguments as **a Single Array** |

```js
const person1 = { firstName: "John", lastName: "Doe" };
const person2 = { firstName: "Jane", lastName: "Smith" };

function greet(city, country) {
  console.log(
    `Hello, My Name is ${this.firstName} ${this.lastName} and I Live in ${city}, ${country}.`
  );
}

greet.call(person1, "New York", "USA");
greet.apply(person2, ["London", "UK"]);
```

> Modern JavaScript Rarely Needs `apply()` Since You Can Do:
>
> `greet.call(thisArg, ...argsArray)` → Same Result, Cleaner Syntax.

<br />

#### `bind()` Method

Creates a **New Function** Where `this` is _Locked in PERMANENTLY_.

It DOESN’T Run the Function Immediately → It Just PREPARES It.

```js
const boundFn = originalFn.bind(thisArg, arg1, arg2, ...);
```

**Binding `this`**

```js
const user = {
  name: "Rana",
};

function sayHello() {
  console.log(`Hello, ${this.name}`);
}

const helloUser = sayHello.bind(user);
helloUser(); // "Hello, Rana"
```

**Binding `this` + Pre-Setting Arguments**

```js
function multiply(a, b) {
  return a * b;
}

const double = multiply.bind(null, 2);
console.log(double(8)); // 16
```

---

### 🗺️ Maps

Allows Storing Data in **`{key => value}`** Pairs (_Similar to Objects_), BUT **Faster** and Keys Can be of **ANY Type** (_NOT Just Strings_).

<br />

#### Declaring / Initializing a Map

```js
// Declaring
const restaurant = new Map();

// Declaring + Initializing
const restaurant = new Map([
  ["Name", "El Sharkawy"],
  [true, "Order Delivered!"],
  [false, "Order on Its Way!"],
]);
```

<br />

#### Properties & Methods

- **`.size`** → Total Number of Entries.

- **`.delete(key)`** → Removes the Entry Matching `key`.

- **`.get(key)`** → Retrieves the Value Assigned to `key`.

- **`.set(key, value)`** → Adds or Updates a **`key => value`** Pair.

  ```js
  rest.set("Telephone", 24011291);
  ```

  - **Returns the Map Itself**, so You Can Chain Multiple `.set()` Calls:

    ```js
    rest.set(1, "16 Haram St.").set(2, "21 King Faisal St.");
    ```

  - **Keys ARE Unique** → Setting the Same Key Again **OVERRIDES** the Previous Value.

---

### 🧵 Strings

Is Zero or More Characters Written Inside Quotes or Backticks, Useful for Holding ANY Text-Based Data.

<br />

#### Accessing & Inspection

- Access Characters Using **`[index]`** (_0-Based_).

  ```js
  "Hi"[0]; // "H"
  ```

- **`.at(index)`** → Same as `[index]`, BUT Supports **Negative Indexing**.

  ```js
  "Hi".at(-1); // "i"
  ```

- **`.length`** → TOTAL Number of Characters (_Includes Spaces & Line Breaks_).

  ```js
  "Hey!".length; // 4
  ```

<br />

#### Modify & Replace

- **`.toLowerCase()` / `.toUpperCase()`** → Converts the Entire String to Lowercase / Uppercase.

  ```js
  "Hello".toUpperCase(); // "HELLO"
  ```

- **`.trim()`** → Removes Whitespace from **BOTH Ends**.

  ```js
  "  Hi  ".trim(); // "Hi"
  ```

- **`.replace(sub, newSub)`** → Replaces the **First Match** of `sub`.

  ```js
  "apple apple".replace("apple", "orange");
  // "orange apple"
  ```

  > Use **`.replaceAll()`** to Replace **EVERY Occurrence**.

<br />

#### Extracting & Splitting

- **`.split(separator)`** → Breaks the String into an Array Based on `separator`.

  ```js
  "Hello World".split(" ");
  // ["Hello", "World"]
  ```

  ```js
  "ABC".split("");
  // ["A", "B", "C"]
  ```

- **`.slice(startPos, endPos)`** → Extracts Characters from `startPos` (_Inclusive_) → `endPos` (_Exclusive_).

  ```js
  "Hello".slice(1, 4); // "ell"
  "Hello".slice(2); // "llo"
  ```

<br />

#### Checking & Searching

- **`.includes(substring)`** → Checks Whether the String **Contains** the Given `substring`.

  ```js
  "Hello".includes("lo"); // true
  ```

- **`.startsWith(sub)`** / **`.endsWith(sub)`** → Checks Whether the String **Begins** / **Finishes** with `sub`.

  ```js
  "Hello".startsWith("He"); // true
  "Hello".endsWith("lo"); // true
  ```

- **`.indexOf(sub)`** / **`.lastIndexOf(sub)`** → Returns the **Position** of the First / Last Match.

  ```js
  "banana".indexOf("a"); // 1
  "banana".lastIndexOf("a"); // 5
  ```

<br />

#### Padding & Formatting

**`.padStart(n, padStr)`** / **`.padEnd(n, padStr)`** → Adds `padStr` to the **Start** / **End** UNTIL the String Reaches Length `n`.

```js
"5".padStart(3, "0"); // "005"
"5".padEnd(3, "*"); // "5**"
```

**Defaults to Whitespace** When `padStr` is Omitted.

> Commonly Used for Formatting **Phone Numbers**, **IDs**, **Dates**, and **Receipt Output**.

<br />

#### Method Chaining

String Methods ALWAYS Return **New Strings**, Meaning the Original String Stays **UNCHANGED**.

```js
const result = "  HELLO,WORLD  ".trim().toLowerCase().split(",");
```

---

### 🗃️ Arrays

Useful for Grouping Related Structured Data **Where Order Matters** into a Single Variable.

```js
const friends = ["Abdellatif", "Eslam", "Khaled"];
```

<br />

#### Mutability

Arrays are **Mutable** Because They're **Reference Types**.

```js
friends[1] = "Kennany"; // Allowed ✅
```

The Variable Holds a **Reference (_Address_)** to the Array in the Heap → **NOT** the Array Itself.

```js
friends = ["Mahmoud", "Marwan", "Emad"];
// ❌ Error (New Reference)
```

You CAN Change the Contents of a `const` Array,
BUT You CANNOT Reassign It to a **New** Array.

<br />

#### Non-Homogeneous (_Heterogeneous_)

JavaScript Allows Arrays Containing **Different Data Types**:

```js
const Mohamed = ["Abdelghani", 22, true];
```

<br />

#### Callback-Supported Methods

Many Array Methods Use a **Callback Function**.
Their Callback Follows this Signature:

```js
(element, index, array) => { ... }
```

This Signature Applies to Methods Like `some()`, `find()`, `map()`, `filter()`, `forEach()`, etc.

<br />

#### Accessing & Inspection

- **`.length`** → Returns How Many Items are Inside the Array.

- **`[index]`** → Access Elements by Their **0-Based Index**:

  ```js
  console.log(friends[0]); // "Abdellatif"
  ```

- **`.at(index)`** → Same as `[index]` BUT Supports **Negative Indexing**:

  ```js
  console.log(friends.at(-1)); // "Khaled"
  ```

<br />

#### Position-Finding

- **`.indexOf(value)`** → Finds the Index of a **Primitive Value**:

  ```js
  ["a", "b"].indexOf("b"); // 1
  ```

  > Returns `-1` if NOT Found.

- **`.findIndex(callback)`** → Finds the Index Using a **Condition** (_Good for Objects & Complex Checks_).

  ```js
  const idx = users.findIndex((u) => u.name === "Alice");
  ```

  > Returns `-1` if NO Match.

<br />

#### Value-Based Existence-Checking

**`.includes(value)`** → Checks if a **Primitive Value** Exists (_Returns `true` / `false`_).

```js
[1, 2, 3].includes(2); // true
```

> Best for Simple Types like **Numbers** or **Strings**.

<br />

#### Condition-Based Existence-Checking

- **`.some(callback)`** → Returns `true` if **AT LEAST ONE** Item Matches the Condition.

  ```js
  [1, 2, 3].some((n) => n > 2); // true
  ```

  > Stops Early Once It Finds a Match.

- **`.every(callback)`** → Returns `true` **ONLY IF ALL** Items Match the Condition.

  ```js
  [1, 2, 3].every((n) => n < 5); // true
  ```

  > Stops Early on First Failure.

---

### ❄️ Non-Mutating Array Methods

These Methods **DON'T Modify** the Original Array.

Instead, they **Return a New Value** or **New Array**, Making them Safe to Use WITHOUT Side Effects.

<br />

#### Return an Array Element

**`.find(callback)`**

Finds the **FIRST Element** that Matches a Condition.

Returns `undefined` if NOTHING Matches.

```js
const user = users.find((u) => u.age > 18);
```

> Great for Searching **Objects** or Using **Custom Conditions**

<br />

#### Return a New String

**`.join(connector)`**

Combines ALL Array Items into **One String**, Separated by `connector`.

```js
const names = ["Ali", "Sara", "Nour"];

names.join(" - ");
// "Ali - Sara - Nour"
```

Defaults to a **Comma** (`,`) if `connector` is NOT Provided.

```js
names.join();
// "Ali,Sara,Nour"
```

<br />

#### Return a New Array

**`Array.from(arrayLike, mapFn)`**

Creates a **New Array** from ANY **Array-Like** or **Iterable** Object, with an OPTIONAL Mapping Function.

```js
// Create Array of 7 Zeros
const zeros = Array.from({ length: 7 }, () => 0);

// Create Sequence 1 → 7
const sequence = Array.from({ length: 7 }, (_, i) => i + 1);
```

- **Converts Array-Like Structures**

  ```js
  // NodeList → Real Array
  const buttons = Array.from(document.querySelectorAll("button"));
  ```

- **Built-In Mapping**

  ```js
  const values = Array.from(
    document.querySelectorAll(".movement__value"),
    (el) => Number(el.textContent.slice(0, -1))
  );
  ```

  > More Efficient than Using `.map()` Separately.

<br />

**`.slice(startPos, endPos)`**

Extracts and Returns a **New Sub-Array** from `startPos` (_Inclusive_) to `endPos` (_Exclusive_).

```js
const fruits = ["Apple", "Banana", "Orange", "Grapes", "Strawberry"];

fruits.slice(1, 3);
// ["Banana", "Orange"]

fruits.slice(-2);
// ["Grapes", "Strawberry"]
```

- Calling `.slice()` with **NO Arguments** Returns a **Shallow Copy** of the Entire Array.

  ```js
  const fruitsCopy = fruits.slice();
  ```

  > Works ONLY with Arrays (_Often Faster than Using the Spread Operator `[...]`_).

<br />

**`flat(depth)`**

Returns a New Array with Nested Arrays **Flattened**.

```js
const arr = [[1, 2], [3], 4];
arr.flat();
// [1, 2, 3, 4]

const deep = [[1, [2, 3]], [4], [5, [6]]];
deep.flat(Infinity);
// [1, 2, 3, 4, 5, 6]
```

- `depth` (_OPTIONAL_) → How Deep Flattening Goes (_Defaults to **`1`**_).

---

### 📊 Data Transformation Methods

Modern, Declarative Tools for Transforming Arrays.

They **ALWAYS Return a New Value** (_Array or Single Result_) and **NEVER Modify** the Original Array.

> These Methods Loop Internally → NO `break` / `continue` Allowed.

<br />

#### `.map(callback)`

Applies the Callback Function to **EVERY** Element and Returns a **New Array** of the Results.

```js
const units = [1, 2, 3];
const tens = units.map((num) => num * 10); // [10, 20, 30]
```

**Related Method**

> **`flatMap(callback)`** → Runs `map()` then `flat()` in ONE Step (_More Efficient_).
>
> BUT It ONLY Flattens **1 Level Deep**.

<br />

#### `.filter(callback)`

Returns a **New Array** Containing ONLY the Elements that Passed the Condition.

```js
const pets = [1, 2, 3, 4, 5];
const adultPets = pets.filter((age) => age >= 3); // [3, 4, 5]
```

<br />

#### `.reduce(callback, initialValue)`

Combines ALL Elements into **ONE Single Value** Using an Accumulator.

```js
const numbers = [1, 2, 3, 4];

// Sum
const sum = numbers.reduce((acc, num) => acc + num, 0); // 10

// Max
const max = numbers.reduce((acc, num) => (acc > num ? acc : num), -Infinity); // 4

// Count Frequency
const fruits = ["apple", "banana", "apple", "orange", "banana", "apple"];

const count = fruits.reduce((acc, fruit) => {
  acc[fruit] = (acc[fruit] || 0) + 1;
  return acc;
}, {});
// { apple: 3, banana: 2, orange: 1 }
```

> **Syntax Reminder**
>
> `.reduce( (accumulator, currentElement, index, array) => { … }, initialValue )`

---

### 🔥 Mutating Array Methods

These Directly Modify the Original Array Instance on Which they are Called.

> **Use with Caution** → Try Avoiding Data Mutations as Much as Possible!

<br />

#### Adding Elements

- **`.unshift(item1, item2, ...)`** → Adds Item(s) to the **Beginning** of the Array.

- **`.push(item1, item2, ...)`** → Adds Item(s) to the **End** of the Array.

  > Returns the New Array's `length`.

<br />

#### Removing Elements

- **`.shift()`** → Removes the **First** Item.

- **`.pop()`** → Removes the **Last** Item.

  > Returns the Removed Item.

<br />

#### Advanced Modifications

**`.splice(startIndex, deleteCount, item1, item2, ...)`** → Removes, Replaces, or Inserts Items at ANY Position.

```js
let items = ["A", "B", "C", "D"];

// Delete Items
items.splice(2, 1); // Removes 'C'
console.log(items); // ['A', 'B', 'D']

// Replace Items
items.splice(1, 1, "X"); // Replace 'B' with 'X'
console.log(items); // ['A', 'X', 'D']

// Insert Items (deleteCount = 0)
items.splice(2, 0, "Y", "Z");
console.log(items); // ['A', 'X', 'Y', 'Z', 'D']
```

> Omitting `deleteCount` → Deletes **ALL Elements** from `startIndex` to the End.
>
> Can't Chain `.splice()` because it Returns ONLY the Removed Items.

<br />

#### Reordering Elements

- **`.reverse()`** → Reverses Array Elements **IN PLACE**.

  ```js
  const numbers = [7, 1, 2];
  numbers.reverse(); // [2, 1, 7]
  ```

- **`.sort()`** → Sorts Strings Alphabetically in **Ascending** Order by Default.

  ```js
  const names = ["Zoe", "Adam", "Mona"];
  names.sort(); // ['Adam', 'Mona', 'Zoe']
  ```

<br />

#### Custom Sorting with `sort(compareFn)`

Used When You Want **Full Control** over the Sorting Logic.

- **Strings in Descending Order**

  ```js
  names.sort((a, b) => b.localeCompare(a));
  // ['Zoe', 'Mona', 'Adam']
  ```

- **Numbers in Ascending Order**

  ```js
  const numbers = [10, 5, 80];
  numbers.sort((a, b) => a - b); // [5, 10, 80]
  ```

- **Numbers in Descending Order**

  ```js
  numbers.sort((a, b) => b - a); // [80, 10, 5]
  ```

  > To Sort an Array **WITHOUT Mutating** the Original, Use **`.toSorted(compareFn)`** Instead.

---

### 👔 Sets

```js
new Set(iterable);
```

A Set is an **Iterable** Similar to an Array BUT with Two Major Differences:

- **ALL Items ARE Unique** → Duplicate Values are **AUTOMATICALLY Removed**.

- **NO Index Access** → Order DOESN’T Matter, and You Can’t Use Array-Like Indexing.

  > Most Common Iterable → **Arrays** (_Also Works with **Strings**_)

<br />

#### Extracting Unique Values

A Set is the Easiest Way to Get **Unique Entries** from Any List.

```js
const staff = ["Waiter", "Chef", "Waiter", "Manager", "Chef", "Waiter"];

const rolesSet = new Set(staff);

console.log(rolesSet);
// Set(3) {"Waiter", "Chef", "Manager"}
```

<br />

#### Properties & Methods

- **`.size`** → Number of **Unique Items** in the Set.

- **`.has(item)`** → Checks if the Set Contains `item` (_Blazing Fast Lookup → **O(1)** Time\*_).

- **`.add(item)`** → Inserts a New Value (_Quietly Ignores Duplicates_).

- **`.delete(item)`** → Removes a Specific Value

---

### 🏗️ Data Structures

Arrays, Sets, Objects, and Maps Each Serve **Different Purposes** in JavaScript.

<img src="https://i.postimg.cc/YSKNP5vj/Picsart-25-05-21-18-57-35-712.png" style="max-width: 100%; display: block;" alt="JavaScript Data Structures - Arrays vs. Sets vs. Objects vs. Maps" />

Understanding When to Use EACH One Helps You Build Cleaner, Faster Logic.

---

### 💥 Destructuring

A Quick, Declarative Way to **Extract Values** from **Iterables** (_Arrays, Strings, Maps, Sets_) Directly into Variables → WITHOUT Manually Accessing Indexes.

```js
const arr = [1, 2, 3];

// Traditional Approach
const first = arr[0];
const second = arr[1];

// Modern Equivalent
const [first, second] = arr;
console.log(first, second); // 1 2
```

<br />

#### Skipping Items

You Can IGNORE Unwanted Positions by Simply Leaving Empty Commas.

```js
const [one, , three] = arr;
console.log(one, three); // 1 3
```

<br />

#### Setting Default Values

Perfect When the Incoming Array Might be Missing Some Elements.

```js
const [x, y, z = -1] = [8, 9];
console.log(x, y, z); // 8 9 -1
```

<br />

#### Destructuring Nested Arrays

Useful for Pulling Values Out of Deeply Nested Structures.

```js
const nested = [1, 2, [3, 4]];
const [a, , [b, c]] = nested;
console.log(a, b, c); // 1 3 4
```

<br />

#### Variable Swapping

A Short, Elegant Trick to Switch Values WITHOUT a Temp Variable.

```js
let x = 7,
  y = 3;
[x, y] = [y, x];
console.log(x, y); // 3 7
```

<br />

#### Returning Multiple Values from Functions

Great for Functions that Produce Several Outputs at Once.

```js
function calculateStats(nums) {
  const sum = nums.reduce((a, n) => a + n, 0);
  const avg = sum / nums.length;

  return [sum, avg];
}

const [total, average] = calculateStats([4, 8, 15, 16]);

console.log(total, average);
// 43 10.75
```

---

### 👾 Object Destructuring

```js
const { property1, property2 } = object;
```

A Clean, Declarative Way to **Extract Properties** from Objects into Variables → Matching by **Property Name**, NOT by Order.

```js
const person = { firstName: "Ahmed", age: 18 };

const { firstName, age } = person;

console.log(firstName); // Ahmed
console.log(age); // 18
```

> Removes the Need to Repeatedly Write `object.property`.

<br />

#### Renaming Variables

Use a Colon (`:`) When You Want a Different Variable Name than the Property Name.

```js
const user = { username: "john_doe", email: "john@example.com" };

const { username: userName, email: userEmail } = user;

console.log(userName); // john_doe
console.log(userEmail); // john@example.com
```

**Useful When**:

- Avoiding Name Conflicts.

- Creating Shorter Names.

- Making Property Names MORE Descriptive in Your Context.

<br />

#### Setting Default Values

Defaults Kick In When a Property is **Missing** or Explicitly `undefined`.

```js
const settings = { theme: "dark" };

const { theme, fontSize = 14 } = settings;

console.log(theme); // dark
console.log(fontSize); // 14
```

<br />

#### Destructuring Nested Objects

You Can Drill Into Nested Structures and Pull Out ONLY What You Need.

```js
const company = {
  companyName: "TechCorp",
  address: {
    street: "123 Main St",
    city: "Anytown",
  },
};

const {
  companyName,
  address: { city },
} = company;

console.log(companyName); // TechCorp
console.log(city); // Anytown
```

<br />

#### Named vs. Positional Arguments

**Positional Arguments** → the Order Matters.

```js
function greet(firstName, greeting) {
  console.log(`${greeting}, ${firstName}!`);
}

greet("Bob", "Hello"); // Works
greet("Hello", "Bob"); // WRONG Meaning, But JavaScript WON'T Warn You!
```

It's Easy to Mix Up Arguments, Especially When there are Many Parameters.

Since JavaScript has NO True Named Arguments, We Mimic them by Passing **One Object** and Destructuring the Properties Inside the Function.

```js
function configure({ theme = "light", fontSize = 16 }) {
  console.log(`Theme: ${theme}, Font Size: ${fontSize}`);
}

configure({ fontSize: 18, theme: "dark" });
// Theme: dark, Font Size: 18

configure({});
// Theme: light, Font Size: 16 (DEFAULTS)
```

> This Makes Function Calls **Clearer**, **Order-Free**, and Much Harder to Misuse.

---

### 🎒 The Rest Pattern (`...`)

Gathers ALL **Leftover Elements or Properties** Into a **Dedicated Array/Object** During Destructuring.

> Perfect for Capturing “EVERYTHING Else” in a Clean, Readable Way.

```js
const numbers = [10, 20, 30, 40, 50];

const [first, second, ...restOfNumbers] = numbers;

console.log(first); // 10
console.log(second); // 20
console.log(restOfNumbers); // [30, 40, 50]
```

> **MUST ALWAYS Come LAST** in the Destructuring Pattern.

<br />

#### Rest Parameter (_in Functions_)

Lets a Function Accept **Unlimited Arguments** and Packs them Into a **Single Array** → Ideal for Flexible, Dynamic Input.

```js
function add(...numbers) {
  return numbers.reduce((acc, cur) => acc + cur, 0);
}

// Accepts ANY Number of Arguments
const x = add(1, 2); // 3
const y = add(1, 2, 3, 4, 5); // 15
```

> MUST be the **FINAL Parameter** in the Function Definition.

---

### 🖐🏻 The Spread Operator (`...`)

Expands Arrays and Objects into **Individual Values**.

> Great for Combining, Copying, and Passing Data Around with Clean, Readable Syntax.

```js
const arr1 = [1, 2];
const arr2 = [...arr1, 3, 4];
// [1, 2, 3, 4]

const obj1 = { a: 1, b: 2 };
const obj2 = { ...obj1, c: 3 };
// { a: 1, b: 2, c: 3 }

function sum(a, b, c) {
  return a + b + c;
}
const numbers = [1, 2, 3];
sum(...numbers);
// sum(1, 2, 3)
```

<br />

#### Shallow Copies

Spreading an Array or Object Creates a **New Wrapper**:

```js
// Reference Sharing
const original = { user: { name: "Ali" } };
const copy = original;

copy.user.name = "Sara";
console.log(original.user.name);
// "Sara" (SAME Reference)
```

BUT Inner Items Still Share the SAME References:

```js
// Shallow Copy with Spread
const original = { user: { name: "Ali" } };
const shallowCopy = { ...original };

shallowCopy.user.name = "Sara";
console.log(original.user.name);
// "Sara" (Nested STILL Shared)
```

ONLY the **Top Level** is Actually Duplicated → Nested Objects Remain Linked.

<br />

#### `structuredClone(object)`

Creates a **True Deep Copy**, Meaning _EVERYTHING_ Inside (_Even Nested Objects, Arrays, or Complex Structures_) Gets Duplicated with **NO Shared References**.

> Perfect When You Want a Fully INDEPENDENT Copy.

```js
const original = {
  name: "Parent",
  child: { name: "Child" },
};

const deepClone = structuredClone(original);

deepClone.child.name = "New Child Name";
console.log(original.child.name);
// "Child" (COMPLETELY Independent)
```

---

### 🗓️ Date Handling

JavaScript’s `Date` Object Lets You **Create**, **Break Down**, and **Convert** Dates with Clean, Flexible Methods.

> Perfect for ANYTHING from Timestamps to Complex Time Calculations.

<br />

#### Creating Dates

```js
// Current Date & Time
const now = new Date();

// Specific Date (Year, MonthIndex, Day, Hours, Minutes, Seconds, Milliseconds)
const birthdate = new Date(2002, 10, 12, 18);
// MonthIndex is Zero-Based → 10 = November

// Date from String (NOT Recommended → Inconsistent Across Browsers)
const event1 = new Date("July 20, 69 20:17:40 GMT+00:00");

// ISO String (The Safe, Predictable Format → ALWAYS Prefer This)
const event2 = new Date("2037-11-19T15:23:00.000Z");

// Milliseconds Since Unix Epoch (1970 Jan 01)
const fromMillis = new Date(86400000);

// Current Timestamp (Milliseconds Since 1970) — Fast & Reliable
const nowMillis = Date.now(); // NO "new" Needed
```

<br />

#### Date Components

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 150px;">Method</th>
        <th style="min-width: 150px;">Range</th>
        <th style="min-width: 100px;">Example</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>.getFullYear()</code></td>
        <td>4-Digit Year</td>
        <td>2025</td>
      </tr>
      <tr>
        <td><code>.getMonth()</code></td>
        <td>0–11 (<i>Zero-Based</i>)</td>
        <td>5 (<i>June</i>)</td>
      </tr>
      <tr>
        <td><code>.getDate()</code></td>
        <td>1–31 (<i>One-Based</i>)</td>
        <td>10</td>
      </tr>
      <tr>
        <td><code>.getDay()</code></td>
        <td>0–6 (<i>Sun–Sat</i>)</td>
        <td>2 (<i>Tuesday</i>)</td>
      </tr>
      <tr>
        <td><code>.getHours()</code></td>
        <td>0–23</td>
        <td>14</td>
      </tr>
      <tr>
        <td><code>.getMinutes()</code></td>
        <td>0–59</td>
        <td>30</td>
      </tr>
      <tr>
        <td><code>.getSeconds()</code></td>
        <td>0–59</td>
        <td>25</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### Storage & Conversion

- **`.toISOString()`** → Creates a Stable, Cross-Platform String for Storing or Sending Dates.

- **`.getTime()`** → Returns the Exact Milliseconds Since Unix Epoch (_Ideal for Math & Comparisons_).

---

### ⏰ Timers

JavaScript Gives You Two Handy Tools for Scheduling Code → One for **Delayed Actions**, and One for **Repeating Actions**.

<br />

#### `setTimeout()`

Runs a Function **ONCE** After a Given Delay.

- **Basic Syntax**

  ```js
  const timerId = setTimeout(callback, delay);
  ```

- **with Arguments**

  ```js
  const timerId = setTimeout(callback, delay, arg1, arg2);
  ```

  > ANY Extra Arguments are Passed Straight Into the Callback When It Fires.

- **Cancellation**

  ```js
  clearTimeout(timerId);
  ```

  > Stops the Timer **As Long As It HASN’T Executed YET**.

<br />

#### `setInterval()`

Triggers a Function **REPEATEDLY** at a Fixed Time Interval.

- **Basic Syntax**

  ```js
  const intervalId = setInterval(callback, interval);
  ```

- **with Arguments**

  ```js
  const intervalId = setInterval(callback, interval, arg1, arg2);
  ```

  > Extra Arguments are Delivered to the Callback EVERY Time It Runs.

- **Cancellation**

  ```js
  clearInterval(intervalId);
  ```

  > Halts the Repeating Execution ENTIRELY.

---

### ⏳ Asynchronous JavaScript

JavaScript Runs on a **Single Thread**, Processing One Task at a Time.

To Keep the UI Responsive, **Time-Consuming Tasks** Run in the “Background,” Allowing Other Code to Continue.

> This is What Makes JavaScript **Non-Blocking**.

<br />

#### AJAX

**A**synchronous **J**avaScript **a**nd **X**ML Lets Us **Talk to Web Servers Asynchronously**.

We Can **Request or Send Data** WITHOUT Reloading the Entire Page, Improving User Experience (_UX_) Dramatically.

<br />

#### API

<img src="https://i.postimg.cc/VLMzkSF2/Picsart-25-11-20-12-08-14-050.jpg" style="display: block; max-width: 100%;" alt="API, Web API & JSON" />

<br />

#### The `XMLHttpRequest()` Object

A Classic Way to Perform AJAX Calls in JavaScript.

Lets You Open Connections, Send Requests, and Handle Responses.

```js
const xhr = new XMLHttpRequest();
xhr.open("GET", "https://api.example.com/data");
xhr.onload = () => {
  if (xhr.status === 200) console.log(JSON.parse(xhr.responseText));
  else console.error("Error:", xhr.statusText);
};
xhr.onerror = () => console.error("Network Error");
xhr.send();
```

<br />

#### Callback Hell

Occurs When Multiple **Nested Callbacks** are Used to Execute Asynchronous Code in Sequence.

<img src="https://i.postimg.cc/kghWch07/Picsart-25-11-20-12-47-31-804.jpg" style="display: block; max-width: 100%;" alt="Callback Hell Code Example" />

Also Called the **“Pyramid of Doom”**, It Produces **Deeply Indented, Hard-to-Read, and Hard-to-Maintain Code**.

> Promises and `async/await` Solve This Problem by Flattening the Code Structure.

---

### 🤝🏻 Promise

A **Promise** is an Object Representing the **Future Outcome** of an Asynchronous Operation → Whether it **Succeeds** (_Fulfilled_) or **Fails** (_Rejected_).

Promises Let Us Write Asynchronous Code in a **Readable, Structured Way**, AVOIDING Callback Hell.

> Think of a Promise as a **Container for a Value that will be Available Later**.

<br />

#### Promise Lifecycle (_States_)

<img src="https://i.postimg.cc/VLDdXGTb/Picsart-25-11-20-13-23-26-008.jpg" style="display: block; max-width: 100%;" alt="Pending, Settled, Fulfilled & Rejected" />

<br />

#### The `fetch()` API

`fetch()` Provides a **Promise-Based** Way to Make HTTP Requests in Browsers.

```js
const request = fetch("https://api.example.com/data");
console.log(request); // Promise { <pending> }
```

- Returns a **Promise** that **Resolves** to a Response Object on Success.

- **Rejects** AUTOMATICALLY if a **Network Error** Occurs.

  > Modern Replacement for `XMLHttpRequest()`, Cleaner and Easier to Chain.

<br />

#### Handling Promises

**Consuming a Promise** → Using `.then()` to Access the Resolved Value:

```js
fetch("https://api.example.com/data").then((res) => res.json());
```

- `.json()` → Converts the Response Stream into a JavaScript Object (_Also Returns a Promise_).

<br />

**Chaining Promises** → Return a New Promise Inside `.then()` to Create a Flat, Readable Chain:

```js
fetch("https://api.example.com/data")
  .then((res) => res.json())
  .then((data) => console.log(data));
```

> UNLIKE Nested Callbacks, Promises Flatten the Sequence, Making Async Code Easier to Read.

<br />

**Handling Rejected Promises** → Use `.catch()` to Handle Errors:

```js
fetch("https://api.example.com/data")
  .then((res) => {
    /* process */
  })
  .catch((error) => console.error(error));
```

> ALWAYS Handle Errors to Avoid Uncaught Promise Rejections.

<br />

**Throwing Errors Manually** → Guard Against Unsuccessful HTTP Responses:

```js
fetch("https://api.example.com/data")
  .then((res) => {
    if (!res.ok) throw new Error(`Item NOT Found! (${res.status})`);
    return res.json();
  })
  .catch((error) => console.error(error));
```

<br />

**`.finally(callback)`** → Executes Regardless of Fulfillment or Rejection:

```js
fetch("https://api.example.com/data")
  .then((res) => {
    /* Fulfilled */
  })
  .catch((err) => {
    /* Rejected */
  })
  .finally(() => {
    console.log("Operation Completed");
  });
```

<br />

#### Asynchronous Code Behind the Scenes

<img src="https://i.postimg.cc/MGm99CQQ/Picsart-25-11-20-14-07-55-385.jpg" style="display: block; max-width: 100%;" alt="Call Stack, Web APIs, Event Loop, Microtask Queue & Callback Queue" />

JavaScript Uses a **Single Thread** with:

- **Call Stack** → Executes Code Synchronously.

- **Web APIs** → Handle Async Tasks (_Timers, HTTP Requests, DOM Events_).

- **Callback Queue** → Holds Tasks Like `setTimeout()`.

- **Microtask Queue** → Holds Promise Callbacks.

  > Because Microtasks Run Before the Callback Queue, `setTimeout()` and `setInterval()` **May Execute Later than Expected** if the Microtask Queue is Busy.

<br />

#### Promisifying

Converting a Traditional Callback-Based Async Function into a Promise-Based One, Making It Easier to Chain and Handle Errors.

```js
function wait(seconds) {
  return new Promise((resolve) => {
    setTimeout(resolve, seconds * 1_000);
  });
}

// Usage
wait(2).then(() => console.log("2 Seconds Passed!"));
```

> Promisifying allows legacy asynchronous APIs to fit seamlessly into modern Promise-based workflows.

<br />

#### Promises vs. Observables

| Concept         | Definition                                                                                                                  |
| --------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Promises**    | Represent a **Single Future Value** that EITHER Resolves (_Success_) OR Rejects (_Failure_) once.                           |
| **Observables** | Represent a **Stream of Multiple Values** Emitted Over Time, Suitable for Continuous Data like Events or Real-Time Updates. |

---

### ⚡ Combinators

Static Methods to Handle Multiple Promises Together.

They Let You Run Promises in Parallel and Decide How to React to Their Outcomes.

> Simple, Declarative, and Powerful.

<br />

#### `Promise.race(Iterable)`

Settles As Soon As **ANY Promise** Settles (_Fulfills or Rejects_).

```js
const timeout = new Promise((_, reject) =>
  setTimeout(() => reject("Timeout!"), 5000)
);

Promise.race([fetch(url), timeout])
  .then((res) => console.log("Data received"))
  .catch((err) => console.log(err));
```

> Ideal for **Time-Limited Requests** → Stops Waiting After the First Promise Settles.

<br />

#### `Promise.any(Iterable)`

Settles As Soon As **ANY Promise Fulfills**. Rejects ONLY If **ALL Promises Fail**.

```js
Promise.any([fetch(url1), fetch(url2), fetch(url3)])
  .then((res) => console.log("First Successful Response:", res))
  .catch((err) => console.log("All Failed:", err));
```

> Perfect When You ONLY Care About the **First Success**, IGNORING Failures.

<br />

#### `Promise.allSettled(Iterable)`

Waits for **ALL Promises** to Settle (_Fulfills or Rejects_) and Returns an Array Describing EACH Result.

```js
Promise.allSettled([fetch(url1), fetch(url2), fetch(url3)]).then((results) =>
  console.log(results)
);
```

> Great for **Reporting EVERY Outcome**, Useful for Logging or Analytics, WITHOUT Short-Circuiting on Errors.

<br />

#### `Promise.all(Iterable)`

Waits for **ALL Promises to Fulfill**. If **ANY Reject**, IMMEDIATELY Rejects with that Reason.

```js
Promise.all([fetch(url1), fetch(url2)])
  .then(([res1, res2]) => console.log(res1, res2))
  .catch((err) => console.log("Failed:", err));
```

> Best When You Need **ALL Data Together**, But be Aware It Short-Circuits on First Rejection.

---

### 🤹🏻‍♂️ `async`/`await`

`async`/`await` Gives You a Clean, Straight-Forward Way to Work with Promises.

It Makes Asynchronous Code Feel Almost Like Regular, Step-by-Step Synchronous Code → WITHOUT Losing the Power of Promises.

> Think of it as a **Readable Layer on Top of Promises**, NOT a Replacement.

<br />

#### Consuming Promises

```js
async function fetchData(url) {
  const response = await fetch(url);
  // Waits for the Promise to Settle

  const data = await response.json();
  // Waits for the Body to Finish Loading

  return data;
  // Returned Value = Resolved Promise
}
```

- **`async` Keyword** → Turns the Function into an Asynchronous Function.

  ```js
  async function example() {
    return 10;
  }

  console.log(example());
  // Promise { 10 }
  ```

  > EVERYTHING Returned from an `async` Function AUTOMATICALLY Becomes a **Promise**.

<br />

- **`await` Keyword** → Pauses the Execution of the `async` Function Until the Given Promise Settles.

  - If the Promise **Fulfills**, `await` Gives You the Resolved Value.

  - If the Promise **Rejects**, `await` Throws that Error.

    > It Lets You Write Asynchronous Code in a **Top-to-Bottom Flow**, Instead of Chained `.then()` Calls.

<br />

#### Error Handling with `try...catch`

`try...catch` Works Beautifully with `async`/`await`, Making Error Handling Feel Natural:

```js
async function loadUser() {
  try {
    const res = await fetch("https://api.example.com/user");

    if (!res.ok) throw new Error("User NOT Found!");

    const data = await res.json();
    console.log(data);
  } catch (error) {
    console.error("Something Went Wrong:", error.message);
  } finally {
    console.log("Cleanup or Final Steps Happen Here!");
  }
}
```

Whenever a Promise Rejected Inside the `try` Block (_via `await`_), Execution Jumps Directly to `catch`, Where You Handle the Failure Gracefully.

---

### ➿ `for...of` Loop

Gives You a Clean, Straightforward Way to Loop Through ANYTHING That’s Iterable (_Arrays, Strings, Maps, Sets, etc._).

<br />

#### Basic Array Iteration

Perfect When You Just Want the Elements → NO Index, NO Extra Noise.

It Moves Through the Array Value-by-Value in a VERY Natural Way.

```js
const fruits = ["apple", "banana", "orange"];

for (const fruit of fruits) console.log(fruit);
// apple, banana, orange
```

<br />

#### Array Iteration with Index

When You Need BOTH the Index **AND** the Value, pair `for...of` with `Array.entries()`.

This Iterator Releases EACH Item as a `[index, value]` Pair, Keeping the Code Compact and Clear.

```js
const colors = ["Red", "Green", "Blue"];

for (const [index, color] of colors.entries()) {
  console.log(`Index: ${index}, Value: ${color}`);
}

// Index: 0, Value: Red
// Index: 1, Value: Green
// Index: 2, Value: Blue
```

<br />

#### Iterating Over Objects

`for...of` DOESN’T Work Directly on Plain Objects Since They’re NOT Iterable by Default.

To Loop Through an Object’s Data, You Pull Out What You Need Using:

- **`Object.keys()`** → Gives You ALL Keys.

- **`Object.values()`** → Gives You ALL Values.

- **`Object.entries()`** → Gives You `[key, value]` Pairs (_Perfect with `for...of`_).

  ```js
  const product = { id: 1, price: 50 };

  for (const [key, value] of Object.entries(product)) {
    console.log(`${key}: ${value}`);
  }

  // id: 1
  // price: 50
  ```

---

### ➰ `.forEach()` Loop

Runs a Callback on **EVERY Element** of an Iterable Collection (_Arrays, Maps, Sets, NodeLists_) in a Clean, Declarative Way.

It Processes EACH Item WITHOUT Pausing or Controlling the Flow.

> Nice for Straightforward Iteration.

<br />

#### `for...of` vs. `.forEach()`

Here’s a Quick, Clear Comparison:

| Feature           | `for...of`                                         | `.forEach()`                      |
| ----------------- | -------------------------------------------------- | --------------------------------- |
| **Control Flow**  | Supports `break` & `continue`                      | ❌ NOT Supported                  |
| **Async Support** | Works Great with `await` (_Executes Step-by-Step_) | ❌ `await` DOESN'T Pause the Loop |
| **Use Case**      | More Powerful & Flexible                           | Simple, Declarative Iteration     |
| **Best For**      | Async Work, Conditional Exits                      | Straightforward Array Processing  |

**`for...of` Example**:

```js
// Waits for EACH Operation
for (const item of array) {
  await someAsyncOperation(item);
}
```

**`.forEach()` Example**:

```js
// ALL Start Together
array.forEach(async (item) => {
  await someAsyncOperation(item);
  // DOESN'T Wait
});
```

<br />

#### Requires Conversion

`.forEach()` ONLY Works Natively on REAL Iterables.

For Other Structures, You Convert them First:

```js
// HTMLCollection → Convert, THEN Loop
Array.from(myCollection).forEach((element) => {
  console.log(element);
});

// String → Spread Into Array
[...myString].forEach((char) => {
  console.log(char);
});

// Object (Key–Value Pairs)
Object.entries(myObject).forEach(([key, value]) => {
  console.log(key, value);
});

// Or Keys/Values ONLY
Object.values(myObject).forEach((value) => {
  console.log(value);
});
```

---

### 🧩 Modules

Give You a Cleaner, Smarter Way to Structure JavaScript → Perfect for Organizing Code, Reusing Logic, and Scaling Projects WITHOUT the Chaos of Classic Scripts.

<br />

#### ES6 Module vs. Classic Script

<div style="overflow-x: auto;">
  <table style="text-align: center;">
    <thead>
      <tr>
        <th style="min-width: 150px;">Feature</th>
        <th style="min-width: 300px;">ES6 Module</th>
        <th style="min-width: 150px;">Classic Script</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="text-align: left;"><b>Imports & Exports</b></td>
        <td>✅ Built-In</td>
        <td>🚫 <b>NOT</b> Supported</td>
      </tr>
      <tr>
        <td style="text-align: left;"><b>Top-Level Scope</b></td>
        <td>Module-Scoped</td>
        <td>Global</td>
      </tr>
      <tr>
        <td style="text-align: left;"><b>Default Mode</b></td>
        <td>Strict Mode</td>
        <td>“Sloppy” Mode</td>
      </tr>
      <tr>
        <td style="text-align: left;"><b>Top-Level <code>this</code></b></td>
        <td><code>undefined</code></td>
        <td><code>window</code></td>
      </tr>
      <tr>
        <td style="text-align: left;"><b>File Loading</b></td>
        <td>Async (<i>Deferred</i>)</td>
        <td>Sync (<i>Blocking</i>)</td>
      </tr>
      <tr>
        <td style="text-align: left;"><b>HTML Tag</b></td>
        <td><code>&lt;script type="module" ...&gt;</code></td>
        <td><code>&lt;script ...&gt;</code></td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### Benefits

- **Organized Codebase** → Cleaner Structure, Easier Navigation.

- **Compose Software** → Build Apps from Small, Focused Pieces.

- **Reusable Pieces** → Share Logic Across Projects with Zero Hassle.

- **Abstract Code** → Hide Internals and Expose ONLY What’s Needed.

- **Isolate Components** → Work on One Module WITHOUT Affecting Others.

<br />

#### CommonJS

A Module System Built for Node.js → Still Super Common in Backend Projects.

> **Key Difference from ES6 Modules?**
>
> ES6 Uses `import` / `export` and Loads Modules Asynchronously.
>
> CommonJS Uses `require()` / `module.exports` and Loads Synchronously at Runtime.

- **Module Exports**

  ```js
  // math.js
  const add = (a, b) => a + b;
  module.exports = { add };
  ```

- **Module Imports**

  ```js
  // app.js
  const math = require("./math.js");
  console.log(math.add(5, 3)); // 8
  ```

---

### ✈️ Importing & Exporting

**Modules Let You Share Code Cleanly ACROSS Files**, Using EITHER **Named Exports** or a **Default Export**.

<br />

#### How it Works Under the Hood

<img src="https://i.postimg.cc/BvQKJYLM/Picsart-25-06-08-17-02-21-873.png" style="display: block; max-width: 100%;">

> Browsers Parse Modules First, Figure Out Their Imports/Exports, and Then Execute Them in the Right Order.

<br />

#### Named Exports

Let You Export **One or Many Values** by Name.

When Importing, the Names MUST Match (_Unless You Rename with `as`_).

- **Exporting a Single Value**

  ```js
  // module.js
  export const myVariable = 23;
  ```

- **Exporting Multiple Values**

  ```js
  // module.js
  const variableOne = "Hello";

  function myFunction() {
    console.log("World!");
  }

  export { variableOne, myFunction };
  ```

- **Importing Named Exports**

  ```js
  // anotherModule.js
  import { myVariable, variableOne, myFunction } from "./module.js";
  ```

<br />

#### Importing EVERYTHING as an Object

You Can Pull **ALL Named Exports** Into ONE Namespace-Like Object:

```js
import * as MyModule from "./module.js";

console.log(MyModule.myVariable);
MyModule.myFunction();
```

> Developers Often Use PascalCase Here Because the Imported Namespace Feels Like a Single “Module Object”.

<br />

#### Default Exports

A Module Can Have **ONLY One** Default Export.

Perfect When the File Represents a **Single Main Thing** → and You Want the Freedom to Import it Using **ANY Name**.

- **Exporting a Default Value**

  ```js
  // myComponent.js
  const MyComponent = () => {
    /* ... */
  };
  export default MyComponent;
  ```

- **Importing Default Exports**

  ```js
  // app.js
  import MyComponent from "./myComponent.js";
  // NO Curly Braces Needed
  ```

<br />

#### Key Notes

- Keep ALL `import` and `export` Statements at the **Top-Level** of the File.

  > Browsers Hoist ALL Imports AUTOMATICALLY Before Running Any Code.

- Module Variables Are **Private by Default** → NOTHING Leaks to `window`.

- Imports Create a **Live Binding**, NOT a Snapshot →If the Exported Value Changes, Importers See the Updated Value INSTANTLY.

- Use `as` ANYTIME You Need to Rename an Import for Readability or to Avoid Naming Conflicts.

---

### 📦 NPM (_Node Package Manager_)

Manages External Libraries for Your Project → Handles Installing, Updating, Tracking Versions, and Making Sure EVERYTHING Stays Organized.

<br />

#### Benefits

- **NO Global Script Pollution** → Packages Stay Inside Your Project Instead of Cluttering `window`.

- **Easy Updates** → Upgrade Libraries Straight from the CLI.

- **Single Trusted Source** → ALL Packages Come from the npm Registry.

<br />

#### Installation

- **Check if npm is Installed**

  ```bash
  npm -v
  # A Version Number SHOULD Appear
  ```

- Or Install Node.js LTS from the [Official Website](https://nodejs.org/en)

- **Update npm to the Latest Version**

  ```bash
  npm install -g npm@latest
  ```

  > `-g` Means Install the Package **GLOBALLY** → Accessible From ANY Project.

<br />

#### Initialize a Project

```bash
npm init
```

Hit Enter Through the Prompts to Use Defaults.

This Creates a `package.json` → the File that Tracks Your Project’s Dependencies & Metadata.

<br />

#### Install/Uninstall a Package

```bash
# Install
npm install leaflet
# OR
npm i leaflet

# Uninstall
npm uninstall leaflet
```

You Can Install Several Packages in One Shot:

```bash
npm i lodash axios dayjs
```

<br />

#### `node_modules`

This Folder Stores ALL Installed Dependencies.
It’s Enormous → **NEVER Push it to GitHub**.

Add it to `.gitignore`:

```gitignore
.vscode/
node_modules/
dist/
```

Then Anyone Working on the Project Can Restore EVERYTHING Using:

```bash
npm i
```

> npm Reads `package.json` and Rebuilds the Full Dependency Tree.

---

### 🚚 Parcel

A **Zero-Config, Lightning-Fast Bundler** that Handles Bundling, Optimization, Minification, Transpiling, Hot Reloading, and More → WITHOUT You Having to Set Anything Up Manually.

<br />

#### Install Parcel as a Dev Dependency

```bash
npm i --save-dev parcel
```

> A Dev Dependency is a Tool Used **During Development** (_Building, Bundling, Testing_), NOT Something Your App Uses at Runtime.

<br />

#### Update `package.json` Scripts

```json
"scripts": {
  "start": "parcel src/index.html",
  "build": "parcel build src/index.html"
}
```

> Modern Parcel Projects Typically Keep Source Files Inside a `src/` Folder → the Script Above Reflects That.

<br />

#### Usage

```bash
npm run start
# Launches Parcel’s Dev Server with Hot Reloading

npm run build
# Produces a FULLY Optimized Production Build
```

> The Production Build Goes into the `dist/` Folder → This Folder Contains Clean, Minified, Tree-Shaken Code That’s Ready for Deployment.

<br />

#### Project Structure

```txt
project/
├── src/
│   ├── index.html
│   ├── main.js
│   └── styles/
│
├── dist/ # Auto-Generated Production Build
├── node_modules/
└── package.json
```

<br />

#### Key Notes

- **NO Need for Full Import Paths** → Importing Files Like `./main.js` or `./styles.css` Works Effortlessly (_Parcel Resolves Paths AUTOMATICALLY_).

- **NO Need for** `type="module"` **in HTML** → Parcel Treats Your Scripts as Modules Out of the Box.

- **Hot Module Replacement (_HMR_)** → Parcel AUTOMATICALLY Refreshes ONLY the Changed Modules While Keeping App State Alive.

  ```js
  if (module.hot) module.hot.accept();
  ```

---
