## 🚀 **Getting Started**

### 📂 **File Extension**

- HTML Files Can Use Either `.htm` Or `.html` as Extensions. Both are Valid, But **`.html`** is More Commonly Used.

### 🏠 **Default File Name**

- When A Directory is Accessed, The Browser Automatically Looks for a File Named **`index.html`.** This is the Default File Served when No Specific File is Requested.

<br>

## 🧾 **Document Structure**

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <title>Document Title</title>
  </head>

  <body>
    <!-- Content Goes Here -->
  </body>
</html>
```

<br>

## 🧑‍💻 **Understanding HTML: Tags and Attributes**

- **HTML Element** <-> **Tag** + **Attribute(s)**

- **TIP**: Some Tags **Don't Need** a Closing Tag (_Self-Closing Tag or Empty Tag_). 💡

- Each Tag Has Specific **Attributes**, Attributes Provide Additional Information About an Element and Are Written in `name="value"` Pairs. 💡

- You Can Use **Double Quotes** (`"`) or **Single Quotes** (`'`) for Attribute Values.

  - If the Value is a **Single-Word**, the Quotes Are **Optional**.

  - The Standard Convention is to Use **Double Quotes** for _HTML_, and **Single Quotes** for _CSS_.

<br>

- **`<!DOCTYPE html>`:**

  - Always Add This at the **Beginning** of Your Code.

  - Ensures that the Browser Uses **Standard Mode** Instead of **Quirks Mode**.

<br>

## 🌍 **Some Global Attributes**

- **`id`**: Uniquely Identifies (`#`) an Element within the Document. 🔑

- **`class`**: Specifies (`.`) One or More (_ Space Separated_) Class Names for an Element, Which Can Be Used by _CSS_ and _JavaScript_. 🎨

- **`style`**: Allows in-Line _CSS_ Styling for an Element. 💅

- **`title`**: Provides Additional Information About an Element When Hovered Over, Typically Shown as a **Tooltip**. 🧠

- **`data-*`**: Used to Store Custom Data Attributes for an Element. 📦

- **`hidden`**: Indicates that the Element is Not Yet, or is No Longer, Relevant. 👻
  ```html
  <p hidden>This paragraph is hidden from the view!</p>
  ```

<br>

## 🧑‍💻 **Head Content**

### 🌐 **Some Meta Tags**

