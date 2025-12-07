### 🧭 Two Ways to Insert JavaScript

**Internal (_Embedded_) JavaScript**

Inserting Scripts Between `<script>` and `</script>` Tags.

```html
<script>
  alert("Hello World!");
</script>
```

> Can Be Placed Inside the `<head>` or `<body>` Sections (_or Both_).
>
> For Better Performance, **Place Scripts at the End of the `<body>`** to **Avoid Blocking the Page Render**.

<br>

**External JavaScript (_Most Used_)**

Link an External `.js` File Using the `src` Attribute inside a `<script>` Tag.

```html
<script defer src="./path/script.js"></script>
```

- **Advantages**:

  - Keeps HTML and Logic Separated, **Improving Readability** and **Maintainability**.

  - Allows Browsers to Cache the Script, **Speeding Up Load Time and Performance**.

- **`defer` Attribute**:

  - Downloads the Script **In Parallel** While Parsing the Page.

  - Executes the Script **ONLY After the HTML is Fully Parsed** (_Helps Avoid `null` Errors_).

---

### 🔒 Strict Mode

**`"use strict";`**

**ALWAYS** Add at the **Top of Your Script** to Enable Strict Mode, and Help Reduce Future Headaches.

**Benefits**:

- **Prevents** the Use of **Undeclared Variables**.

- Makes **Assignments** to **Read-Only Properties** or **Reserved Keywords Throw Errors**.

- Helps **Catch** Silent JavaScript **Bugs Early**.

- Encourages Writing **Safer, Cleaner, and More Predictable Code**.

---

### 🎚️ Variables

Variables Allow Us to Store, Use and Manipulate a Value Multiple Times.

**Three Ways to Declare a Variable**:

1. **`var`**: Old Convention Way and **SHOULD be AVOIDED**. ❌

2. **`let`**: Used for Storing Data in which their **Values will Change**. 🎚️

3. **`const`**: Used for Storing Data (_Values_) that **Won't Change**. 📌

<br>

> You Should **ALWAYS Use `const`** in Declaring Variables, Unless the Value will Change then Use `let`. 🌟

---

### 🏷️ Identifier

ALL JavaScript Variables Must be Identified with **Unique Names**.

**General Rules**:

- Identifier Can Contain Letters ([`a-z`][`A-Z`]), Numbers (`0-9`), Underscores (`_`) or Dollar Signs (`$`).

- You Can **NOT** Start with a **Number**.

- You Can **NOT** Use _JavaScript Keywords_ (_e.g., `new`, `name`, `short`_)

- Identifiers are **Case-Sensitive** (_`myId` ≠ `MyID`_)

<br>

> **Best Practices**:
>
> - Use Descriptive Names for your Identifiers (_What they Contain_).
>
> - **lowerCamelCase** is the **Convention Way** of Writing _JavaScript Identifiers_ (_e.g., `firstName`_).

---

### 🖨️ Printing & Prompting

**`console.log(<val1>, <val2>, ...)`**: Outputs the Given _Expression(s)_ as a **String** (_Adds a New Line by Default_).

> Can Take Multiple Values Separated by (**`,`**) and Prints them **Space-Separated**.
>
> ```js
> console.log("Age:", 25, "Years"); // Age: 25 Years
> ```

<br>

**`console.table(object)`**: Neatly Displays **Arrays** or **Objects** in a Table Format (_Great for Quick Debugging_).

<br>

**`prompt("text")`**: Pops Up a Dialog to Take **User Input** and **Returns** it as a **String**.

---

### 💬 Template Literals

Using **Backticks** (<code>``</code>) Instead of Quotes to Wrap Strings.

**Advantages**:

- **Easy Variable Insertion** with `${<expression>}` Syntax:

  ```js
  console.log(
    `My Name is ${firstName}, and I'm ${currentYear - birthYear} Years Old`
  );
  ```

- **Mix Quotes Freely** — NO Need for Escaping (_`\"` or `\'`_):

  ```js
  console.log(`He Said "I'm The One"`);
  ```

- **Multi-Line Strings** — Clean & Readable (_Without Using `\n`_):
  ```js
  console.log(`one
  word
  per
  line`);
  ```

---

### 🧪 Data Types & `typeof`

**JavaScript Has 7 Primitive Data Types**

1. **Number**: Floating Point Numbers.

   👉 Used for **Decimals** and **Integers**

   ```js
   let age = 23;
   ```

2. **String**: Sequence of Characters.

   👉 Used for Text

   ```js
   let firstName = "Jonas";
   ```

3. **Boolean**: Logical Type (_Only `true` or `false`_).

   👉 Used for Taking Decisions

   ```js
   let fullAge = true;
   ```

4. **Undefined**: Value Assigned to a Variable That Is Declared but **NOT Yet Assigned**.

   👉 Represents an "Empty Value"

   ```js
   let children;
   ```

5. **Null**: Also Represents an "Empty Value" (_More Intentional Than `undefined`_)

6. **Symbol** (ES2015): Unique Value That Cannot Be Changed.

7. **BigInt** (ES2020): for Larger Integers that the `Number` Type Can't Hold.

<br>

**JavaScript Has Dynamic Typing**

- We Do **NOT** Declare the Data Type of a Variable.

- Instead, **The Type Belongs to the Value Itself**, and is Determined **Implicitly** Based on the Value Assigned.

  ```js
  let x = 7; // `x` holds a Number
  x = "Hello World"; // Now `x` holds a String
  ```

<br>

**`typeof` Operator**

Checks the **Type of the Value**.

```js
typeof "hello"; // string
typeof 23; // number
typeof true; // boolean
```

---

### 🔄 Type Coercion (_Implicit_)

JavaScript Automatically Converts Between Types Based on the **Operator Used**.

**Using the `+` Operator**

- **Adds Numbers** or **Concatenates Strings**

- If the Expression Contains Both **Numbers** and **Strings**, JavaScript Evaluates **Left to Right**

- Once a **String** is Involved, the Rest Becomes **String Concatenation**

  ```js
  "1" + 0; // "10"
  1 + "2" + 3; // "123" → 1 + "2" = "12", then "12" + 3 = "123"
  1 + 4 + "5"; // "55" → 1 + 4 = 5, then 5 + "5" = "55"
  ```

  > One String (_Even if Empty `""`_) in the Chain is Enough to Convert EVERYTHING to a String.
  >
  > ```js
  > const age = 25;
  > const ageString = age + ""; // "25" (Implicitly Convert to String)
  > ```

<br>

**Other Operators (_`-`, `*`, `/`_)**

These **ALWAYS Coerce to Numbers**

```js
"10" * 2; // 20
"10" * 1; // 10 (Implicitly Convert to Number)
```

---

### 🔄 Type Conversion (_Explicit_)

**To Convert to a Number** Use The Unary Plus (**`+`**) Operator (_Fastest_) or **`Number(value)`** (_More Readable_):

```js
const y = "-1";
console.log(+y); // -1
```

> Converting Non-Numeric Strings Returns `NaN` (_Not a Number_) Which is an **Invalid Number**. ⚠️
>
> ```js
> console.log(Number("hello")); // NaN
> console.log(typeof NaN); // number
> ```

<br>

**`Number.parseInt(value, base)`**

- Convert **Strings** and **Numbers** to **Integers** with Flexible Parsing:

  ```js
  Number.parseInt("16px"); // 16
  Number.parseInt("  24  "); // 24 (Ignores Whitespace)
  Number.parseInt("1.9em"); // 1 (Truncates Decimals)
  Number.parseInt("xyz100"); // NaN (Fails on Leading Non-Digits)
  ```

- **Base Conversion (_2-36_)**:

  ```js
  Number.parseInt("1010", 2); // 10 (Binary → Decimal)
  Number.parseInt("FF", 16); // 255 (Hexadecimal → Decimal)
  ```

<br>

**`Number.parseFloat(value)`**

- Parses Strings to **Floating-Point Numbers**:

  ```js
  Number.parseFloat("2.5rem"); // 2.5
  Number.parseFloat("3.14.15"); // 3.14 (Stops at Second Decimal)
  Number.parseFloat("$12.34"); // NaN (Rejects Leading Non-Numerics)
  ```

<br>

**Other Conversions**

- **`String(<expression>)`** → Converts to **String**

- **`Boolean(<expression>)`** → Converts to **Boolean**

---

### 🔧 Operators

Operators are **Symbols** (_e.g.,_ `+`, `*`) or **Keywords** (_e.g., `typeof`_) Used to Perform Operations on Operands (_Values or Variables_) to Produce a **New Value**.

| Arithmetic Operator | Description                    |
| ------------------- | ------------------------------ |
| `+`                 | Addition                       |
| `-`                 | Subtraction                    |
| `*`                 | Multiplication                 |
| `**`                | Exponentiation (_a^b_)         |
| `/`                 | Division                       |
| `%`                 | Modulus (_Division Remainder_) |
| `++`                | Increment                      |
| `--`                | Decrement                      |

<br>

> Operators Follow a **Defined Order** and **Direction** of Execution: [**Operator Precedence**](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Operator_precedence)

---

### ⚖️ Comparison & Logical Operators

Used to Test for **`true`** or **`false`** Conditions.

**Comparison Operators**

- `<`, `<=`, `>`, `>=` 👉 Basic Math Comparisons

- `==` 👉 Equal To (_Loose Comparison_) **AVOID This** ❌

- `===` 👉 Equal **Value and Type** (_Strict Comparison_) **USE This Instead** ✅

- `!==` 👉 **Not Equal** Value or Type

---

### 🎭 Truthy & Falsy Values

There are **Five Falsy Values** (_Besides `false`_), **Which Are**: **`0`** (_Number Zero_) | **`""`** (_Empty String_) | **`undefined`** | **`null`** | **`NaN`**

<br />

**EVERYTHING Else** is Considered **Truthy** (_Empty Objects (`{}`) and Empty Arrays (`[]`) are **Truthy**_).

