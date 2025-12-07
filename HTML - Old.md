## 📝 **Table (`<table>`)**

**Table Structure**

```html
<table style="border-collapse: collapse;">
  <caption>
    Table Caption
  </caption>
  <thead>
    <tr>
      <th>Header 1</th>
      <th>Header 2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Cell 1</td>
      <td>Cell 2</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td>Footer 1</td>
      <td>Footer 2</td>
    </tr>
  </tfoot>
</table>
```

- **`<table>`**: Defines a **Table**.

- **`<caption>`**: Defines a **Table Caption**.

  > This Tag Should be Inserted **IMMEDIATELY** After the `<table>` Tag ⚠️

- **`<thead>`**: Groups the **Header** Content in a Table.

- **`<tbody>`**: Groups the **Body** Content in a Table.

- **`<tfoot>`**: Groups the **Footer** Content in a Table.

<br>

- **`<tr>`**: Stands for **Table Row**.

- **`<th>`**: Stands for **Table Header**.

- **`<td>`**: Stands for **Table Data**.

<br>

### 🛠️ **`colspan` and `rowspan` Attributes**

Used to Merge Rows/Columns.

```html
<td colspan="2">Spanning/Merging two Columns</td>
<td rowspan="2">Spanning two Rows</td>
```

<br>

### 🎭 **Table Styling**

Enhance the Look and Layout of Tables with Proper **Alignment**, **Spacing**, and **Borders**.

#### ↔️ **Text Alignment**

- **Default Behavior**:

  - **`<th>`** (Header Cells) → **Centered**.

  - **`<td>`** (Data Cells) → **Left-Aligned**.

- **Customize Alignment**:

  - **`text-align`** → Aligns Text **Horizontally**.

  - **`vertical-align`** → Aligns Text **Vertically**.

```css
th,
td {
  text-align: center; /* left | right | center */
  vertical-align: middle; /* top | middle | bottom */
}
```

#### 🔲 **Border Spacing**

- **`border-spacing`** → Controls the **Gap Between Adjacent Borders**.

```css
table {
  border-spacing: 10px; /* Space Between Cells */
}
```

#### ❌ **Removing Double Borders**

- **Issue**: Double Borders Appear When Both the **Table** and **Cells** Have Separate Borders.

  <img src="https://miro.medium.com/v2/resize:fit:713/1*eOyrnQRCMX1a6XXGghrPwQ.png" alt="Double Borders Issue" style="max-width: 100;">

- **Solution**: Use **`border-collapse: collapse;`** to Merge Borders.

```css
table {
  border-collapse: collapse; /* Removes Double Borders */
}
```

#### ℹ️ **Caption Placement**

- **`caption-side`** → Defines the **Position** of Table Captions.

  | Value                 | Effect                               |
  | --------------------- | ------------------------------------ |
  | `top` (Default Value) | Caption Appears **Above** the Table. |
  | `bottom`              | Caption Appears **Below** the Table. |

```css
caption {
  caption-side: bottom;
}
```

<br>

## 📜 **Text Elements and Formatting (Continued)**

### ✍️ **Text Formatting**

- **`<b>`**: Bold <b>Text.</b>

- **`<strong>`**: Important <strong>Text</strong> (Adds **Semantic Meaning** to the Text).

<br>

- **`<i>`**: Italic <i>Text</i>.

- **`<em>`**: Emphasized <em>Text</em> (Adds **Semantic Meaning** to the Text).

<br>

- **`<mark>`**: Marked <mark>Text</mark>.

- **`<small>`**: Smaller <small>Text</small>.

- **`<ins>`**: Inserted <ins>Text</ins>.

<br>

- **`<del>`**: Deleted <del>Text</del> (Shows that Content is Removed).

- **`<s>`**: Strike Through <s>Text</s> (Implies that Content is No Longer Accurate).

<br>

- **`<sub>`**: Subscript <sub>Text</sub>.

- **`<sup>`**: Superscript <sup>Text</sup>.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 📜 **Quotations and Citations**

- **`<blockquote>`**: Defines a <blockquote style="margin-bottom: 10px;">Section (Block)</blockquote> that is Quoted from Another Source.

- **`<q>`**: Defines a <q>Short Inline Quotation</q>.

- **`<cite>`**: Defines the <cite>Title</cite> of an Artwork.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🛠️ **Miscellaneous**

- **`<abbr>`**: Defines an **Abbreviation** or **Acronym**.

  **TIP**: You Can Use `title="elaboration"` to Describe what the Abbreviation Stands For. 💡

- **`<address>`**: Defines **Contact Information** for the Author/Owner of a Document.

  ```html
  <address>
    Contact us at: <a href="mailto:someone@example.com">someone@example.com</a>
  </address>
  ```

- **`<bdo>`**: Defines the **Text Direction** Using the **`dir`** Attribute.

  **Values**:

  - `ltr`: (Default Behavior) Left-to-Right

  - `rtl`: Right-to-Left

- **`<button>`**: Defines a **Clickable Button**.

  You Can also Use the `onclick` Attribute to Specify a _JavaScript_ Function to be Executed When the Button is Clicked.

- **`<pre>`**: Defines **Preformatted Text**. Text inside a `<pre>` tag is Displayed in a Fixed-Width Font, and Whitespace (Including Line Breaks) is Preserved.

- **`<code>`**: Defines **Computer Code** Text.

  ```html
  <code>console.log("Hello World")</code>
  ```

<br>

## 🔠 **Entities, Symbols, and Emojis**

Reserved Characters in HTML **MUST** be Replaced with **Entities**.

Syntax:

```html
&entity_name;
<!-- OR -->
&#entity_number;
```

### 📋 **Most Common HTML Entities**