```html
<!-- Specifies Character Encoding -->
<meta charset="UTF-8" />

<!-- Sets Viewport for Responsive Design -->
<meta name="viewport" content="width=device-width, initial-scale=1.0" />

<!-- Description for Search Engines -->
<meta name="description" content="A Brief Description of the Web Page" />

<!-- Keywords for Search Engines -->
<meta name="keywords" content="HTML, Meta Tags, Web Development" />

<!-- Author of the Web Page -->
<meta name="author" content="Your Name" />

<!-- Sets the Theme Color for the Browser (Works for Phones Solely)-->
<meta name="theme-color" content="#b22222" />

<!-- Avoid Search Engines -->
<meta name="robots" content="noindex" />

<!-- Auto-Refreshes the Page Every 30 Seconds -->
<meta http-equiv="refresh" content="30" />
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🏷️ **Title Tag (`<title>`)**

The Content of a Page Title is Very Important for **Search Engine Optimization (SEO)**. The Page Title is Used by Search Engine Algorithms to Decide the Order When Listing Pages in Search Results.

- Defines a **Title** in the Browser Toolbar.

- Provides a **Title** for the Page when it is Added to **Favorites**.

- Displays a **Title** for the Page in **Search Engine Results**.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🔖 **Favicon**

Links to the **Favicon** (the Small Icon Displayed in the Browser Tab next to the Page Title).

```html
<link rel="icon" href="path/to/favicon.ico" type="image/x-icon" />
```

**`rel="icon"`**: Specifies the Relationship Between the **Current Document** and the **Linked Resource**.

**`href="path/to/favicon.ico"`**: Specifies the Path to the **Favicon** File.

**`type="image/x-icon"`**: Specifies the **MIME Type** of the **Favicon** File.

<br>

## 📝 **Text Elements and Formatting**

### 🏷️ **Headings**

- **`<h1>`** to **`<h6>`**: Defines HTML Headings, with `<h1>` Being the Highest (_MOST Important_) Level and `<h6>` the Lowest (_<span style="font-variant: small-caps;">LEAST</span> Important_) Level.

- Order of Headings Matter and Affect _SEO_. Structure Them Accordingly and Use **1× `<h1>` Per Page.**

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 📑 **Paragraphs**

- **`<p>`** Tag:

  - Defines a **Paragraph** in the Document.

  - Automatically Adds a **Line Break** Before and After the Paragraph (_Block Level Element_).

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🔣 **Icons**

[**Font Awesome**:](https://fontawesome.com/)

- [Learn _Font Awesome_](https://youtu.be/k3AJx11k9QY?si=nUFXfMVF_2qhTe3-)

- Uses **Web Fonts** with Simple Class-Based Syntax.

- **TIP**: Font Awesome is **Easier to Use** but Can Impact Performance Due to **Extra HTTP Requests** for Icon Fonts. 💡

<br>

[**Iconify**:](https://iconify.design/)

- [Learn _Iconify_](https://youtu.be/or7amkb0Pk8?si=MNo325Sve0dVd33j)

- Uses **SVG** Instead of Fonts. Requires Only: `xmlns`, `width`, `height` & `viewBox`.

- **_CSS_ Differences from Font Awesome**:

  - `color` ⮕ `fill`

  - `font-size` ⮕ `width` & `height`

  - `border` ⮕ `stroke`

- **TIP**: Iconify is More **Performant** Since It Uses **SVGs**, but It Requires More Manual Setup. 💡

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 📏 **Breaks**

- **`<br>`**: Inserts a **Single Line Break**.

- **`<hr>`**: Inserts a **Horizontal Rule/Line**.

- **`<wbr>`**: Helps to Specify where a **Line Break** Could Occur if Needed, Especially Useful for Long Words or URLs.

<br>

## 🔗 **Anchor Tag (`<a>`)**

```html
<a href="https://www.example.com">Visit Example</a>
```

### 📑 **Additional Attributes**

- **`target`**: Defines Where to Open the Linked Document.

- **Common Values**:

  - **`_self`** (_Default Value_): Opens the Link in the **Same Frame**.

  - **`_blank`**: Opens the Link in a **New Tab or Window**.

    ```html
    <a href="https://www.example.com" target="_blank">Visit Example</a>
    ```

- **Linking to a Specific ID Within the Same Page**

  ```html
  <a href="#section-id">Go to Section</a>
  <div id="section-id">This is the Section.</div>
  ```

  - **`href="#"`**: Links to the Top of the Page.

  > You Can Enable a **Smoother Scroll Experience** Using _CSS_:
  >
  > ```css
  > :root {
  >   scroll-behavior: smooth; /* Allows Smooth Scrolling to Anchors */
  >   scroll-padding-top: 12rem; /* Prevents Fixed <header> from Hiding Targeted Section */
  > }
  > ```
  >
  > **`scroll-behavior: smooth`**: Adds a Clean, Animated Scroll Effect Without _JavaScript_.
  >
  > [**`scroll-padding-top`**](https://www.youtube.com/watch?v=LcWqg0MeQdA&t=345s): Creates Visual Space so the Target isn't Hidden Behind the Fixed Element (_`<header>` or `<nav>`_).

- **For E-mails**

  ```html
  <a href="mailto:example@example.com">Send Email</a>
  ```

- **For Telephones**

  ```html
  <a href="tel:+1234567890">Call Us</a>
  ```

- **`download`**: Suggests that the Target Should be **Downloaded** Instead of Navigated To.

  ```html
  <a href="file.zip" download="newfilename.zip">Download</a>
  ```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🎭 **Anchor Pseudo-Classes**

Apply Different Styles Based on the Link’s State.

| Selector    | Description                   |
| ----------- | ----------------------------- |
| `a:link`    | Targets **Unvisited** Links.  |
| `a:visited` | Targets **Visited** Links.    |
| `a:hover`   | Styles Link When **Hovered**. |
| `a:active`  | Styles Link When **Clicked**. |

**Order DOES Matter**:

ALWAYS Follow This Order to Avoid any Unexpected Behavior ⚠️

```css
a:link {
  color: blue;
} /* Default Unvisited */
a:visited {
  color: purple;
} /* After Clicking */
a:hover {
  color: red;
} /* On Hover */
a:active {
  color: orange;
} /* On Click */
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🛤️ **Best Practice for Paths**

- Use `./` to Refer to the **Current Directory** (e.g., `./file.html`).