> When Used in Math Operations:
>
> ```js
> console.log(Number(false)); // 0
> ```
>
> - **Falsy Values → `0`**
>
> - **Truthy Values → `1`**

---

### 🔎 Conditional Statements

**`if` / `else if` / `else`**

```js
if (condition1) {
  // Code Block 1
} else if (condition2) {
  // Code Block 2
} else {
  // Code Block 3
}
```

> Use Multiple `if` instead of `if...else if` for **Code Clarity and Readability**. 🌟

<br>

**`switch` Statement**

```js
switch (<expression>) {
  case value1:
    // Do Something
    break;
  case value2:
  case value3:
    // Shared Action
    break;
  default: // Good Practice to Include
  // Fallback Action
}
```

> `switch` Implicitly Uses **Strict Comparison** (`===`). ⚠️

---

### 🔍 Conditional Expression (_Ternary Operator_)

Shortcut for Simple `if/else` Statements that **Returns a Value**.

```js
condition ? <expression if true> : <expression if false>;
```

Great for **Assigning Values Based on Conditions** and **Inline Decision Making**.

<br>

**Basic Usage**

```js
const age = 20;
const status = age >= 18 ? "Adult" : "Minor";
console.log(status); // "Adult"

// Embedded in Expressions
console.log(`You Are ${age >= 18 ? "An Adult" : "A Minor"}`);
// Output: "You Are An Adult"
```

<br>

**Key Advantages vs. `if/else`**

- **Returns a Value** (_Can be Used in Expressions_).

- **More Concise** for Simple Conditions.

- **Great for Assignments** and Template Literals.

- **Functional Programming Style** (_Expressions vs. Statements_).

<br>

> Keep Ternary Operators Simple and Readable. 🌟

<br>

**When to Use `if/else` Instead**

- **Complex Logic** with Multiple Statements.

- **Better Readability** for Long Conditions.

- **Multiple Actions** per Branch.

---

### 🧠 Logical Operators and Short Circuiting

**AND Operator (`&&`)**

Returns First **Falsy** Value (_or Last Truthy if ALL are Truthy_).

**Application**: Execute Code Conditionally

```js
// Traditional Approach
if (restaurant.orderPizza) {
  restaurant.orderPizza("mushroom", "spinach");
}

// Short-Circuit Equivalent
restaurant.orderPizza && restaurant.orderPizza("mushroom", "spinach"); // Only Calls the Method if it Exists
```

<br>

**OR Operator (`||`)**

Returns First **Truthy** Value (_or Last Falsy if ALL are Falsy_).

**Application**: Setting Default Values

```js
// Returns numGuests if Truthy, Otherwise -1
const guests = restaurant.numGuests || -1;
```

> Treats `0` and `""` as Falsy. ⚠️
>
> **Solution**: Use **Nullish Coalescing Operator (`??`)**
>
> ```js
> const guests = restaurant.numGuests ?? -1;
> ```
>
> Similar to OR Operator, But Only Considers `null` / `undefined` as Falsy (_Preserves `0` and `""`_).

<br>

**NOT Operator (`!`)**

Flips The Truthiness of a Value

```js
console.log(!true); // false
console.log(!0); // true
console.log(!!"text"); // true (Double NOT Converts to Boolean)
```

---

### ♻️ Basic Loops

**`for` Loop**

Used When You Want to Run a Code Block a **Specific Number of Times**.

```js
for (startExpression; condition; stepExpression) {
  // Do Something
}
```

> You Can **Declare** and **Initiate Multiple Variables** in the **First Expression**.
>
> And **Increment** / **Decrement Multiple** in the **Last Expression** (_Using the **Comma Operator `,`**_)
>
> ```js
> for (let i = 0, j = 10; i < 10; i++, j--) {
>   console.log(`i: ${i}, j: ${j}`);
> }
> ```

<br>

**`while` Loop**

Used When You **Don’t Know How Many Times** You’ll Loop (_Keeps Running While the Condition is `true`_).

```js
while (condition) {
  // Do Something
}
```

> Will Run **Infinitely** till the Condition Becomes `false`. ⚠️

<br>

**Loop Controls**

- **`break`** → **Immediately Exits** the Loop.

- **`continue`** → **Skips Current Iteration**, Moves to the Next One.

  ```js
  for (let i = 0; i < 5; i++) {
    if (i === 3) continue;
    console.log(i); // Skips 3
  }
  ```

---

### 🛠️ Functions