| **Entity Name** | **Entity Number** | **Character** |
| --------------- | ----------------- | ------------- |
| `&lt;`          | `&#60;`           | `<`           |
| `&gt;`          | `&#62;`           | `>`           |
| `&amp;`         | `&#38;`           | `&`           |
| `&quot;`        | `&#34;`           | `"`           |
| `&apos;`        | `&#39;`           | `'`           |
| `&copy;`        | `&#169;`          | `©`           |
| `&reg;`         | `&#174;`          | `®`           |
| `&euro;`        | `&#8364;`         | `€`           |
| `&hearts;`      | `&#9829;`         | ❤             |

<br>

## 🎬 **Multimedia Elements**

### 📦 **Embedded Content (`<iframe>`)**

```html
<iframe
  src="url"
  width="value"
  height="value"
  title="description"
  allow="permissions"
  loading="lazy"
  sandbox>
</iframe>
```

### 🎥 **Video Tag (`<video>`)**

```html
<video width="value" height="value" controls autoplay loop muted poster="url">
  <source src="./video.mp4" type="video/mp4" />
  <source src="./video.webm" type="video/webm" />

  <track
    src="./subtitles_en.vtt"
    kind="subtitles"
    srclang="en"
    label="English" />

  Your Browser Does Not Support the Video Element.
</video>
```

### 🎧 **Audio Tag (`<audio>`)**

```html
<audio controls autoplay loop muted>
  <source src="./audio.mp3" type="audio/mpeg" />
  <source src="./audio.ogg" type="audio/ogg" />

  Your Browser Does Not Support the Audio Element.
</audio>
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🟢 **Common Attribute**

- **`src`**: Specifies the Path to the Media File. This Can be a Relative Path, Absolute URL, or Data URI. 🌐

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### **🎧 `<audio>` and 🎥 `<video>` Common Attributes**

- **`controls`**: Displays Media Controls such as Play, Pause, and Volume.

- **`autoplay`**: Automatically Starts Playing the Media when the Page Loads.

  - **NOTE**: Some Browsers May Block Autoplay to Enhance User Experience. ⚠️

- **`loop`**: Repeats the Media File After it Ends.

- **`muted`**: Mutes the Media.

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 📂 **`<source>` Tag**

- Used Within `<audio>` and `<video>` to Specify Multiple Media Sources.

- **`type`** Specifies the MIME Type of the Media File (e.g., `audio/mpeg`, `video/mp4`). This **Helps** the Browser Choose the Best Format.

```html
<video controls>
  <source src="./video.mp4" type="video/mp4" />
  <source src="./video.webm" type="video/webm" />
</video>
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🎥 **Video-Specific Properties**

#### 🖼️ **`poster`**

- Specifies an Image to be Shown While the Video is Downloading or Until Playback Starts.

- If Not Included, the First Frame of the Video is Used.

```html
<video controls poster="./thumbnail.jpg">
  <source src="video.mp4" type="video/mp4" />
</video>
```

#### 📜 **`<track>` Tag**

Adds Subtitles, Captions, or Other Text Tracks.

- **`src`**: Path to the Track File.

- **`kind`**: Type of Track (e.g., `subtitles`, `captions`).

- **`srclang`**: Language of the Track.

- **`label`**: User-Readable Title for the Track.

```html
<video controls>
  <source src="video.mp4" type="video/mp4" />
  <track src="subtitles_en.vtt" kind="subtitles" srclang="en" label="English" />
</video>
```

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 📦 **iFrame-Specific Attributes**

- **`loading="lazy"`**: Loads Only When the `<iframe>` is Near the Viewport.

- **`allow`**: Specifies Permissions for the iFrame (e.g., `allow="fullscreen"`).

  - [Learn More About `allow`](https://www.thewebmaster.com/html/attributes/allow/)

- **`sandbox`**: Applies Security Restrictions to the iFrame Content.

  - Just Adding `sandbox` Applies **All Restrictions**.

  - Add Values to Lift Restrictions (e.g., `allow-scripts`, `allow-forms`).

  - [Learn More About `sandbox`](https://www.w3schools.com/TAGs/att_iframe_sandbox.asp)

- 📝 **`title`**: Provides a Description of the iFrame Content for Accessibility.

  - **Best Practice**: Always Include a Descriptive Value to the `title` Attribute. 🌟

<hr style="width: 50%; border: none; height: 4px; background: linear-gradient(to right, #434343, #666666); border-radius: 2px; margin: 25px auto;">

### 🛑 **Replaced Elements**

- **`<video>`** and **`<iframe>`** are _Replaced Elements_.

  - They Behave Like _Inline-Content_ but Can Be Given `width`, `height`, and Other _Block-Level_ Properties.

  - **Best Practice**: Use `width` and `height` Attributes to Reduce _Cumulative Layout Shift (CLS)_. 🌟

<br>

## 💬 **Description List (`<dl>`)**

```html
<dl>
  <dt>HTML</dt>
  <dd>
    HyperText Markup Language is the Standard Language for Creating Web Pages.
  </dd>

  <dt>CSS</dt>
  <dd>
    Cascading Style Sheets is Used to Style and Layout Web Pages, Such as
    Changing Colors, Fonts, and Spacing.
  </dd>

  <dt>JavaScript</dt>
  <dd>
    JavaScript is a Programming Language Used to Create Interactive Effects
    Within Web Browsers.
  </dd>
</dl>
```

- **`<dl>`**: Stands for Description List. It is the Container Element for Grouping Terms and Their Descriptions.

- **`<dt>`**: Stands for Description Term. It is Used to Define a Term or Name Within a Description List.

- **`<dd>`**: Stands for Description Definition. It Provides the Description or Details Associated with the Term Defined by the Preceding `<dt>`.