- Use `../` to Refer to the **Parent Directory** (e.g., `../folder/file.html`).

  ```html
  <a href="./about.html">About</a> <a href="../assets/image.png">Image</a>
  ```

- **Why `./` is Preferred?**

  Using `./` Ensures the Path is Explicit and Avoids Potential Issues with Relative Paths. It’s a Best Practice for Maintaining **Clean** and **Reliable** Links. 🌟

<br>

## 🖼️ **Image Tag (`<img>`)**

```html
<img
  src="url"
  alt="description"
  width="..."
  height="..."
  loading="lazy"
  decoding="async" />
```

**`<img>`** is an **_Inline Replaced Element_**, Meaning It Behaves Like Inline Content but **Can Be Given** `width`, `height`, and Other _Block-Level_ Properties.

### 📑 **Attributes**

- **`src`**: Specifies the **Path to the Image File**. This Can Be a Relative Path, Absolute URL, or Data URI.

- **`alt`** (_**Important** for **SEO** 🌟_): Provides Alternative Text for the Image if It Cannot Be Displayed.

  - Use **`alt="..."`** If the Image Is Relevant.

  - Use `alt=""` OR `role"presentation"` if the Image is Purely Decorative.

- **`width` / `height`** (_Critical for **CLS** ⚠️_): Specifies the Image **Intrinsic/OG Dimensions** in **`px`** (_Default Unit_).

  - Even if _CSS_ Overrides these, the `aspect-ratio` is **Preserved**.

  - The Browser **Pre-Calculates** Layout Space to Prevent **_CLS_**.

- **`loading="lazy"`**: Delays the Loading of Non-Critical Images from Loading Until they are Needed (_e.g., When they Enter the Viewport_).

  > REQUIRES `width` & `height` to be Set to Work Properly.

- **`decoding="async"`**: Helps Browsers Decode `<img>` Without Blocking Rendering, Further Improving Page Performance.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🚀 **Image Preloading & LCP Optimization**

Preloading **Large Hero Images** Improves **LCP** (_**L**argest **C**ontentful **P**aint_) by Loading Them **Earlier** in the Page Lifecycle.

**In `<head>` Add**:

```html
<link
  rel="preload"
  as="image"
  href="../assets/hero-img.png"
  fetchpriority="high" />
```

> **Best For** Above-the-Fold Images That Are Critical to Initial Viewport. 🌟

**In the `<img>` Tag Use**:

```html
<img
  src="../assets/hero-img.png"
  alt="Hero Image"
  width="..."
  height="..."
  loading="eager"
  decoding="sync"
  fetchpriority="high" />
```

**`loading="eager"`**: Forces Immediate Load (_Bypasses Lazy Loading_).

**`decoding="sync"`**: Decodes Image Immediately (_Slightly Heavier but Faster Render_).

**`fetchpriority="high"`**: Signals Browser to Prioritize Fetching This Image Over Others.

> **Avoid Overusing Preload** — Use Only for **1–2 Critical Images** to Prevent Network Blocking. ⚠️

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🌄 **`object-fit` (_CSS Property_)**

Controls How the Image Fills Its **Container**

- **Values**:

  - **`fill`** (_Default Value_): Stretches the Image to Fill the Container. **May Distort** the Image.

  - **`cover`**: Fills the Entire Container, Cropping Excess. Maintains `aspect-ratio`.

  - **`contain`**: Fits the Entire Image Within the Container, Preserving `aspect-ratio`. May **Leave Empty Space** in the Container **Uncovered**.

<br>

## 📝 **Lists**

Used to Group a Set of **Related Items** Together.

### 🟢 **Unordered List (`<ul>`)**

Creates a List of Items **Without** a Specific Order (_Bullets by Default_).

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```

### 🔢 **Ordered List (`<ol>`)**

Creates a List of Items in a **Defined Order** (_Numbers by Default_).

```html
<ol>
  <li>First Item</li>
  <li>Second Item</li>
  <li>Third Item</li>