Allows the Usage of a Code Block **Multiple Times** Without Rewriting it, Helps Keeping the Code **DRY** (_**D**on't **R**epeat **Y**ourself_).

> Generally, Functions Should Do **ONLY One Thing**. 🌟

<br>

**First-Class Function**

JavaScript is a **First-Class Function** Programming Language Which Means **Functions are Treated as Values** that Can Be:

✔ Stored in Variables

✔ Passed as Arguments (_Callbacks_)

✔ Returned from Other Functions (_Higher-Order_)

✔ Assigned Properties and Methods

<br>

**Higher-Order Functions**

Are Functions that Take other Functions as Arguments, Returns Other Functions, or Both.

<br>

**Function Types**

- **Function Declaration**

  <img src="https://i.postimg.cc/G90sMkfs/Picsart-25-05-21-16-09-05-158.png" style="max-width: 100%; display: block; margin-block-end: 15px;">

  **`return <expression>;`** → Immediately **Exits the Function** and Sends Back the Result.

  > Generally, It's Better to Return the Same Data Type as Received. 🌟

  **`return;`** → Exits Without Returning a Value (_Used for Guard Clauses_).

<br>

- **Function Expression**

  Storing Functions in Variables.

  ```js
  const functionName = function(parameter1, parameter2, ...) {
    // Do Something
    return <expression>;
  }
  ```

<br>

- **Arrow Function**

  Is a Special Form of Function Expressions that are Useful for **Short, Simple Tasks**, Especially **Callbacks**.

  ```js
  const functionName = (parameter1, parameter2, ...) => {
    // Do Something
    return <expression>;
  };
  ```

  > **One Parameter?** 👉 Omit `()`
  >
  > **One Statement?** 👉 Omit `{}` and `return`
  >
  > ```js
  > const toFahrenheit = (c) => c * 1.8 + 32;
  > ```

<br>

**IIFE**

**I**mmediately **I**nvoked **F**unction **E**xpression, Is a Function that Runs **ONLY Once**, Using the Following Pattern

```js
// Regular IIFE
(function() {
  console.log("I Run Once");
})();

// Arrow IIFE
(() => console.log("I Also Run Once");)();
```

- **Purpose and Key Features**:

  1.  **Creates a Private Scope**: Variables Inside Don't Pollute the Global Namespace.

  2.  **Avoids Naming Collisions**: Isolates Variables from Other Code.

  3.  **Executes Code Once**: Without Leaving Behind Accessible Variables.

---

### 📥 Parameters and Arguments

A Variable Declared Within the Function's Definition to Receive Data Passed to the Function when it's Called.

> Generally, It's Better NOT to Use More than 3 Function Parameters. 🌟

<br>

**Default Function Parameters**

```js
const bookPlane = function (
  flightNum,
  numPassengers = 1,
  price = 199 * numPassengers
) {
  const booking = {
    flightNum,
    numPassengers,
    price,
  };
  console.log(booking);
};

bookPlane("LH123"); // {"LH123", 1, 199}

bookPlane("LH123", undefined, 500); // {"LH123", 1, 500}

bookPlane("LH123", 2, 800); // {"LH123", 2, 800}
```

**Key Features**

- Define Defaults Using **`parameter = value`**

- Can Use Previous Parameters to Compute Defaults

- Only Works if You Pass Fewer Args or Explicitly Pass **`undefined`**

  > Use Default Parameters Whenever Possible. 🌟

<br>

**Passing Primitive vs. Reference Types**

- **Primitive Type**: Gets Copied and the Original Value Doesn't Get Affected.

- **Reference Type**: Passes a Reference (_Memory Address_), Which **Affects the Original Object**.

  <img src="https://i.postimg.cc/4yWmKHrS/Picsart-25-06-09-22-32-18-280.png" style="display: block; max-width: 100%;">

  <br>

  > JavaScript is Pass-by-Value, but the Value **Can Be a Reference** (_that Points to the Heap_).

---

### 🔭 Scope Chain

A Hierarchical Structure that Defines the Accessibility and Visibility of Variables and Functions within a Program.

<img src="https://i.postimg.cc/02Tj3vdF/Picsart-25-06-09-22-35-30-758.png" style="display: block; max-width: 100%;">

---

### 📻 Hoisting

Makes Some Types of Variables Accessible/Usable in the Code before they are Actually Declared (_Variables "Lifted" to the Top of their Scope_).

**How It Works**

1. **Before Execution**, JavaScript Scans the Code for Declarations.

2. For Each Declaration, a New Property is Created in the **Variable Environment Object**.

3. Assigns Based on **Declaration Type**

<br>

**Hoisting Behavior**

<div style="overflow-x: auto; max-width: 100%;">
<table style="margin-block-end: 20px; text-align: center; max-width: 100%;">
  <tr>
    <th>Declaration Type</th>
    <th>Hoisted?</th>
    <th>Initial Value</th>
    <th>Scope</th>
  </tr>
  <tr>
    <td style="text-align: left;"><b>Function Declarations</b></td>
    <td >YES</td>
    <td>Actual Function</td>
    <td>Block</td>
  </tr>
  <tr>
    <td style="text-align: left;"><b><code>var</code> Variables</b></td>
    <td>YES</td>
    <td><code>undefined</code></td>
    <td>Function</td>
  </tr>
  <tr>
    <td style="text-align: left;"><b><code>let</code> and <code>const</code> Variables</b></td>
    <td>YES</td>
    <td><code>&#60;uninitialized&#62;</code> (<i>TDZ</i>)</td>
    <td>Block</td>
  </tr>
  <tr>
    <td style="text-align: left;"><b>Function Expressions and Arrows</b></td>
    <td colspan="3">Depends if Using <code>var</code> or <code>let</code> / <code>const</code></td>
  </tr>
</table>
</div>

---

### 🧮 Mathematical Operations and Utilities

**Root Calculations**

- **`Math.sqrt(x)`** → Returns **Square Root** of `x`

  ```js
  Math.sqrt(25); // 5
  ```

- <b>`x ** (1/n)`</b> → Calculates **n-th Root** of `x`

  ```js
  8 ** (1 / 3); // 2 (Cubic Root)
  16 ** (1 / 4); // 2 (4th Root)
  ```

<br>

**Special Constants**

- **`Math.PI`** → Returns the Value of **π** (_`3.141592653589793`_)

- **`Infinity`** / **`-Infinity`** → Represent Values that Are **Greater** / **Lesser** than Any Finite Number.

<br>

**Value Comparisons**

- **`Math.max(a, b, ...)`** → Returns **Largest Value** (_Coerces Strings to Numbers_)

  ```js
  Math.max(4, -67, "666"); // 666 (String → Number)
  ```

- **`Math.min(a, b, ...)`** → Returns **Smallest Value**
  ```js
  Math.min(4, -67, "666"); // -67
  ```

<br>

**Rounding Numbers**

- **`Math.round(x)`** → Rounds to the **Nearest Integer**.

  ```js
  Math.round(4.3); // 4
  Math.round(4.7); // 5
  Math.round(-4.5); // -4 (Round Toward +∞)
  ```

- **`.toFixed(digits)`** → Formats a Number with **Fixed Decimal Places** (_Returns a String_).

  ```js
  const pi = 3.14159;
  pi.toFixed(2); // "3.14"
  pi.toFixed(0); // "3"
  +pi.toFixed(3); // 3.142 (Use + to Convert to Number)

  // For Number Literals, Use ()
  (7.537).toFixed(2); // "7.54"
  ```

<br>

**Random Numbers**

- **`Math.random()`** → Returns a Random **Decimal** Between `0` (_Inclusive_) and `1` (_Exclusive_).

- Combine with **`Math.floor()`** to Get a Random **Integer**

  ```js
  Math.floor(Math.random() * 10); // 0 to 9
  ```

- Custom Function to Generate a Random Integer Between a **Range** (_Inclusive_):

  ```js
  const getRandomInteger = (min, max) =>
    Math.floor(Math.random() * (max - min + 1)) + min;
  ```

  > Omit the `+ 1` if You Want the `max` to Be **Exclusive**.

<br>

**Number Validation**

<div style="overflow-x: auto; max-width: 100%;">
  <table>
    <thead>
      <tr>
        <th>Check</th>
        <th><code>typeof</code></th>
        <th><code>Number.isFinite()</code></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>123</code></td>
        <td><code>"number"</code></td>
        <td style="text-align: center;"><code>true</code></td>
      </tr>
      <tr>
        <td><code>Infinity</code></td>
        <td><code>"number"</code></td>
        <td style="text-align: center;"><code>false</code></td>
      </tr>
      <tr>
        <td><code>NaN</code></td>
        <td><code>"number"</code></td>
        <td style="text-align: center;"><code>false</code></td>
      </tr>
      <tr>
        <td><code>"123"</code></td>
        <td><code>"string"</code></td>
        <td style="text-align: center;"><code>false</code></td>
      </tr>
    </tbody>
  </table>
</div>

<br>

> **Key Notes**:
>
> - `typeof` Checks the **Type**, Not the Validity → Even `NaN` and `Infinity` Return `"number"`
>
> - `Number.isFinite(value)` Returns `true` **ONLY for Real Finite Numbers**
>
> - Use `Number.isNaN(value)` for **NaN Detection**.

---

### 🔢 BigInt

**Special Numeric Type** for Extremely Large Integers (_Up to 2^53 - 1 Bits_)

Suffix the Number with `n` to Declare it as BigInt:

```js
const hugeNumber = 9007199254740991n;
const hugeFromString = BigInt("9007199254740991");
```

**Key Limitations**

- Can't Mix it with Regular Numbers, Use `BigInt()` to Convert them First.

  ```js
  10n + 5; // Invalid ❌
  10n + BigInt(5); // Valid ✅
  ```

- Can't Use `Number.method()` nor `Math.method()`

  ```js
  Math.sqrt(16n); // TypeError
  16n.toFixed(2); // TypeError
  ```

---

### 🧵 Strings

Is Zero or More Characters Written Inside Quotes or Backticks, Useful for Holding Data that Can be Represented in Text Form.

> **ALL String Methods** Produce and Return a **New String** WITHOUT Altering the Original One.

<br>

**Accessing & Inspection 🔓**

- Access String Characters By Referring the **Index Number**, Using `[<index>]` (_0-Based_).

- **`.at(<index>)`**: Similar to `[<index>]`, But Supports **Negative Indexing** (_Defaults to `0` if `index` is Omitted_).

- **`.length`**: Returns the Number of Characters in the String (_Whitespaces and Line Breaks Included_).

<br>

**Modify & Replace ✏️**

- **`toLowerCase()`** / **`toUpperCase()`**: Converts **ALL Characters** to Lowercase / Uppercase.

- **`.trim()`**: Removes **Whitespace** from **Both Ends** of the String.

- **`.replace("substring", "newSubstring")`**: Replaces the **First Occurrence** of `substring` with `newSubstring`

  - Use **`replaceAll()`** for **ALL Occurrences**.

<br>

**Extracting & Splitting 🪓**

- **`.split("separator")`**: Splits the String into an **Array of Substrings** Based on the `separator`.

  ```js
  const str = "Hello World";

  console.log(str.split());
  // Output: ["Hello World"]

  console.log(str.split(""));
  // Output: ["H", "e", "l", "l", "o", " ", "W", "o", "r", "l", "d"]

  console.log(str.split(" "));
  // Output: ["Hello", "World"]
  ```

- **`.slice(startPos, endPos)`**: Extracts a Substring from `startPos` (_Inclusive_) to `endPos` (_Exclusive_).

  - If `endPos` is Omitted, it Extracts till the **End of the String**.

<br>

**Checking & Searching 🔎**

- **`.includes("substring")`**: Checks if the String **Contains** the Given `substring` (_Returns `true` or `false`_).

- **`.startsWith("substring")`** / **`.endsWith("substring")`**: Checks if the String **Starts** / **Ends** with `substring` (_Returns `true` or `false`_).

- **`indexOf("substring")`** / **`lastIndexOf("substring")`**: Returns the **First** / **Last** Index of `substring` (_Returns `-1` if Not Found_).

<br>

**Padding & Formatting 🎭**

- **`padStart(n, "padStr")`** / **`padEnd(n, "padStr")`**: Pads the String with `padStr` at the **Start** / **End** Until Its Length Reaches `n`.

  - Defaults to **Whitespace** if `padStr` is Omitted.

  - Useful for Formatting **Phone Numbers**, **Credit Cards**, **Dates**, etc.

<br>

> Methods Return a **New String**, So They Can Be **Chained**.
>
> ```js
> const newStr = str.toLowerCase().trim().split(",");
> ```

---

### 🗃️ Arrays

Are Useful to Group Related Structured Data (_Where Order DOES Matter_) into One Variable.

```js
const friends = ["Abdellatif", "Eslam", "Khaled"];
```

**Arrays are Mutable** Because They're **Reference Types**

```js
friends[0] = "Kennany"; // Allowed ✅
```

The Variable Stores the **Memory Address** (_Pointing to the Heap_), NOT the Actual Data Itself.

<br>

But You Can't Reassign the Whole Array If it Was Declared with `const` (_As it's Equivalent to Assigning a New Memory Address_):

```js
friends = ["Mahmoud", "Marwan", "Emad"]; // Error (New Address) ❌
```

<br>

You CAN Store **Different Data Types** in **One Array**

```js
const Mohamed = ["Abdelghani", 22, true];
```

---

### 👔 Sets

An **Iterable** Similar to Array, But with **Two Key Differences**:

1. **ALL Items Are Unique** → Duplicates Are Automatically **Removed**.

2. **Order Is Irrelevant** → No Index-Based Access.

<br>

**Syntax**: `new Set(<iterable>)`

- Most Common Iterable: **Arrays** (_Works with **Strings** Too_).

<br>

**Primary Use Case**: Extracting Unique Values

```js
const staff = ["Waiter", "Chef", "Waiter", "Manager", "Chef", "Waiter"];

const rolesSet = new Set(staff);

console.log(rolesSet); // Set(3) {"Waiter", "Chef", "Manager"}
```

<br>

**Properties and Methods**

- **`.size`**: Returns the **Number of Unique Items** in the Set.

- **`.has(<item>)`**: Checks for Item Existence (_**Way Faster Than Arrays `O(1)`**_).

- **`.add(<item>)`**: Inserts a New Item (_Ignores Duplicates_).

- **`.delete(<item>)`**: Removes the Specified Item.

---

### 🛸 Objects

Used to Group **Unstructured Data** (_Order Doesn’t Matter_) as **`key: value` Pairs**.

```js
const person = {
  firstName: "Mohamed",
  ["last" + "Name"]: "Abdelghani",
  birthYear: 2002,
};
```

Each **Key** (_aka. **Property** or **Name**_) Points to a **Value** (_Which Can Be Any Form of **Expression**_).

<br>

**Defining Methods**

```js
// Traditional Approach
summary: function () {
  this.intro = `My Name is ${this.firstName + " " + this.lastName}, and I'm ${
    currentYear - this.birthYear
  } Years Old.`;
  return this.intro;
},

// ES6
summary() {
  this.intro = `My Name is ${this.firstName + " " + this.lastName}, and I'm ${
    currentYear - this.birthYear
  } Years Old.`;
  return this.intro;
},
```

<br>

**Accessing Properties and Methods**

- **Dot Notation** (_For Known Properties_):

  ```js
  person.firstName; // "Mohamed"
  person.summary(); // Calls method
  ```

- **Bracket Notation** (_Lets You Use **Expressions** as Keys_):

  ```js
  const key = "Name";
  person["first" + key]; // "Mohamed"
  person["last" + key]; // "Abdelghani"
  ```

---

### ❓ Optional Chaining (`?.`)

Safely Accesses **Nested Properties** / **Methods** by Checking if Each Reference Exists (_NOT `null` nor `undefined`_) Before Proceeding.

> Prevents Errors When Accessing Deeply Nested Data.

<br>

**With Properties**:

```js
// Without Optional Chaining
if (restaurant.openingDays.mon)
  console.log(restaurant.openingDays.mon.openingHours);
else console.log("closed");

// With Optional Chaining
const monOpened = restaurant.openingDays.mon?.openingHours ?? "closed";
console.log(monOpened); // "closed" if `mon` or `openingHours` is Missing
```

<br>

**With Methods**:

```js
// Checks if `orderPizza` Exists before Calling
restaurant.orderPizza?.("chicken", "ranch") ??
  console.log("Method doesn't Exist");
```

<br>

**With Arrays**:

```js
// Checks if `menu` Exists before Accessing
restaurant.menu?.[0] ?? console.log("Menu doesn't Exist");
```

<br>

> **Key Notes**:
>
> - **Short-Circuits** if `?.` Encounters `null`/`undefined`.
>
> - Often Paired with **Nullish Coalescing (`??`)** for Fallback Values.

---

### `this` Keyword ☝🏻

Special Variable that is Created for Every **Execution Context** (_Every Function_),

Takes the Value of (_Points to_) the **"Owner"** of the Function in Which the `this` Keyword is Used.

<br>

**Why Use `this`?**