</ol>
```

### 🏷️ **List Elements**

| Element    | Description                                                               |
| ---------- | ------------------------------------------------------------------------- |
| **`<ul>`** | The Container for an **Unordered List**.                                  |
| **`<ol>`** | The Container for an **Ordered List**.                                    |
| **`<li>`** | Stands for **List Item**. It is Used to Define Each Item within the List. |

### 🧰 **`<ol>` Special Attributes**

| Attribute      | Effect                             |
| -------------- | ---------------------------------- |
| **`reversed`** | Reverses the Order.                |
| **`start`**    | Specifies the **Starting Number**. |

### 🎨 **List Styling**

**`list-style-type`**: Controls the Style of **Bullets** or **Numbering**.

| Value                                | Effect          |
| ------------------------------------ | --------------- |
| **`disc`** (_Default for `<ul>`_)    | ● Bullet Points |
| **`none` (_Most Used_)**             | No Markers      |
| **`decimal`** (_Default for `<ol>`_) | 1, 2, 3, ...    |

The `::marker` _Pseudo-Element_ Styles the **Bullet** or **Number** in Lists.

```css
li::marker {
  color: red;
  content: "𓂀"; /* Custom Marker */
}
```

<br>

## 🖥️ **Layout**

### 📦 **Div Tag (`<div>`)**

A **_Block Level_** Element that **Acts as a Container** to Group and Style Other HTML Elements.

```html
<div style="border: 1px solid black; padding: 10px;">
  <h2>Title</h2>
  <p>This is a Paragraph Inside a `div` Container.</p>
</div>
```

### 🔤 **Span Tag (`<span>`)**

An **_Inline Level_** Element Used to **Isolate** and Apply Styling to Specific Text Within a Paragraph or Other Inline Content.

```html
<p>This is a <span style="color: red;">red</span> Word in a Sentence.</p>
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🧑‍💻 **HTML Semantics**

Semantic HTML Tags Provide Meaning to Web Content and Structure, Making it **More Accessible** and Easier to Understand for Both Browsers and Users (_SEO_ and _Accessibility_ Benefits).

```html
<body>
  <header>
    <h1>My Awesome Website</h1>
    <nav>
      <ul>
        <li><a href="#">Home</a></li>
        <li><a href="#">About</a></li>
        <li><a href="#">Services</a></li>
        <li><a href="#">Contact</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <!-- Hero Section -->
    <section aria-labelledby="welcome-heading">
      <h2 id="welcome-heading">Welcome to Our Site</h2>
      <p>Discover our amazing content and features.</p>
    </section>

    <!-- Blog Section -->
    <section aria-labelledby="blog-heading">
      <h2 id="blog-heading">Latest Blog Post</h2>

      <article>
        <h3>Understanding the Latest Trends</h3>
        <p>Here is an insightful article about the latest trends...</p>

        <figure>
          <img src="blog-image.jpg" alt="An insightful view" />
          <figcaption>An image related to the blog post</figcaption>
        </figure>
      </article>
    </section>

    <!-- FAQ Section -->
    <section>
      <details>
        <summary>Frequently Asked Questions (FAQ)</summary>
        <p>Here you can find answers to common questions.</p>
      </details>
    </section>

    <!-- Events / Important Dates -->
    <section aria-labelledby="events-heading">
      <h2 id="events-heading">Upcoming Events</h2>
      <p>Don't forget these important dates:</p>
      <ul>
        <li>
          <time datetime="2024-09-15">September 15, 2024</time>: Deadline for
          Submissions
        </li>
        <li>
          <time datetime="2024-10-01">October 1, 2024</time>: Event Kickoff
        </li>
      </ul>
    </section>
  </main>

  <!-- Sidebar for Additional Content -->
  <aside aria-labelledby="related-articles-heading">
    <h2 id="related-articles-heading">Related Articles</h2>
    <ul>
      <li><a href="#">Understanding HTML</a></li>
      <li><a href="#">CSS Tips and Tricks</a></li>
    </ul>
  </aside>

  <footer>
    <p>&copy; 2024 My Awesome Website</p>
  </footer>
</body>
```

### 🧑‍💼 **Semantic Elements**

- **`<header>`**: Represents **Introductory Content** or **Navigational Links** for its Section or Page. It often Contains **Headings**, a **Logo**, and **Navigation Links**.

- **`<nav>`**: Defines a Set of **Navigation Links**. It is Typically Used Within `<header>`, `<footer>`, or as a Standalone Block.

- **`<footer>`**: Represents the **Footer** of its Section or Page, Usually Containing **Contact Information**, **Copyright** Details, or Other Relevant Links.

- **`<main>`**: Specifies the **Main Content** of the Document. It is Intended to be Unique to the Document and Exclude **Headers**, **Footers**, and **Sidebars**.