- Keeps the Code **DRY** (_**D**on't **R**epeat **Y**ourself_).

- Avoids Hardcoding Object Names.

- Enables **Method Reuse** Across **Different Objects**.

<br>

**How `this` is Determined**

| **Context**              | **`this` Refers To**                                  |
| ------------------------ | ----------------------------------------------------- |
| **Object Method**        | The **Object** that Called the Method                 |
| **Simple Function Call** | `undefined` (_Strict Mode_) or `window` (_Otherwise_) |
| **Arrow Function**       | Inherits `this` from **Parent Scope**                 |
| **Event Listener**       | The **DOM Element** the Handler is Attached To        |

<br>

> **`this` is Dynamic**: Its Value is Determined When the Function is **Called**, NOT Where It's Written.

---

### 📞 `call()` Method

Explicitly Sets the Object the `this` Keyword Points to and **Immediately Invokes a Function Call**.

**Example Objects**

```js
const egyptAir = {
  airline: "Egypt Air",
  iatacode: "EA",
  bookings: [],
};

const lufthansa = {
  airline: "Lufthansa",
  iatacode: "LH",
  bookings: [],
};
```

<br>

**Shared Booking Function**

```js
const book = function (name, flightNum) {
  console.log(
    `${name} booked ${this.airline} flight ${this.iatacode}${flightNum}`
  );
  this.bookings.push({ flight: `${this.iatacode}${flightNum}`, name });
};
```

<br>

**Using `call()`**

```js
// Basic call()
book.call(egyptAir, "Mohamed Tamer", 712);
// Output: "Mohamed Tamer booked Egypt Air flight EA712"

// With Spread Operator
const flightData = ["Abdellatif Mostafa", 525];
book.call(egyptAir, ...flightData);
// Output: "Abdellatif Mostafa booked Egypt Air flight EA525"
```

> **Syntax**: `fn.call(obj, arg1, arg2, ...)`
>
> - `obj`: What `this` Should Reference.
>
> - `arg1, arg2`: `fn` Arguments.

---

### ⛓️ `bind()` Method

Returns a **New Function** with Permanently Bound `this` Value.

**Basic Binding**

```js
const bookEA = book.bind(egyptAir); // Always uses egyptAir as 'this'
bookEA("Mona Tamer", 712);
// Output: "Mona Tamer booked Egypt Air flight EA712"
```

<br>

**Event Listeners Example**

```js
egyptAir.planes = 10;
egyptAir.buyPlane = function () {
  this.planes++;
  console.log(`${this.airline} Now has ${this.planes} planes`);
};

// Without bind:
document.querySelector(".buy").addEventListener("click", egyptAir.buyPlane);
// this = DOM Element ❌

// With bind:
document
  .querySelector(".buy")
  .addEventListener("click", egyptAir.buyPlane.bind(egyptAir));
// this = egyptAir Object ✅
```

<br>

**Partial Application (_Presetting Arguments_)**

```js
const calcTax = (rate, value) => value + value * rate;

// Preset rate (22.5%)
const egyTax = calcTax.bind(null, 0.225);
console.log(egyTax(1000)); // 1225 (1000 + 225)
```

<br>

**Key Differences**

- **`call()`** → **Immediate Execution** with Custom `this`

- **`bind()`** → **Returns New Function** with Bound `this`

<br>

> **Important Notes**:
>
> - Pass `null` as First Argument when `this` Context is Irrelevant.
>
> - Bound Arguments Become **Permanent Defaults** (_Cannot be Overridden_).
>
> - Original Function Remains Unchanged.
>
> - Common Use Case: **Event Handlers** where `this` Gets Lost.

---

### 🗺️ Maps

Allows Storing Data in **`{key => value}`** Pairs (_Similar to Objects_), But **Faster** and Keys Can be of **Any Type** (_Not Just Strings_).

**Declaring a Map**

```js
const rest = new Map();
```

**Declaring and Initializing**

```js
const rest = new Map([
  ["Name", "El Sharkawy"],
  [true, "Order Delivered ✅"],
  [false, "Order on its Way 🚚"],
]);
```

**Properties and Methods**

- **`.set(<key>, <value>)`**: Adds a **`{key => value}`** Pair to the Map.

  ```js
  rest.set("Telephone", 24011291);
  ```

  > Returns the **Updated Map**, Allowing **Chaining**:
  >
  > ```js
  > rest.set(1, "16 Haram St.").set(2, "21 King Faisal St.");
  > ```
  >
  > **Keys are Unique** → Reusing the Same Key **Overrides** the Previous Value.

- **`.get(<key>)`**: Retrieves the **Value** Associated with `<key>`.

- **`.size`**: Returns the **Number of Entries** in the Map.

- **`.delete(<key>)`**: Removes the Entry with the Specified `<key>`.

---

<img src="https://i.postimg.cc/YSKNP5vj/Picsart-25-05-21-18-57-35-712.png" style="max-width: 100%; display: block;">

---

### 💥 Destructuring

Unpacks **Iterables** (_Arrays, Strings, Maps, Sets_) Elements into Variables in a Single Line.

```js
const arr = [1, 2, 3];

// Traditional Approach
const first = arr[0];
const second = arr[1];

// Modern Equivalent
const [first, second] = arr;
console.log(first, second); // 1 2
```

<br>

**Skipping Items** (_Using Commas_)

```js
const [one, , three] = arr;
console.log(one, three); // 1 3
```

<br>

**Default Values** (_For Unknown Array Lengths_)

```js
const [x = -1, y = -1, z = -1] = [8, 9];
console.log(x, y, z); // 8 9 -1
```

<br>

**Nested Arrays**

```js
const nested = [1, 2, [3, 4]];
const [a, , [b, c]] = nested;
console.log(a, b, c); // 1 3 4
```

<br>

**Variable Swapping**

```js
let one = 1,
  two = 2;
[one, two] = [two, one]; // No Temp Variable Needed
console.log(one, two); // 2 1
```

<br>

**Returning Multiple Values from Functions**

```js
function getUser() {
  return ["John", "Doe", 30];
}

const [firstName, lastName, age] = getUser();
console.log(`${firstName} ${lastName}, Age: ${age}`);
// "John Doe, Age: 30"
```

---

### 👾 Object Destructuring

Extracts Properties from Objects into Variables (_Ideal for API Data Handling_).

**Basic Syntax**

```js
const { property1, property2 } = object;
```

<br>

**Example Object**

```js
const pizzaRestaurant = {
  name: "Mario's Pizzeria",
  location: "123 Pizza Street, Napoli",
  menu: {
    margherita: { basePrice: 8, toppings: ["tomato", "mozzarella", "basil"] },
    pepperoni: {
      basePrice: 10,
      toppings: ["tomato", "mozzarella", "pepperoni"],
    },
    veggie: {
      basePrice: 9,
      toppings: ["tomato", "mozzarella", "bell peppers", "mushrooms"],
    },
  },
};
```

<br>

**Basic Extraction**

Extracts by Matching the Exact Property Name (_Order Doesn't Matter_)

```js
const { name, menu, location } = pizzaRestaurant;
console.log(name, location, menu.margherita);
// Output: "Mario's Pizzeria", "123 Pizza Street, Napoli", { basePrice: 8, toppings: [...] }
```

<br>

**Renaming Variables**

```js
const { name: restaurantName, location: restaurantAddress } = pizzaRestaurant;
console.log(restaurantName, restaurantAddress);
// Output: "Mario's Pizzeria", "123 Pizza Street, Napoli"
```

<br>

**Default Values**

```js
const { name: restaurantName = "Unnamed Restaurant", rating = 5 } =
  pizzaRestaurant;
// Output: "Mario's Pizzeria", 5 (default since rating doesn't exist)
```

<br>

**Nested Destructuring**

```js
const {
  menu: {
    margherita: { basePrice },
  },
} = pizzaRestaurant;
console.log(`Margherita costs $${basePrice}`);
// Output: "Margherita costs $8"

// Alternative: Multiple levels
const {
  menu: {
    margherita: { basePrice: margheritaPrice, toppings: margheritaToppings },
  },
} = pizzaRestaurant;
```

<br>

**Mutating Variables**:

```js
let a = 10,
  b = 20;
const obj = { a: 100, b: 200 };

// Requires Parentheses (Without them, JavaScript Treats {} as a Block)
({ a, b } = obj);
console.log(a, b); // 100 200
```

<br>

**Function Parameters**

```js
function printOrder({ pizza, quantity, address, time = "ASAP" }) {
  console.log(`Order: ${quantity}x ${pizza} to ${address} by ${time}`);
}

printOrder({
  pizza: "pepperoni",
  quantity: 3,
  address: "456 Pizza Lane",
});
// Output: "Order: 3x pepperoni to 456 Pizza Lane by ASAP"
```

<br>

**Key Advantages**

- Eliminates Need for `object.property` Repetition.

- Makes Function Parameters **Order-Independent**.

- Provides Clean Default Value Handling.

- Works Seamlessly with Nested Data.

- Enables Cleaner **API Response Handling**.

---

### 🖐🏻 The Spread Operator (`...`)

Expands **Iterables** and **Object Properties** into Individual Elements / Properties.

**Expands Into Comma-Separated Values**

```js
const arr = [1, 2, 3];

// Traditional Approach
console.log(arr[0], arr[1], arr[2]); // 1 2 3

// Modern Equivalent
console.log(...arr); // 1 2 3
```

> Works Anywhere **Multiple Values Are Expected**:
>
> - Passing **Function Arguments**
>
> - Building New **Arrays** / **Objects**

<br>

**Creates Shallow Copies** (_No Reference Sharing_)

```js
// Reference Assignment
const arr = [1, 2];
const newArr = arr;
newArr.push(3);
console.log(arr); // [1, 2, 3] (Original Changed!)

// Shallow Copy
const arr = [1, 2];
const newArr = [...arr, 3];
console.log(arr); // [1, 2] (Original Unchanged)
```

<br>

**Merges Arrays / Objects Easily**

```js
// Arrays
const parts = ["shoulders", "knees"];
const body = ["head", ...parts, "toes"]; // ['head', 'shoulders', 'knees', 'toes']

// Objects
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const merged = { ...obj1, ...obj2 }; // {a: 1, b: 2, c: 3, d: 4}
```

---

### 🧳 The Rest Parameter (`...`)

Similar to the Spread Operator, But Performs the **Opposite Function** (_Compresses Multiple Elements into a **Single Array**_).

**Used With Destructuring**

```js
const menu = ["Pizza", "Spaghetti", "Ravioli", "Lasagna"];

const [menuItem1, menuItem2, ...others] = menu;

console.log(others); // ["Ravioli", "Lasagna"]
```

> **Must Appear Last** in Destructuring Pattern.
>
> **Excludes Skipped Items**:
>
> ```js
> const [Item1, , Item3, ...others2] = menu;
> console.log(others2); // ["Lasagna"] (Ravioli was skipped)
> ```

<br>

**Collects Function Arguments**

```js
const add = function (...numbers) {
  let sum = 0;
  for (let i = 0; i < numbers.length; i++) sum += numbers[i];
  return sum;
};

// Accepts Any Number of Arguments
const x = add(1, 2); // 3
const y = add(1, 2, 3, 4); // 10
```

> **Works With Spread Operator** for Array Input:
>
> ```js
> const x = [27, 3, 5];
> console.log(add(...x)); // 35
> ```

---

### ➰ `for...of` Loop

Iterates Over **Iterables** with Clean Syntax.

**Basic Array Iteration**

```js
const arr = [1, 2, 3];
for (const item of arr) console.log(item); // 1 2 3
```

**With Index Using `.entries()`**

```js
const menu = ["Pizza", "Pasta", "Salad"];
for (const [i, el] of menu.entries()) {
  console.log(`Item No.${i}: ${el}`);
}
// Output:
// Item No.0: Pizza
// Item No.1: Pasta
// Item No.2: Salad
```

<br>

**Iterating Objects**

- **Keys**: `Object.keys(<object>)`

- **Values**: `Object.values(<object>)`

- **Both**: `Object.entries(<object>)`

  ```js
  const workingDays = {
    sunday: { open: 8, close: 20 },
    friday: { open: 15, close: 24 },
  };

  for (const [day, { open, close }] of Object.entries(workingDays)) {
    console.log(`On ${day}, we open at ${open} and close at ${close}`);
  }
  // Output:
  // On sunday, we open at 8 and close at 20
  // On friday, we open at 15 and close at 24
  ```

<br>

**Key Notes**

- Works with **Arrays**, **Strings**, **Maps**, and **Sets**

- `.entries()` Returns an **Array of `[ key/index, value ]` Pairs**

- **Does NOT Work with Plain Objects** (_Use `Object.method()` Instead_)

---

### ➿ `.forEach()` Loop

Executes a **Callback Function** for Each Element in **Iterable Collections** (_Array, Set, Map, NodeList_).

**Basic Syntax**

```js
arr.forEach((currentElement, index, originalArray) => {
  // Function body
});
```

<br>

**Comparison with `for...of`**

```js
const alphabet = ["a", "b", "c", "d", "e"];

// Using for...of
for (const [i, char] of alphabet.entries()) {
  console.log(`Char${i + 1}: ${char}`);
}

// Equivalent forEach
alphabet.foreach((char, i) => {
  console.log(`Char${i + 1}: ${char}`);
});
```

> **Requires Conversion** (_`Array.from(iterable)` or `[...iterable]`_) for Other Iterables (_HTMLCollection, String, Object_).
>
> ```js
> // HTMLCollection
> [...document.getElementsByClassName('btn')].forEach(el => ...);
>
> // String
> Array.from("hello").forEach(char => ...);
>
> // Object (3 Ways)
> Object.entries(obj).forEach(([key, value]) => ...); // Key + Value
> Object.keys(obj).forEach(key => ...);    // Keys Only
> Object.values(obj).forEach(value => ...); // Values Only
> ```

<br>

**Key Limitations**

- **No `break` / `continue`** Statements.

- **Not Chainable** Does NOT Return Anything Useful.

---

### 🛠️ Array Methods

<header style="font-size: 17px; margin-block-end: 10px"><b>Getting Array's Length</b></header>

- **`.length` Property**: Returns the **Number of Items** in the Array.

<br>

<header style="font-size: 17px; margin-block-end: 10px"><b>Accessing Array Elements</b></header>

- By Referring the **Index Number**, Using **`[<index>]`** (_0-Based_).

  ```js
  console.log(friends[0]); // First Friend ("Abdellatif")
  ```

- **`.at(<index>)`**: Works the Same as `[<index>]`, But Also Supports **Negative Indexing**.

  ```js
  console.log(friends.at(-1)); // Returns "Khaled" (Last Element)
  ```

<br>

<header style="font-size: 17px; margin-block-end: 10px"><b>Position Finding</b></header>

- **`.indexOf(<value>)`**:

  - Finds **Primitive Value's Index**.

  - Returns `-1` if Not Found.

    ```js
    ["a", "b"].indexOf("b"); // 1
    ```

- **`.findIndex(callback)`**:

  - Finds Index via **Condition**.

  - Returns `-1` if No Match.

  - Handles Complex Logic.

    ```js
    const idx = users.findIndex((u) => u.name === "Alice");
    ```

<br>

<header style="font-size: 17px; margin-block-end: 10px"><b>Existence Checking</b></header>

**Value-Based**

- **`.includes(<value>)`**:

  - Checks if **Primitive Value** Exists.

  - Returns `true`/`false`.

  - Best for Simple Values (_Numbers, Strings_).

    ```js
    [1, 2, 3].includes(2); // true
    ```

**Condition-Based**

- **`.some(callback)`**:

  - Returns `true` if **At Least One** Element Satisfies the Condition.

  - Short-Circuits on First Match.

    ```js
    [1, 2, 3].some((n) => n > 2); // true
    ```

- **`.every(callback)`**:

  - Returns `true` **Only If ALL** Elements Satisfy the Condition.

  - Short-Circuits on First Failure.

    ```js
    [1, 2, 3].every((n) => n < 5); // true
    ```

<br>
<br>

<header style="font-size: 17px; margin-block-end: 10px"><b>Non-Mutating Methods (<i>Return a/an...</i>)</b></header>

**Array Element**

- **`.find(callback)`**:

  - Checks for **Complex Conditions**

  - Returns **First Matching Element** (_`undefined` if None Found_)

  - Best for Objects or Custom Logic

    ```js
    const user = users.find((u) => u.age > 18);
    ```

<br>

**New Array**

- **`Array.from(arrayLike, mapFn)`**: Creates a **New Array** from Any **Array-Like** or **Iterable** Object, with Optional Mapping.

  ```js
  // Create Array of 7 Zeros
  const zeros = Array.from({ length: 7 }, () => 0); // [0, 0, 0, 0, 0, 0, 0]

  // Create Sequence 1-7 Through Mapping
  const oneTwoThree = Array.from({ length: 7 }, (_, i) => i + 1); // [1, 2, 3, 4, 5, 6, 7]
  ```

  > **Key Features**:
  >
  > - **Converts Array-Like Objects**:
  >
  >   ```js
  >   // NodeList → Array
  >   const buttons = Array.from(document.querySelectorAll("button"));
  >   ```
  >
  > - **Built-in Mapping** (More Efficient Than Separate `.map()`):
  >   ```js
  >   // Convert NodeList and Process in One Step
  >   const movsUI = Array.from(
  >     document.querySelectorAll(".movement__value"),
  >     (el) => Number(el.textContent.slice(0, -1))
  >   );
  >   ```

  <br>

- **`.slice(startPos, endPos)`**: Extracts and Returns a **New Sub-Array** from `startPos` (_Inclusive_) to `endPos` (_Exclusive_).

  ```js
  const fruits = ["🍎", "🍌", "🍊", "🍇", "🍓"];

  console.log(fruits.slice(1, 3)); // ['🍌', '🍊']
  console.log(fruits.slice(-2)); // ['🍇', '🍓']
  ```

  > **Creates a Shallow Copy** (_NO Reference Sharing_) When Used Without Arguments
  >
  > ```js
  > const fruitsCopy = fruits.slice(); // [':apple:', ':banana:', ':tangerine:', ':grapes:', ':strawberry:']
  > ```
  >
  > Faster than the Spread Operator (`...`) but Works with Arrays ONLY.

  <br>

- **`flat()`**: Returns a New Array Where the Nested Array Items are Flattened.

  ```js
  const arr = [[1, 2, 3], [5, 6], 7, [8]];
  const flatArr = arr.flat(); // [1, 2, 3, 4, 5, 6, 7, 8]

  const arrDeep = [[1, [2, 3]], [4, [5], 6], 7, [8]];
  const arrDeepFlat = arrDeep.flat(Infinity); // [1, 2, 3, 4, 5, 6, 7, 8]
  ```

  > **Parameter**
  >
  > `depth` (_Optional_): Specifies How Deep the Flattening Should Occur (_Defaults to `1` when Omitted_).

<br>

**New String**

- **`.join("connector")`**: Returns and Combines ALL Array Elements into a **Single String**, Joined by the `connector` (_Defaults to `,` when `connector` is Omitted_).

<br>
<br>

<header style="font-size: 17px; margin-block-end: 10px"><b>Mutating Methods (<i>Changes the Original Array</i>)</b></header>

**Adding Elements** (_Returns the New Array's `length`_)

- **`.push(item1, item2, ...)`**: Adds an Item (_or More_) at the **End** of the Array.

- **`.unshift(<expression>, <expression>, ...)`**: Adds an Item (_or More_) at the **Beginning** of the Array.

<br>

**Removing Elements** (_Returns the Removed Item_)

- **`.pop()`**: Removes The **Last** Item in the Array.

- **`.shift()`**: Removes the **First** Item in the Array.

<br>

**Advanced Modifications**

- **`.splice(startIndex, deleteCount, item1, item2, ...)`**: Removes, Replaces, or Inserts Item(s) at Any Position.

  ```js
  let colors = ["Red", "Green", "Blue", "Yellow"];

  // Case 1: Delete ALL elements Starting from Index 2
  colors.splice(2); // Removes 'Blue', 'Yellow'
  console.log(colors); // ['Red', 'Green']

  // Case 2: Delete 2 Elements Starting at Index 1
  colors = ["Red", "Green", "Blue", "Yellow"];
  colors.splice(1, 2); // Removes 'Green', 'Blue'
  console.log(colors); // ['Red', 'Yellow']

  // Case 3: Replace 1 Element at the Last Index
  colors.splice(-1, 1, "Purple", "Pink");
  console.log(colors); // ['Red', 'Purple', 'Pink']

  // Case 4: Insert Without Deleting `deleteCount = 0`
  colors.splice(1, 0, "Blue");
  console.log(colors); // ['Red', 'Blue', 'Purple', 'Pink']
  ```

  > **Key Behaviors**:
  >
  > - Omitting `deleteCount` → Deletes **ALL Elements** from `startIndex` till the End.
  >
  > - Can't Chain it as it Returns the Removed Items.

<br>

**Reordering Elements**

- **`.reverse()`**: Reverses Array Elements **In Place**:

  ```js
  const numbers = [7, 1, 2];
  numbers.reverse(); // [2, 1, 7]
  ```

- **`.sort()`**: Sorts Strings in **Ascending** Order (_Default Behavior_).

  ```js
  const names = ["Zoe", "Adam", "Mona"];
  names.sort(); // ['Adam', 'Mona', 'Zoe']
  ```

- **Custom `sort(compareFn)`**

  - **Strings in Descending Order**:

    ```js
    names.sort((a, b) => b.localeCompare(a)); // ['Zoe', 'Mona', 'Adam']
    ```

  - **Numbers in Ascending Order**:

    ```js
    const numbers = [10, 5, 80];
    numbers.sort((a, b) => a - b); // [5, 10, 80]
    ```

  - **Numbers in Descending Order**:

    ```js
    numbers.sort((a, b) => b - a); // [80, 10, 5]
    ```

  - **Practical Example**:

    ```js
    const products = [
      { name: "Laptop", price: 1000 },
      { name: "Phone", price: 500 },
      { name: "Tablet", price: 800 },
    ];

    // Sort by Price (Low to High)
    products.sort((a, b) => a.price - b.price);
    ```

    > To Sort the Elements in an Array Without Mutating the Original One, Use **`.toSorted(compareFn)`**.

---

### 📊 Data Transformation Methods

**`.map(callback)`**: Applies a Callback on ALL **Array** Elements and **Returns** the **Newly Made Array**.

```js
const units = [1, 2, 3];
const tens = units.map((num) => num * 10); // [10, 20, 30]
```

> **`flatMap(callback)`**: Combines `map().flat()` in One Method (_That's Better in Performance_) **For Arrays** BUT Can Go ONLY `1` Level Deep

<br>

**`.filter(callback)`**: Returns a **New Filtered Array** Containing Elements that **Passed a Certain Condition** (_Only Keeps Items Where the Callback Function Returns `true`_).

```js
const pets = [1, 2, 3, 4, 5];
const adultPets = pets.filter((age) => age >= 3); // [3, 4, 5]
```

<br>

**`.reduce()`**: Boils ALL Array Elements Down to **One Single Value** Through **Accumulation**.

```js
const numbers = [1, 2, 3, 4];

// Sum Calculation
const sum = numbers.reduce((acc, num) => acc + num, 0); // 10

// Max value
const max = numbers.reduce((acc, num) => (acc > num ? acc : num), -Infinity); // 4

// Counting Occurrences
const fruits = ["apple", "banana", "apple", "orange", "banana", "apple"];
const count = fruits.reduce((acc, fruit) => {
  acc[fruit] = (acc[fruit] || 0) + 1;
  return acc;
}, {}); // { apple: 3, banana: 2, orange: 1 }
```

**Syntax**: `.reduce( callback( accumulator, currentElement, index, array ), accumulatorInitialValue )`

<br>

> ALL Data Transformation Methods **Preserve** the Original Array.
>
> NO `break`/`continue` Statements.

---

### 🏛️ Object Oriented Programming (_OOP_)

Enables Writing **Clean**, **DRY**, and **Organized** Code Through 4 Core Principles:

- **Encapsulation**: Helps **Hiding the Data** (_Protecting it_), via Private Fields and Methods.

- **Abstraction**: Helps **Hiding the Implementation** (_Simplifying Complexity_), and Exposing Essentials ONLY.

- **Inheritance**: Allows **Reusing Properties and Methods** of Another Class (_Parent_), Avoiding Redundancy.

- **Polymorphism**: A Child Can **Override** its Parent's **Inherited Methods**.

<br>

<img src ="https://i.postimg.cc/76C0LxBD/Picsart-25-05-31-00-18-17-310.png" style="display: block; max-width: 100%">

<br>

> **PascalCase** is the **Convention Way** of Writing JavaScript Class Names. 🌟

<br>

**Key Notes**

- **`extends`**: Sets Up a **Prototypal Inheritance Chain** between Classes.

  ```js
  // Under the Hood
  Student.prototype = Object.create(Person.prototype);
  Student.prototype.constructor = Student;
  ```

- **`super()`**: Calls Parent Constructor (_Avoids Redundancy_)

  ```js
  // Under the Hood
  Parent.call(this, prop1, prop2, ...);
  ```

  > Omit `constructor()` **in Child Class** If:
  >
  > - Child Properties have the **Same Name and Count** as the Parent's.
  >
  > - NOT Adding New Properties.

---

### 🗓️ Date Handling

The **`new Date()`** Object in JavaScript Lets you Work with Dates and Times.

**Creating Dates**

```js
// Get the Current Date
const now = new Date();

// YYYY, MM, DD, hh, mm, ss, ms
const birthdate = new Date(2002, 10, 12, 18);
// NOTE: Month is 0-Based (10 = November)

// Using a Date String (Not Reliable - Browser Dependant)
const moonLanding = new Date("July 20, 69 20:17:40 GMT+00:00");

// Using an ISOString (Reliable - ALWAYS Use this Format)
const isoDate = new Date("2037-11-19T15:23:00.000Z");

// Milliseconds Passed Since 1970 Jan 01 (Unix Timestamp)
const milliDate = new Date(86400000);

// Current Timestamp (Milliseconds Since Unix Epoch)
const nowMilli = Date.now(); // Static Method, NO 'new' Needed
```

<br>

**Date Components**

| Method           | Range               | Example Output |
| ---------------- | ------------------- | -------------- |
| `.getFullYear()` | 4-digit             | 2025           |
| `.getMonth()`    | 0-11 (_Zero-Based_) | 5 (_June_)     |
| `.getDate()`     | 1-31                | 10             |
| `.getDay()`      | 0-6 (_Sun-Sat_)     | 2 (_Tuesday_)  |
| `.getHours()`    | 0-23                | 14             |
| `.getMinutes()`  | 0-59                | 30             |
| `.getSeconds()`  | 0-59                | 25             |

<br>

```js
const today = new Date();
console.log(
  `Today is ${today.getDate()}/${today.getMonth() + 1}/${today.getFullYear()}`
);
// Output: "Today is 10/6/2025" (Remember to +1 for month!)
```

<br>

**Storage & Conversion**

- **`.toISOString()`** → Converts the Date to a Reliable Format (_for Storage_).

- **`.getTime()`** → Stores the Number of Milliseconds Passed Since the Unix Time and the Given Date (_for Calculations_).

<br>

**Practical Example**

```js
// Age Calculation Example
const birthDate = new Date(2002, 10, 12);
const age = new Date().getFullYear() - birthDate.getFullYear();

// Day Difference Calculator
const daysBetween = (date1, date2) =>
  Math.abs(date2 - date1) / (1000 * 60 * 60 * 24);
```

---

### 🌍 Internalization (_`Intl`_)

Used to Make Dates and Numbers Generic According to the User's Location (_Essential for Global Applications_).

<header style="font-size: 17px; margin-block-end: 10px"><b>Date Formatting</b></header>

**Basic Syntax**

```js
new Intl.DateTimeFormat("localeStr", options).format(date);
```

**`options` (_Optional_)**: An Object to Specify Which Date Components to be Shown and How:

```js
const options = {
  year: "numeric", // 2002
  month: "short", // Nov
  weekday: "long", // Tuesday
  day: "numeric", // 7
  hour: "2-digit", // 06
  hour12: true, // 06 AM
  timeZone: "UTC", // Specific Timezone
};

const date = new Date();
const formatter = new Intl.DateTimeFormat("en-US", options);
console.log(formatter.format(date)); // "Tuesday, Jun 10, 2025 at 02:30 PM"
```

<br>

**Date Options Reference**

<div style="max-width: 100%; overflow-x: auto">
  <table>
    <thead>
      <tr>
        <th>Option</th>
        <th>Values</th>
        <th>Example Output</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="text-align: center; vertical-align: middle;" rowspan="2"><code>year</code></td>
        <td><code>"numeric"</code></td>
        <td><code>2025</code></td>
      </tr>
      <tr>
        <td><code>"2-digit"</code></td>
        <td><code>25</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle;" rowspan="4"><code>month</code></td>
        <td><code>"numeric"</code></td>
        <td><code>9</code></td>
      </tr>
      <tr>
        <td><code>"2-digit"</code></td>
        <td><code>09</code></td>
      </tr>
      <tr>
        <td><code>"short"</code></td>
        <td><code>Oct</code></td>
      </tr>
      <tr>
        <td><code>"long"</code></td>
        <td><code>October</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle;" rowspan="2"><code>weekday</code></td>
        <td><code>"short"</code></td>
        <td><code>Tue</code></td>
      </tr>
      <tr>
        <td><code>"long"</code></td>
        <td><code>Tuesday</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle;"><code>day</code></td>
        <td><code>"numeric"</code> / <code>"2-digit"</code></td>
        <td><code>7</code> / <code>07</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle;"><code>hour</code></td>
        <td><code>"numeric"</code> / <code>"2-digit"</code></td>
        <td><code>8</code> / <code>08</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle;"><code>minute</code></td>
        <td><code>"numeric"</code> / <code>"2-digit"</code></td>
        <td><code>5</code> / <code>05</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle;"><code>second</code></td>
        <td><code>"numeric"</code> / <code>"2-digit"</code></td>
        <td><code>9</code> / <code>09</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle;"><code>hour12</code></td>
        <td><code>true</code> / <code>false</code></td>
        <td><code>8 AM</code> / <code>08:00</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle;"><code>timeZone</code></td>
        <td>e.g., <code>"UTC"</code>, <code>"Africa/Cairo"</code></td>
        <td>Adjusted Output</td>
      </tr>
    </tbody>
  </table>
</div>

<br>

<header style="font-size: 17px; margin-block-end: 10px"><b>Number Formatting</b></header>

**Basic Syntax**

```js
new Intl.NumberFormat("localStr", options).format(num);
```

**`options` (_Optional_)**: An Object to Apply Custom Number Formatting.

```js
const options = {
  style: "currency",
  currency: "EUR",
};

const price = 1234.56;
const formatter = new Intl.NumberFormat("de-DE", options);
console.log(formatter.format(price)); // "1.234,56 €"
```

<br>

**Number Options Reference**

<div style="max-width: 100%; overflow-x: auto">
  <table>
    <thead>
      <tr>
        <th style="text-align: left;">Option</th>
        <th>Values</th>
        <th>Example Output</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td style="text-align: center; vertical-align: middle" rowspan="3">
          <code>style</code>
        </td>
        <td><code>"decimal"</code></td>
        <td><code>1,234.56</code></td>
      </tr>
      <tr>
        <td><code>"percent"</code></td>
        <td><code>75%</code></td>
      </tr>
      <tr>
        <td><code>"currency"</code></td>
        <td><code>$1,234.56</code> (<i>Depends on <code>currency</code></i>)</td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle">
          <code>currency</code>
        </td>
        <td>
          <code>"USD"</code>, <code>"EUR"</code>, <code>"EGP"</code>, <code>"JPY"</code>, <code>"INR"</code>
        </td>
        <td>
          <code>$</code>, <code>€</code>, <code>ج.م</code>, <code>¥</code>, <code>₹</code>
        </td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle" rowspan="3">
          <code>currencyDisplay</code>
        </td>
        <td><code>"symbol"</code></td>
        <td><code>$1,234.00</code></td>
      </tr>
      <tr>
        <td><code>"code"</code></td>
        <td><code>USD 1,234.00</code></td>
      </tr>
      <tr>
        <td><code>"name"</code></td>
        <td><code>1,234.00 US dollars</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle" rowspan="4">
          <code>unit</code>
        </td>
        <td><code>"kilometer-per-hour"</code></td>
        <td><code>100 km/h</code></td>
      </tr>
      <tr>
        <td><code>"celsius"</code></td>
        <td><code>25°C</code></td>
      </tr>
      <tr>
        <td><code>"liter"</code></td>
        <td><code>3.5 L</code></td>
      </tr>
      <tr>
        <td><code>"byte"</code></td>
        <td><code>512 B</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle">
          <code>unitDisplay</code>
        </td>
        <td>
          <code>"short"</code>, <code>"long"</code>, <code>"narrow"</code>
        </td>
        <td>
          <code>100 km/h</code> / <code>100 kilometers per hour</code> / <code>100km/h</code>
        </td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle">
          <code>minimumFractionDigits</code> /
          <code>maximumFractionDigits</code>
        </td>
        <td><code>0</code>, <code>1</code>, <code>2</code>, ...</td>
        <td><code>2</code>, <code>1.5</code>, <code>1.00</code></td>
      </tr>
      <tr>
        <td style="text-align: center; vertical-align: middle">
          <code>useGrouping</code>
        </td>
        <td><code>true</code> / <code>false</code></td>
        <td><code>1,000</code> / <code>1000</code></td>
      </tr>
    </tbody>
  </table>
</div>

<br>

**Locale Strings**

The Language-Region Code (_BCP 47 Language Tags_):

- **Common Codes**:
  `en-US` (_English/US_),
  `ar-EG` (_Arabic/Egypt_),
  `es-MX` (_Spanish/Mexico_),
  [Complete List of Language Codes](http://www.lingoes.net/en/translator/langcode.htm)

<br>

- **Dynamic Locale Detection**:

  ```js
  const locale = navigator.language;
  ```

---

### ⏰ Timers

The `window` Object Provides **Two Key Methods** for Scheduling Code Execution:

**`setTimeout()`**  
Executes a Code Block **Once** After a Specified Delay (_Non-Blocking_).

**`setInterval()`**  
Executes a Code Block **Repeatedly** with a **Fixed Delay** Between Calls.

> Does **NOT** Run Immediately — it Waits for the First Delay before Firing. ⚠️

<br>

**Basic Syntax**

- **`setTimeout(callback, delay, arg1, arg2, ...)`**

  - **`callback`**: The Code Block / Function to be Executed.

  - **`delay`**: Time in Milliseconds (_1000ms = 1s_).

  - **`arg1, arg2`** (_Optional_): Arguments Passed to `callback`.

<br>

- **`setInterval()`** Shares the Same Syntax.

<br>

**Simple Delay**

```js
setTimeout(() => {
  console.log("Hello After 5s");
}, 5000);
```

<br>

**With Arguments**

```js
setTimeout(
  (name, age) => {
    console.log(`${name} is ${age} years old`); // "Sarah is 28 years old"
  },
  5000,
  "Sarah",
  28
);
```

<br>

**Cancellation**

```js
// setTimeout()
const timerID = setTimeout(() => {}, 3000);
clearTimeout(timerID); // Aborts Execution

// setInterval()
const clock = setInterval(() => {}, 1000);
setTimeout(() => clearInterval(clock), 5000); // Stops After 5s
```

<br>

**Practical Implementation** (_Auto-Logout Countdown_)

```js
let currTimer; // Track Active Timer

const startLogoutCounter = () => {
  let time = 5 * 60; // 5 Minutes (in seconds)

  const tick = () => {
    const min = String(Math.floor(time / 60)).padStart(2, "0");
    const sec = String(time % 60).padStart(2, "0");

    // Update UI
    labelTimer.textContent = `${min}:${sec}`;

    // Logout When Time Expires
    if (!time) {
      clearInterval(timer);
      logOut();
    }

    time--;
  };

  tick(); // Immediate First Run
  timer = setInterval(tick, 1000); // Repeat Every Second
  return timer;
};

const login = () => {
  // Login Logic

  // Reset Existing Timer & Start a New One
  if (currTimer) clearInterval(currTimer);
  currTimer = startLogoutCounter();
};
```

<br>

> **Key Notes**:
>
> - **`padStart(2, "0")`** Ensures Two-Digit Display (_e.g., `05:09`_).
>
> - **Immediate `tick()` Call** Avoids 1s Delay Before First Update.
>
> - **`clearInterval()`** is Critical to Prevent Memory Leaks.

---

### 🤹🏻‍♂️ Async/Await & Promises

**Modern Solution** for **Callback Hell** → Enables **Linear-Looking**, Easy-to-Read Asynchronous Code.

```js
// Helper Function to Simulate Waiting Time
const wait = (seconds) =>
  new Promise((resolve) => setTimeout(resolve, seconds * 1000));

// Async Function to Simulate Ordering Pizza
const orderPizza = async () => {
  try {
    console.log("Calling the Pizza Place... 📞");

    const pizzaOrder = await new Promise((resolve, reject) => {
      const success = Math.random() > 0.2; // 80% Chance it's Successful

      setTimeout(() => {
        if (success) resolve("Pizza is Ready! 🍕");
        else reject(new Error("Pizza Shop Messed Up the Order 🚫"));
      }, 2000);
    });

    console.log(pizzaOrder); // "Pizza is Ready! 🍕"
    console.log("Waiting for Delivery... 🏠");
    await wait(1);

    const delivered = await fetchPizza(); // Pretend We're Calling an API to Track Delivery
    console.log(`Delivered: ${delivered.name} ✅`);
  } catch (err) {
    console.error(`Error: ${err.message} ❌`);
  } finally {
    console.log("Back to Watching your Show Regardless 🍿");
  }
};

// Simulated Fetch Function
const fetchPizza = async () => {
  const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");
  if (!response.ok) throw new Error("Delivery Tracking Failed! 🥴");
  const data = await response.json();
  return data;
};

// Call the Async Function
orderPizza();
```

**Core Concepts**

- **`async` Keyword** → Marks the Function and Executes it Asynchronously Allowing the Usage of `await`.

  > Functions Marked with `async` **Returns a Promise** (_Even if you Return a non-Promise Value_).

- **`await`** → Pauses the Asynchronous Code Execution till the Following Promise is **Settled** (_Returns the **Fulfilled Response**_).

- **`new Promise(fn(resolve, reject))`** → Creates a Promise Manually. Takes One Executor Function with Two Arguments:

  - **`resolve`**: Call this to Fulfill the Promise.

  - **`reject`**: Call this to Reject it.

- **`try...catch` Statement** → Code Block(s) to be Executed when the Promise is Fulfilled/Rejected.

- **`finally` Block** → Code to be ALWAYS Executed Regardless the Promise is Fulfilled or Not.

- **`throw new Error("msg")`** → Rejects the Promise Immediately (_to be Handled in `catch`_).

  > It's Best to ALWAYS Handle Errors and Promise Rejections. 🌟

- **`fetch("url")`** → Makes an HTTP Request (_Returns a **Promise**_).

- **`.json()`** → Parses the JSON Response Body to a **JavaScript Object** (_Returns a **Promise**_).

<br>

**Promisification**

Converting **Callback-Based** Asynchronous Behavior into **Promise-Based** One.

```js
// Promisifying setTimeout()
const wait = function (seconds) {
  return new Promise((resolve) => setTimeout(resolve, seconds * 1000));
};
```

<br>

<img src="https://i.postimg.cc/SxH5wt6W/Picsart-25-06-07-18-26-10-806.png" style="max-width: 100%; display: block;">

---

### ⚡ Combinators (_Parallel Async Ops_)

Used to Handle **Multiple Promises Together**, Especially When They Don’t Rely on Each Other.

**`Promise.all([])`**

- Accepts an **Array of Promises**.

- Runs Them in **Parallel**.

- Resolves When **ALL are Fulfilled**.

- **Rejects Immediately** (_Short Circuits_) if **One Fails**.

- Returns an **Array of Results** in Order.

  ```js
  const get3Countries = async function (c1, c2, c3) {
    try {
      const res = await Promise.all([fetch(c1), fetch(c2), fetch(c3)]);
      const jsons = await Promise.all(res.map((r) => r.json()));
      console.log(jsons.map((d) => d[0].capital));
    } catch (err) {
      console.error(err.message);
    }
  };
  ```

  > Whenever Possible, **Run Promises in Parallel**. 🌟

<br>

**`Promise.race([])`**

- Returns the Result of the Fastest (_First to be Settled_) Promise (_Regardless it's Fulfilled or Rejected_).

- Useful to **Limit Request Time** (_e.g., Timeout a Slow API_).

  ```js
  const timeout = (seconds) =>
    new Promise((_, reject) =>
      setTimeout(
        () => reject(new Error("Request Took Too Long ⏱️")),
        seconds * 1000
      )
    );

  (async function () {
    try {
      const res = await Promise.race([
        fetch("https://restcountries.com/v3.1/name/egypt"),
        timeout(3),
      ]);
      const data = await res.json();
      console.log(data);
    } catch (err) {
      console.error(err.message);
    }
  })();
  ```

---

### 🧩 ES6 Modules

Self-Contained, Reusable Pieces of Code that **Encapsulates** Implementation Details.

**Benefits**

- **Compose Software** → Modules are Small Building Blocks that we Put Together to Build Complex Applications.

- **Isolate Components** → Build/Debug in Isolation without Affecting/Thinking about the Whole Codebase.

- **Abstract Code** → Hide Low-Level Details Behind Clean Interfaces.

- **Organized Code** → Modules Naturally Lead to a More Organized and Maintainable Codebases.

- **Reusable Code** → Easily Share Modules Across Different Projects and Teams.

<br>

**ES6 Module vs. Classic Script**

| **Feature**           | **ES6 Module**                          | **Classic Script**                  |
| --------------------- | --------------------------------------- | ----------------------------------- |
| **Imports & Exports** | Supported ✅                            | Not Available ❌                    |
| **Default Mode**      | `Strict Mode`                           | `"Sloppy"` Mode                     |
| **File Loading**      | Asynchronous (_Deferred Automatically_) | Synchronous (_Blocks HTML Parsing_) |
| **HTML Tag**          | `<script type="module" src="...">`      | `<script src="...">`                |
| **Top-Level Scope**   | Module Scoped                           | Global Scope                        |
| **Top-Level `this`**  | `undefined`                             | `window`                            |

---

### ✈️ Importing & Exporting

**Modules Share Code Between Files**
→ Can Be Shared as **Named** or **Default** Exports.

**How it Works Under the Hood**

<img src="https://i.postimg.cc/BvQKJYLM/Picsart-25-06-08-17-02-21-873.png" style="display: block; max-width: 100%;">

<br>

<header style="font-size: 17px; margin-block-end: 10px"><b>Named Exports</b></header>

Export **Multiple Values by Name** from a Module → Must Be Imported Using the Exact Name (_or with `as` for Alias_).

**Exporting Single Named Value**

```js
// Exporting File
export const addNum = (a, b) => a + b;
```

```js
// Importing File
import { addNum } from "./path";
```

<br>

**Exporting Multiple Named Values**

```js
// Exporting File
const memoriesCount = 721;
const memories = [];
const addToMemories = (m) => memories.push(m);

export { memoriesCount, memories, addToMemories };
```

```js
// Importing File
import { memoriesCount as count, memories, addToMemories } from "./path";
```

<br>

**Importing Everything as an Object**

```js
import * as MemoriesModule from "./path";

// Usage
MemoriesModule.addToMemories("Beach Day");
console.log(MemoriesModule.memories);
```

<br>

<header style="font-size: 17px; margin-block-end: 10px"><b>Default Exports</b></header>

Used When You Want to Export **ONLY One** Main Value → Can Import it with **Any Name**

```js
// Exporting File
const showMemories = () => {
  memories.forEach((m) => console.log(m));
};
export default showMemories;
```

```js
// Importing File
import show from "./path";
// `show` is an Alias for the Default Export
```

<br>

> **Key Notes**
>
> - Always Place `import` and `export` Statements at the **Top-Level Scope**.
>
> - Variables Inside Modules are **Private by Default**.
>
> - Imports Establish a Live Connection — NOT a Copy (_Changes in the Exported Module Reflect Automatically_).
>
> - Use `as` to Rename Imported Values for Clarity or Avoiding Conflicts.

---

### 📦 NPM (_Node Package Manager_)

Handles Installation, Versioning, and Management of External Libraries.

**Benefits**

- **Avoids Global Pollution**: NO Need to Include Script Tags that Expose Global Variables.

- **Automatic Updates**: Keeps External Libraries Updated via the CLI.

- **Central Repository**: ALL Packages Pulled from a Single Trusted Source.

<br>

**Check if NPM is Installed**

```bash
npm -v
# Version Number Should Appear
```

> Or [Download the LTS Version](https://nodejs.org/en)

**Initialize Project & Create `package.json`**

```bash
npm init
```

> Just Press Enter Through the Prompts for Defaults.

<br>

**Install a Package**

```bash
npm install leaflet
# OR
npm i leaflet
```

> **NEVER Push** `node_modules` to GitHub — It's Huge!
>
> - Add to `.gitignore`:
>
> ```gitignore
> .vscode/
> node_modules/
> dist/
> ```
>
> - And Run `npm i` Later (_the `package.json` File will Reinstall Everything Back_).

---

### 🚚 Parcel

**Zero-Configuration Blazing Fast Bundler** to Optimize, Transpile, Compress, and Auto-Refresh Code in Development.

**Install Parcel as a Dev Dependency**

```bash
npm i --save-dev parcel
```

<br>

**Update `package.json` Scripts**

```json
"scripts": {
  "start": "parcel index.html",
  "build": "parcel build index.html"
}
```

<br>

**Usage**

```bash
npm run start   # Starts Parcel Dev Server
npm run build   # Builds Final Optimized Bundle
```

> Final Output Goes to the `dist/` Folder by Default

<br>

**Project Structure**

```text
project/
├── src/
│   ├── index.html
│   ├── main.js
│   └── styles/
│
├── dist/ # Production build
├── node_modules/
└── package.json
```

<br>

> **Key Notes**
>
> - **NO Need for Full Paths** in Imports → Parcel Resolves it.
>
> - **NO Need for** `type="module"` **in HTML** → Parcel Handles it.
>
> - **Keeps State While Updating Code**.
>
>   ```js
>   if (module.hot) module.hot.accept();
>   ```

---