- **`<section>`**: Represents a **Thematic Grouping** of Content, Usually with a Heading. It is often Used to Divide a Page Into Sections.

- **`<article>`**: Defines a Self-Contained Piece of Content that Can be Distributed Independently, Such as a **Blog Post**, **News Article**, or **User Comment**.

- **`<aside>`**: Contains Content that is **Tangentially Related** to the Content Around It, Often Used for **Sidebars** or **Additional Information**.

- **`<figure>`**: Used to Encapsulate **Media Content** Such as images, videos, or Diagrams Along with Optional **Captions**.

  - **`<figcaption>`**: Provides a **Caption** or **Legend** for a `<figure>` Element. It Should be Used Inside `<figure>`.

- **`<details>`**: Used to Create a **Disclosure Widget** From which the User can Obtain Additional Information or Controls.

  - **`<summary>`**: Defines a Visible **Heading** for a `<details>` Element, Which the User Can Click to Expand or Collapse the Content.

- **`<time>`**: Represents a **Specific Period** in Time, Such as a **Date**, **Time**, or **Duration**.

<br>

## ✍️ **Form (`<form>`)**

The **`<form>`** Element is Used to Create a Form for **User Input**. It Contains Various Interactive Controls Such as Text Fields, Checkboxes, and Buttons, Allowing Users to Submit Data to a Server. 📥

### 🛠️ **Form Attributes**

- **`action` Attribute**: Specifies Where to Send the Form Data when the Form is Submitted. 🚀

  ```html
  <form action="/submit-form"></form>
  ```

- **`method` Attribute**: Specifies the HTTP Method to Use when Sending Form Data. Common Methods are **`GET`** and **`POST`**. 🔐

  - **`GET`**: Appends Form Data to the URL as Query String Parameters. Use it for Non-Sensitive Data. 🌐

    ```html
    <form method="get"></form>
    ```

  - **`POST`**: Sends Form Data as Part of the Request Body. Use it for Sensitive Data. 🔒

    ```html
    <form method="post"></form>
    ```

- **`autocomplete` Attribute**: Specifies Whether the Form Should Have Auto Complete On or Off. 💡

  ```html
  <form autocomplete="on"></form>
  ```

- **`novalidate` Attribute**: Disables Form Validation When the Form is Submitted. Useful for **Testing Purposes**. ⚙️

  ```html
  <form novalidate></form>
  ```

- **`target` Attribute**: Specifies Where to Display the Response Received After Submitting the Form. 🌍

  - **`_self`** (_Default Value_): Opens in the Same Frame.

  - **`_blank`**: Opens in a New Window or Tab.

    ```html
    <form target="_blank"></form>
    ```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 📋 **Label Tag (`<label>`)**

Associates Text with Form Controls, Making Forms More Accessible.

Use **`for=""`** to Link to a Matching **`id`** (_Explicit Association_).

```html
<label for="usernameInput">Username:</label>
<input type="text" id="usernameInput" name="Username" />
```

**Best For**:

- When the `<label>` and `<input>` Need to be in Different Places in the HTML.

- When Styling Requires Separation.

<br>

Or Link Them By Placing the Element Inside the `<label>` Element (_Implicit Association_).

```html
<label>
  Username:
  <input type="text" name="username" />
</label>
```

**Best For**:

- Simpler HTML (_No Need for Matching `id`_).

- When the `<label>` text and `<input>` Should be Tightly Coupled in Structure.

<br>

> Using `<label>` Improves Usability, Accessibility for Screen Readers, Click Targeting and Overall User Experience. 🌟

<br>

### ⌨️ **Input Tag (`<input>`)**

Used to Collect **User Data** through Different Input Types.

You Can Specify the Input Type using the **`type=""`** Attribute
and it has the Following **Values**:

- **`text`**: Creates a **Single-Line** Text Input Field. 📝

  ```html
  <label for="name">Name:</label> <input type="text" id="name" name="name" />
  ```

- **`email`**: Creates an Input Field for Email Addresses. 📧

  ```html
  <label for="email">Email:</label>
  <input type="email" id="email" name="email" />
  ```

  > **`type="email"`** Enforces Users to Enter a Valid Email Address (_e.g., `user@example.com`_).

- **`password`**: Creates an Input Field for Passwords. The Input is **Obscured** `••••••••`. 🔒

  ```html
  <label for="password">Password:</label>
  <input type="password" id="password" name="password" />
  ```

- **`number`**: Creates a Numeric Input Field. 🔢

  ```html
  <label for="quantity">Quantity:</label>
  <input
    type="number"
    id="quantity"
    name="quantity"
    min="1"
    max="10"
    step="1" />
  ```

  - **min**, **max**, & **step**: Control the Range and Increment of the Input.

  - IT Only Allows **Numbers** and the **Letter `e`** (_Which Represents **Exponential Notation**, Meaning "×10 to the Power Of"_).

    ```
      1e5 = 1 × 10⁵ = 100000.
    ```

- **`date`**: Creates a Date Picker Input Field. 📅

  ```html
  <label for="birthdate">Birthdate:</label>
  <input type="date" id="birthdate" name="birthdate" />
  ```

- **`checkbox`**: Creates a Checkbox for Toggling an Option On/Off or Selecting Multiple Options. ✅

  ```html
  <label>
    <input type="checkbox" name="subscribe" value="yes" /> Subscribe to
    Newsletter
  </label>
  ```

- **`radio`**: Creates a Radio Button for Selecting One Option from a Group. 🔘

  ```html
  <label> <input type="radio" name="gender" value="male" /> Male </label>
  <label> <input type="radio" name="gender" value="female" /> Female </label>
  ```

  - ALL Radios in the **Same Group** MUST Share the Same **`name`**.

  - **Difference from Checkbox**: Radio Buttons Allow **Only One Selection** from a Group, While Checkboxes Allow **Multiple Selections**.

- **`file`**: Creates a File Upload Input Field. 📂

  - **`accept` Attribute**: Defines the File Types the File Input Should Accept.

  ```html
  <label for="resume">Upload Resume:</label>
  <input type="file" id="resume" name="resume" accept="image/png, image/jpeg" />
  ```

- **`submit`**: Creates a Button to Submit the Form. 📨

  - **`value` Attribute**: Changes the Text on the Submit Button.

  ```html
  <input type="submit" value="Send" />
  ```

- **`reset`**: Creates a Button to Reset the Form Fields to their Initial Values. 🔄

  ```html
  <input type="reset" value="Reset" />
  ```

- **`hidden`**: Creates a Hidden Input Field. Useful for Storing Data that is Not Visible to the User but Would Still be Sent to the _Backend_. 👀

  ```html
  <input type="hidden" name="user_id" value="12345" />
  ```

- **`tel`**: Creates an Input Field for Telephone Numbers. 📞

  ```html
  <label for="phone">Phone:</label> <input type="tel" id="phone" name="phone" />
  ```

- **`url`**: Creates an Input Field for URLs. Validates the Input to Ensure it’s a Valid URL Format. 🌐
  ```html
  <label for="website">Website:</label>
  <input type="url" id="website" name="website" />
  ```

<br>

### 🗨️ **`<textarea>`**

Creates a Multi-Line Text Input Field.

```html
<label for="message">Message:</label>
<textarea id="message" name="message"></textarea>
```

By Default, it's **Resizable in Both Directions** (_`resize: both`_)
You Can Limit or Disable Resizing Using _CSS_:

```html
<textarea id="message" name="message" style="resize: none"></textarea>
<!-- Other Values: vertical | horizontal -->
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### ⚙️ **Input Tag Attributes**

- **`required`**: Specifies that the Input Field Must be Filled Out Before Submitting the Form. 🔑

  ```html
  <input type="text" name="username" required />
  ```

- **`placeholder`**: Provides a Short Hint that Describes the Expected Value of the Input Field. 💡

  ```html
  <input type="text" name="username" placeholder="Enter your username" />
  ```

- **`readonly`**: Makes the Input Field Read-Only (_Cannot be Edited by the User_). 📖

  ```html
  <input type="text" name="username" value="JohnDoe" readonly />
  ```

- **`disabled`**: Entirely Disables the Input Field (_Cannot be Edited nor Submitted_). ⛔

  ```html
  <input type="text" name="username" value="JohnDoe" disabled />
  ```

- **`minlength`/`maxlength`**: Specifies the **Minimum**/**Maximum Number** of Characters Allowed in the Input Field. 🔢

  ```html
  <input type="text" name="username" minlength="6" maxlength="50" />
  ```

- **`pattern`**: Specifies a _Regular Expression_ that the Input Field’s Value Must Match. 🧩

  ```html
  <input type="text" name="username" pattern="[A-Za-z]{3,}" />
  ```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 📑 **`<select>` / `<option>` / `<optgroup>` / `<datalist>`**

- **`<select>`**: Creates a Dropdown to Select From a Variety of Options.

```html
<label for="cars">Choose a Car:</label>
<select id="cars" name="cars">
  <option value="volvo">Volvo</option>
  <option value="saab">Saab</option>
  <option value="mercedes">Mercedes</option>
</select>
```

- **`<option>`**: Represents an Option in the Dropdown List. 📌

  - The `value` Attribute Specifies the Data Sent to the _Backend_ When the Form is Submitted.

  ```html
  <option value="volvo">Volvo</option>
  ```

- **`<optgroup>`**: Groups Related Options in the Dropdown List. 🗂️

  - The `label` Attribute Provides a Group Heading, and **Cannot** Be Selected.

  ```html
  <select>
    <optgroup label="German Cars">
      <option value="audi">Audi</option>
      <option value="bmw">BMW</option>
    </optgroup>

    <optgroup label="American Cars">
      <option value="ford">Ford</option>
      <option value="chevrolet">Chevrolet</option>
    </optgroup>
  </select>
  ```

- **`<datalist>`**: Provides a List of Predefined Options for an Input Field. 📝

  - Used to Provide an _Autocomplete_ Feature for `<input>` Elements.

  - The `<datalist>` Element's `id` Attribute MUST be Equivalent to the `<input>` Element's `list` Attribute. (_To Bind em Together_)

  - Unlike `<select>`, the User **CAN** Enter a Value that is **NOT** in the List.

  ```html
  <label for="browser">Choose a Browser:</label>
  <input list="browsers" id="browser" name="browser" />

  <datalist id="browsers">
    <option value="Chrome"></option>
    <option value="Firefox"></option>
    <option value="Safari"></option>
  </datalist>
  ```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🗂️ **Fieldset and Legend**

- **`<fieldset>`**: **Groups** Related _Form Controls_ Together. It Creates a Box Around the Grouped Elements for **Better Organization and Accessibility**. 📦

  ```html
  <fieldset>
    <legend>Personal Information</legend>
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" />

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" />
  </fieldset>
  ```

  - **`<legend>`**: Provides a **Caption** or **Title** for the `<fieldset>` Group. It Helps Users Understand the Purpose of the Grouped Form Controls. 📝

    ```html
    <fieldset>
      <legend>Shipping Address</legend>
      <label for="address">Address:</label>
      <input type="text" id="address" name="address" />

      <label for="city">City:</label>
      <input type="text" id="city" name="city" />
    </fieldset>
    ```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🎨 **Form Styling**

**`accent-color`**: Changes the **Highlighted** Color for Form Elements Like Checkboxes, Radio Buttons, Sliders, and Focus Outlines.

**`caret-color`**: Changes the Color of the **Blinking Cursor** Inside Text Inputs.

```css
form {
  accent-color: #ff5733; /* Custom Color for Checkboxes, Radio Buttons, etc. */
  caret-color: #33ff57; /* Custom Color for Text Input Cursors */
}
```

<br>

### 🎭 **Form Pseudo-Classes**

- **`:valid`** ⮕ Applied When Input **Passes** Validation.

- **`:invalid`** ⮕ Applied When Input **Fails** Validation.

- **`:not(:placeholder-shown)`** ⮕ Applied When the **User Has Typed** in the Input (_Placeholder Disappears_).

- **`:required`** ⮕ Apply to Inputs That Have the `required` Attribute.

- **`:checked` / `:not(:checked)`** ⮕ Applied to **Radio Buttons** and **Checkboxes** Based on Their State.

```css
input:valid {
  border: 2px solid #4caf50; /* Green Border on Valid Input */
}

input:invalid {
  border: 2px solid #ff3333; /* Red Border on Invalid Input */
}

input:not(:placeholder-shown) {
  background-color: #f8f9fa; /* Light Background When User Starts Typing */
}

input:required {
  border-left: 3px solid #ff9800; /* Orange Left Border for Required Fields */
}

input:checked {
  outline: 2px solid #4caf50; /* Green Outline for Checked Inputs */
}

input:not(:checked) {
  opacity: 0.7; /* Reduce Opacity for Unchecked Inputs */
}
```

**TIP**: Use These Pseudo-Classes to **Enhance _UX_** Without the Use of **_JavaScript_**! 💡
