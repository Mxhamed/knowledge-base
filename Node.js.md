### 🏁 Getting Started

Node.js is an **Open-Source**, **Cross-Platform**, JavaScript **Runtime Environment**,

Meaning It Gives JavaScript EVERYTHING It Needs to Run **Outside the Browser** (_Its Own Engine, APIs, and Tooling_).

> With Node.js, JavaScript Becomes a Full Back-End Language You Can Run Directly on Your Machine.

<br />

#### Why Use Node.js?

- **JavaScript EVERYWHERE** → Work with ONE Language Across **Frontend** and **Backend**, Making Learning and Development Much Simpler.

- **High Performance (_Non-Blocking I/O_)** → Node.js Uses an **Event-Driven**, **Asynchronous** Model, Allowing It to Handle **Thousands** of Requests at Once Without Blocking.

  > Excellent for Real-Time Apps (_Chats, Notifications, Games, Live Dashboards_) Where Speed Matters.

- **Microservices Friendly** → Its Lightweight, Modular Nature Makes It Fantastic for Breaking Big Apps Into Small, Independent Services.

- **Huge Ecosystem** → npm Provides **Millions of Packages**, So You Can Build Faster Using Community-Tested Tools.

<br />

#### Browser vs. Node.js

Two Different Environments → Same Language, Different Capabilities.

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px;">Feature / API</th>
        <th style="min-width: 175px;">Browser</th>
        <th style="min-width: 175px;">Node.js</th>
      </tr>
    </thead>
    <tbody style="text-align: center;">
      <tr>
        <td style="text-align: left"><b>DOM (<i><code>document</code>, <code>element</code> APIs</i>)</b></td>
        <td>✅ YES</td>
        <td>🚫 NO</td>
      </tr>
      <tr>
        <td style="text-align: left"><b>BOM (<i><code>window</code>, <code>history</code> APIs</i>)</b></td>
        <td>✅ YES</td>
        <td>🚫 NO</td>
      </tr>
      <tr>
        <td style="text-align: left"><b><code>path</code>, <code>fs</code>, <code>http</code>, <code>crypto</code> Modules</b></td>
        <td>🚫 NO</td>
        <td>✅ YES</td>
      </tr>
      <tr>
        <td style="text-align: left"><b>Environment Control</b></td>
        <td>¯\_(ツ)_/¯<br />Depends on User's Browser</td>
        <td>✅ Fully Controlled (<i>You Pick Node.js Version</i>)</td>
      </tr>
      <tr>
        <td style="text-align: left"><b>Runtime Purpose</b></td>
        <td>User Interfaces</td>
        <td>Servers, Scripts, Tools, Backends</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### File Naming Convention

Node.js DOESN’T Require a Special Extension → `.js` is the Standard.

Common Naming Patterns:

- `main.js` → Entry Point in NestJS.

- `app.js` → Application Setup & Configuration.

- `index.js` → Default Entry for Modules / Directories.

  > Use **Lowercase Letters** and **Hyphens** (`my-file.js`) for Maximum Compatibility Across Operating Systems.

<br />

#### Running JavaScript with `node`

Use the **Node.js Runtime** to Execute JavaScript Outside the Browser → Ideal for Back-End Development, Scripts, and Automation.

- **Install LTS Version** → [Node.js Official Website](https://nodejs.org/en)

- **Verify Installation**

  ```bash
  node -v # Prints Node.js Version
  ```

- **Run ANY JavaScript File From the Terminal**:

  ```bash
  node main.js
  ```

- Enable **Auto-Reloading** During Development Using `--watch` Mode:

  ```bash
  node --watch main.js
  ```

  > Automatically Restarts Your Script WHENEVER You Save Changes → Perfect for Fast Iteration.

---

### 🧩 Modules

In Node.js EACH File is Treated as a Separate **Module**, Giving Your Application a Cleaner Structure, Better Organization, and a Scalable Way to Reuse Logic Across Features.

> Think of Modules as **Self-Contained Building Blocks** You Snap Together to Form Bigger Systems.

<br />

#### Benefits

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 175px;">Benefit</th>
        <th style="min-width: 375px;">Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Organized Codebase</b></td>
        <td>Cleaner Structure, Easier Navigation</td>
      </tr>
      <tr>
        <td><b>Compose Software</b></td>
        <td>Build Apps from Small, Focused Pieces</td>
      </tr>
      <tr>
        <td><b>Reusable Pieces</b></td>
        <td>Share Logic Across Projects with Zero Hassle</td>
      </tr>
      <tr>
        <td><b>Abstract Code</b></td>
        <td>Hide Internals and Expose ONLY What's Needed</td>
      </tr>
      <tr>
        <td><b>Isolate Components</b></td>
        <td>Work on One Module WITHOUT Affecting Others</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### Types of Modules

- **Built-In (_Core_) Modules** → Modules that Node.js Ships with Out of Box.

- **Third-Party Modules** → Written by Other Developers that We Can Use in Our Applications.

- **Local Modules** → Modules that We Create In Our Application.

<br />

#### Module Wrapper

EVERY Module's Code is AUTOMATICALLY Wrapped in an **I**mmediately **I**nvoked **F**unction **E**xpression (_IIFE_) Before Execution.

```js
// Your Code:
const os = require("node:os");

// What Node.js ACTUALLY Does (Pseudo-Code):
(function (exports, require, module, __filename, __dirname) {
  const os = require("node:os");
  // Your Module Code Here...
})(module.exports, require, module, filename, dirname);
```

This Wrapper Function Injects Five Useful Parameters, Making Them Feel Like “Globals” INSIDE Each Module:

- **`exports`** → Object Used to Export Functionalities (_Variables, Functions, Classes_) from the Current Module.

- **`require`** → Function Used to Import Other Modules Into the Current Module.

- **`module`** → Object Representing the Current Module.

- **`__filename`** → Absolute Path to the Current Module File.

- **`__dirname`** → Absolute Path to the Directory Containing the Current Module File.

<br />

#### CommonJS

A Module System Built SPECIFICALLY for Node.js → Still Super Common in Backend Projects and Older Codebases.

<br />

**Default Export**

```js
// math.js
const add = (a, b) => a + b;
module.exports = add;
```

<br />

**Named Exports**

```js
// math.js
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;

module.exports = {
  add,
  subtract,
};
```

> Assigning to `exports = ...` DOESN'T Work!
>
> To Avoid Confusion, Prefer **`module.exports`**.

<br />

**Module Imports**

```js
// main.js
const math = require("./math");
console.log(math.add(5, 3)); // 8
```

> The `.js` Extension CAN be Omitted → Node AUTOMATICALLY Resolves It →
>
> This Keeps Imports Clean and Matches Common Project Conventions.

<br />

#### Module Caching

Node.js **Caches EACH Module After the First Import**.

```js
// a.js
console.log("Loaded A");
module.exports = { value: 1 };
```

```js
// main.js
require("./a"); // Loaded A
require("./a"); // NO Log → Cached!
```

- **Behavior** → Importing the SAME Module Multiple Times DOESN'T Re-Execute It.

- **Performance Boost** → Faster Loads After First Use.

- **Shared State** → If a Module Stores Data, ALL Importers Access the SAME Instance.

<br />

#### `node:` Protocol

```js
const os = require("node:os");
```

**Why Use It?**

- **Clarity** → INSTANTLY Shows You're Importing a **Built-In** Module.

- **Absolute URL Format** → Makes the Identifier a Fully Qualified, Standardized Module Specifier.

- **Avoids Conflicts** → Guarantees Node DOESN'T Accidentally Load a Third-Party Package with the Same Name.

  > In Large Codebases or Teams, `node:` Helps Prevent Costly Mistakes.

---

### 🧭 The `path` Module

```js
const path = require("node:path");
```

A Built-In Module that Provides Helpful Utilities for Working with File and Directory Paths.

It Smoothly Handles the Differences in Path Rules between Windows and POSIX (_Linux/macOS_) Systems.

> Windows Uses Backslashes (`\`) and Path Lists Separated by `;`.
>
> POSIX Uses Forward Slashes (`/`) and Path Lists Separated by `:`.

<br />

#### Commonly Used Methods

- **`path.dirname(path)`** → Returns the **Directory Name** of a `path`.

- **`path.basename(path)`** → Returns the **Last Portion** of a `path` (_Usually the File Name_).

- **`path.extname(path)`** → Returns the **Extension** of the `path`, From the Last Period (`.`) to the End.

  > If the Path is a Directory, It Returns an Empty String (`""`).

- **`path.join(...paths)`** → Safely Joins ALL Provided Path Segments and Normalizes the Final Result.

- **`path.resolve(...paths)`** → Converts a Sequence of Segments Into an **Absolute Path**, Starting from the Current Working Directory.

  > Think of It as “Walking Through” Each Segment UNTIL You Reach a Final Absolute Path.

- **`path.isAbsolute(path)`** → Checks if a Path is Absolute (_Returns `true` or `false`_).

---

### 🔣 Character Sets & Encoding

Computers Store and Process EVERYTHING as **Binary Data** → Streams of `0s` and `1s`.

EACH `0` or `1` is Called a **Bit**, the Smallest Unit of Information.

Before a Computer Can Work with ANY Value, It MUST Convert that Value Into Binary
(_e.g., `4` → `0100`_).

> For **Characters**, the Computer Converts the Character → to a **Number** → then Converts that Number → to **Binary**.

<br />

#### Character Sets

Character Sets are **Predefined Lists of Characters**, Each Assigned a UNIQUE Number.

<img src="https://i.postimg.cc/qqzDfTwT/Picsart-25-12-02-22-37-08-873.jpg" style="display: block; max-width: 100%;" alt="ASCII - Binary Character Table" />

> **Two Major Character Sets** → **ASCII** (_Older, Limited_) and **Unicode** (_Modern, Supports ALL Languages_).

<br />

#### Character Encoding

Encoding Defines **HOW** the Numbers from a Character Set are Stored as Binary Data.

**It Determines**:

<div style="overflow-x: auto;">
  <table>
    <tbody>
      <tr>
        <td><b>How Many Bits</b> are Needed</td>
      </tr>
      <tr>
        <td><b>How Characters Map</b> to Bytes</td>
      </tr>
      <tr>
        <td><b>How Multi-Byte Characters are Packed</b></td>
      </tr>
    </tbody>
  </table>
</div>

**UTF-8** (_the MOST Popular Encoding_) Stores Data in **8-bit Bytes**, Using 1–4 Bytes per Character.

> `M` → `077` (_Unicode Code Point_) → `4D` (_Hex_) → `0100 1101` (_Binary_)

---

### ⏳ Buffers

A **Buffer** is a Reserved Chunk of Memory Used to Temporarily Store Raw Binary Data.

<img src="https://i.postimg.cc/sf5PH1s9/Picsart-25-12-02-23-12-51-051.jpg" style="display: block; max-width: 100%;" alt="Streams & Buffers" />

Think of It as a Small Container that Holds Data **Before** It Gets Processed → Especially Useful When the Data Arrives in Pieces (_like Files, Streams, or Network Packets_).

In Node.js, Buffers Play a HUGE Role in Handling Raw Data Efficiently:

```js
// Create a Buffer from a String
const buffer = Buffer.from("Mohamed");

console.log(buffer);
// <Buffer 4d 6f 68 61 6d 65 64>
```

> The Output is Shown in **Hexadecimal** to Keep Logs Compact.

---

### 📁 The `fs` Module

```js
const fs = require("node:fs");
```

A Built-In Core Module that Provides EVERYTHING You Need for Working with the Computer’s File System.

<br />

#### Synchronous vs. Asynchronous Methods

Most `fs` Methods Come in **Two Flavors**:

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 100px;">Type</th>
        <th style="min-width: 325px;">Key Identifier</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b>Asynchronous</b></td>
        <td>Callback-Based or Promise-Based</td>
      </tr>
      <tr>
        <td><b>Synchronous</b></td>
        <td>Ends with <code>Sync</code> (<i>e.g., <code>readFileSync</code></i>)</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

Asynchronous Versions are **Preferred** in Node.js Because They **DON’T Block the Event Loop**, Keeping the Application Fast and Responsive.

ALL Callback-Based Asynchronous Methods Use the Classic **Error-First Callback Pattern**.

> The First Argument is ALWAYS the Error (`err`), and the Second (_If ANY_) is the Actual Result.

<br />

#### File Operations

**`fs.readFile()`**

Asynchronously **Reads the ENTIRE Content** of a File:

```js
fs.readFile(filePath, "utf-8", (err, data) => {
  if (err) console.error(err);
  else console.log(data);
});
```

<br />

**`fs.writeFile()`**

Writes Data to a File. If the File Exists → **OVERWRITTEN**.

If It DOESN'T Exist → **Created AUTOMATICALLY**:

```js
fs.writeFile(filePath, "Hello World!", (err) => {
  if (err) console.error(err);
  else console.log("File Written Successfully!");
});
```

<br />

**`fs.appendFile()`**

Adds Data to the **End** of a File. Creates the File if It DOESN'T Exist:

```js
fs.appendFile(filePath, "Hello World!", (err) => {
  if (err) console.error(err);
  else console.log(`Data Appended to ${filePath}`);
});
```

<br />

**`fs.unlink()`**

Deletes a File Asynchronously:

```js
fs.unlink(filePath, (err) => {
  if (err) console.error(err);
  else console.log(`${filePath} Deleted Successfully!`);
});
```

<br />

**`fs.access()`**

Checks Whether the Program Has the Required Permissions to Access a File:

```js
fs.access(filePath, mode, (err) => {
  if (err) {
    console.error(err);
    return;
  }

  /* Code Here */
});
```

- **`mode`** (_OPTIONAL_) → Combines Permission Flags:

  - `fs.constants.F_OK` → Check if File Exists.

  - `fs.constants.R_OK` → Check Read Permission.

  - `fs.constants.W_OK` → Check Write Permission.

  - `fs.constants.X_OK` → Check Execute Permission.

<br />

#### Directory Operations

**`fs.mkdir()`**

Asynchronously **Creates a New Directory (_Folder_)**:

```js
fs.mkdir(dirPath, { recursive: true }, (err) => {
  if (err) console.error(err);
  else console.log("Directory Created Successfully!");
});
```

> **`recursive`** → If `true`, Node will Automatically Create ANY Missing Parent Directories.

<br />

**`fs.rmdir()`**

Asynchronously **Removes an EMPTY Directory**:

```js
fs.rmdir(dirPath, { recursive: true }, (err) => {
  if (err) console.error(err);
  else console.log("Directory Removed Successfully!");
});
```

> **`recursive`** → If `true`, Node will Remove the Directory and ALL of Its Contents.

<br />

#### Absolute Paths

You SHOULD Prefer **Absolute Paths** When Working with the `fs` Module to Avoid Confusion About Where Files are Being Read or Written:

```js
const path = require("node:path");
const fs = require("node:fs");

// ✅ SAFE — ALWAYS Resolves to a Consistent, Absolute Location
const configPath = path.resolve("./path/example");
fs.readFile(configPath /* ... */);
```

> Absolute Paths Prevent Surprises When Your App's Working Directory Changes,
>
> Something that Commonly Happens in Production Environments.

<br />

#### Promise-Based API

Node.js Provides a Modern, Promise-Based Version of the `fs` Module Located at `fs/promises`:

```js
const fs = require("node:fs/promises");
```

This Makes Asynchronous Code MUCH Cleaner Using `async`/`await`:

```js
async function readFileContent(filePath) {
  try {
    const data = await fs.readFile(filePath, "utf-8");
    console.log("File Content:", data);
  } catch (err) {
    console.error("Error Reading File:", err);
  }
}

readFileContent();
```

> The Promise-Based API Is Great for Readability,
>
> While the Callback-Based API Can Provide Slightly Better Performance in **High-Throughput** Scenarios.

---

### 📢 The `events` Module

The `events` Module Provides the **`EventEmitter`** Class → the Backbone of Node.js’s **Event-Driven Architecture**.

```js
const EventEmitter = require("node:events");
const emitter = new EventEmitter();
```

Events Let Your Application **Signal that Something Happened**, Allowing Other Parts of the Code to React **Asynchronously** WITHOUT Blocking the Program.

> Think of an Event as a “Notification” Your Code Can Subscribe to.

<br />

#### Event Listening

**Listeners** are Functions that Run When a Specific Event Happens:

```js
emitter.on("greet", (name) => {
  console.log(`Hello, ${name}!`);
});
```

> You Can Register MULTIPLE Listeners for the Same Event.

<br />

#### Event Emission

To Trigger an Event, You **Emit** It:

```js
emitter.emit("greet", "Alice"); // Hello, Alice!
emitter.emit("greet", "Bob"); // Hello, Bob!
```

When an Event is Emitted, ALL Registered Listeners for that Event are Invoked in the Order They were Attached.

> The `EventEmitter` Class is EXTENDABLE → Many Core Node.js Modules Inherit from It to Provide Event-Based Functionality.

---

### 🚰 Streams & Pipes

A **Stream** is a Continuous Flow of Data Moving from One Point to Another Over Time (_e.g., Watching a YouTube Video, Reading a Large File, Transferring Data from `fileA` to `fileB`_).

Instead of Loading an ENTIRE File Into Memory, Streams Work with **Small Chunks**, Allowing Node.js to Handle Large or Still-Loading Data **Efficiently and Smoothly**.

> Streams Shine When Data Is Too Big, Too Slow, or Too Continuous to Load ALL at Once.

<br />

#### Four Primary Types of Streams

- **Readable Stream** → a Source from Which **Data Can be Read**:

  ```js
  const readableStream = fs.createReadStream(sourcePath, {
    encoding: "utf-8",
    highWaterMark: 16 * 1024, // Default (16KB)
  });
  ```

  > **`highWaterMark`** → Sets the Maximum Size of the Stream’s Internal Buffer for EACH Chunk.

- **Writable Stream** → a Destination to Which We **Write Data**:

  ```js
  const writableStream = fs.createWriteStream(destinationPath);
  ```

- **Duplex Streams** → Streams that are **Both Readable AND Writable**.

- **Transform Streams** → Streams that Can **Modify OR Transform Data** as It Passes Through (_e.g., Compression, Encryption, Parsing_).

<br />

#### Handling Stream's Events

Streams Inherit from `EventEmitter`, Meaning You Can Attach Listeners to React to What’s Happening Inside the Stream:

```js
readableStream.on("data", (chunk) => {
  console.log(chunk);
  writableStream.write(chunk);
});
```

**Common Readable Stream Events**

- **`'data'`** → Fired Whenever a New **Chunk of Data** is Available (_Listener Receives the `chunk` as an Argument_).

- **`'error'`** → Fired If Something Goes Wrong During Streaming (_Listener Receives the Error Object as an Argument_).

- **`'end'`** → Fired When **ALL Data has been Read** and the Stream Has Reached Its End (_NO More Chunks will Arrive_).

- **`'close'`** → Fired When the Stream and Its Underlying Resources **have been Fully Closed** (_NO More Events Will be Emitted_).

<br />

#### Pipes

`Reading → Processing → Writing` is SUCH a Common Pattern that Node.js Provides a Clean Shortcut: **`.pipe()`**.

A Pipe Connects a **Readable Stream** Directly to a **Writable Stream**:

```js
readableStream.pipe(writableStream);
```

**Pipes Handle Important Internals AUTOMATICALLY**:

- Flow Control.

- Cleanup.

- Backpressure (_Prevents Fast Streams from Overwhelming Slow Ones_).

<br />

#### Chaining Pipes

You Can Pipe Through Multiple Streams as Long as Each One Takes the Previous Stream’s Output.

```js
const zlib = require("node:zlib");

// Transform Stream (Gzip Compression)
const gzip = zlib.createGzip();

// Readable → Transform → Writable
readableStream.pipe(gzip).pipe(fs.createWriteStream("path.txt.gz"));
```

> Chaining Allows Data to Flow Through Multiple Stages,
>
> Transforming, Compressing, Encrypting, or Parsing → ALL Without Storing the Entire File in Memory.

---

### 🕸️ How the Web Works?

<img src="https://i.postimg.cc/tJwRD5rd/Picsart-25-12-03-14-47-47-167.jpg" style="display: block; max-width: 100%;" alt="Client-Server Architecture | Request-Response Model" />

Computers Connected to the Internet Act as EITHER **Clients** or **Servers**:

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 250px;"><b>Clients</b></th>
        <th style="min-width: 250px;"><b>Servers</b></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Devices Like PCs or Mobile Phones Running a Browser or Any Web-Capable Software</td>
        <td>Machines that Store and Serve Web Pages, Files, APIs, and Applications</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### HTTP Protocol

<img src="https://i.postimg.cc/hPcNtNtJ/Picsart-25-12-04-13-26-37-649.png" style="display: block; max-width: 100%;" alt="URL Anatomy" />

**H**yper**T**ext **T**ransfer [**P**rotocol](https://www.geeksforgeeks.org/computer-science-fundamentals/types-of-internet-protocols/) Defines **How Clients and Servers Communicate** Across the Web.

**A Typical Interaction**:

- The **Client Sends an HTTP Request** (_e.g., Asking for a Webpage, API Data, an Image…_).

- The **Server Processes the Request**.

- The **Server Sends Back an HTTP Response** → Status Code, Headers, Body.

  > Because Node.js Can Interact Directly with the Operating System and Network,
  >
  > It Can Create Full Web Servers WITHOUT the Need for External Web-Server Software.

<br />m

#### HTTP Message

<img src="https://i.postimg.cc/65HZnpyj/Picsart-25-12-05-08-35-46-027.jpg" style="display: block; max-width: 100%;" alt="HTTP Message Anatomy" />

- **Request Start Line** → HTTP Method + Request Target + HTTP Version.

- **Response Start Line** → HTTP Version + Status Code + Status Message

- **HTTP Request Headers** → MANY Different Possibilities.

- **Empty Line** → Acts as a Separator Between the Headers and the Body.

- **Request Body** → ONLY When Sending Data to Sever (_e.g., `POST`,`PUT` & `PATCH`_).

- **Response Body** → Exists in MOST Responses.

<br />

#### Static vs. Dynamic vs. API Websites

<img src="https://i.postimg.cc/fRMPtJnw/Picsart-25-12-05-08-09-02-784.jpg" style="display: block; max-width: 100%;" alt="Static vs. Dynamic Websites" />

<br />

<img src="https://i.postimg.cc/5y0BWdZx/Picsart-25-12-05-08-20-58-351.jpg" style="display: block; max-width: 100%;" alt="Server Side Rendered vs. Client Side Rendered" />

---

### 🌐 The `http` Module

The `http` Module Enables You to Create **Web Servers** Capable of Sending and Receiving Data Over the HTTP Protocol.

```js
const http = require("node:http");
```

> The `http` Module Inherits from `EventEmitter`, Which Means HTTP Servers Expose Events You Can Listen to.

<br />

#### Create a Web Server

Calling `.createServer()` Builds a New HTTP Server.

You Provide a **Request Listener** (_a Callback_) that Runs EVERY Time a Client Sends a Request:

```js
const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/plain" });
  // Status Code | Response Headers

  res.end("Hello World!");
  // Response Body
});

// Listen for Incoming Requests
server.listen(3000); // Port Number
```

- **`req`** → Contains Details About the Incoming Request (_URL, Method, Headers, Body, etc._).

- **`res`** → Used to Construct and Send the Response Back to the Client.

  > **`Content-Type`** → Tells the Browser What [Type of Data](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/MIME_types/Common_types) is Being Returned (_HTML, JSON, Text, Images, etc_).

<br />

#### HTML Response & Template

You Can Easily Serve HTML Files and Even Inject Dynamic Values Before Sending the Response:

```js
const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "text/html" });
  const userName = "Mohamed";

  // Absolute Path
  const filePath = path.resolve("./index.html");

  // Reading a File Asynchronously
  fs.readFile(filePath, "utf-8", (err, data) => {
    // HTML Template
    const response = data.replace("{{name}}", userName);
    res.end(response);
  });
});
```

This Lets You Create Simple Templating Logic WITHOUT Any External Libraries.

<br />

#### JSON Response

HTTP Responses Can ONLY Send **Strings** or **`Buffer`** Objects.

To Send an Object, You MUST First Convert It into a JSON String using `JSON.stringify()`:

```js
const server = http.createServer((req, res) => {
  res.writeHead(200, { "Content-Type": "application/json" });

  const obj = {
    message: "Hello from the API!",
    id: 123,
  };

  // JSON Serialization
  res.end(JSON.stringify(obj));
});
```

> Browsers AUTOMATICALLY Parse JSON Responses When the `Content-Type` is `application/json`.

<br />

#### HTTP Routing

Routing Allows a Server to **Respond Differently** Based on the Request **URL** and **HTTP Method**.

```js
const server = http.createServer((req, res) => {
  const { url, method } = req;

  // Simple Routing Logic
  if (url === "/" && method === "GET") {
    res.writeHead(200, { "Content-Type": "text/plain" });
    res.end("Welcome to the Home Page!");
  } else if (url === "/api" && method === "GET") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ message: "API Response" }));
  } else {
    res.writeHead(404, { "Content-Type": "text/plain" });
    res.end("Route NOT Found");
  }
});
```

This Mimics What Modern Frameworks like Express.js Do Internally, But with Plain Node.js Logic.

> `URL + Method` Matching Forms the Core of ANY Routing System.

---

### 📡 [HTTP Status Code](https://http.cat/)

Three-Digit Numbers Returned by a Server In Response to a Client's HTTP Request.

They Indicate the Outcome of the Request, Providing Information About Whether the Request was Successful, Redirected, or Encountered an Error.

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 100px;">Code</th>
        <th style="min-width: 175px;">Category</th>
        <th style="min-width: 375px;">When to Use</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td colspan="3" style="text-align: center;"><b>✅ 2xx - Success (<i>The Good Ones</i>)</b></td>
      </tr>
      <tr>
        <td>200</td>
        <td>OK</td>
        <td>Standard Success Response</td>
      </tr>
      <tr>
        <td>201</td>
        <td>Created</td>
        <td>Resource Created Successfully! (<i>POST/PUT</i>)</td>
      </tr>
      <tr>
        <td>204</td>
        <td>No Content</td>
        <td>Success, but NO Body to Send (<i>DELETE</i>)</td>
      </tr>
      <tr>
        <td colspan="3" style="text-align: center;"><b>❌ 4xx - Client Errors (<i>Your Fault</i>)</b></td>
      </tr>
      <tr>
        <td>400</td>
        <td>Bad Request</td>
        <td>Malformed Request, Validation Failed</td>
      </tr>
      <tr>
        <td>401</td>
        <td>Unauthorized</td>
        <td>Missing/Invalid Authentication</td>
      </tr>
      <tr>
        <td>403</td>
        <td>Forbidden</td>
        <td>Authenticated, but NO Permission</td>
      </tr>
      <tr>
        <td>404</td>
        <td>Not Found</td>
        <td>Resource DOESN'T Exist</td>
      </tr>
      <tr>
        <td>409</td>
        <td>Conflict</td>
        <td>Resource State Conflict (<i>Duplicate, Race Condition</i>)</td>
      </tr>
      <tr>
        <td>422</td>
        <td>Unprocessable Entity</td>
        <td>Semantic Validation Errors (<i>Popular in APIs</i>)</td>
      </tr>
      <tr>
        <td>429</td>
        <td>Too Many Requests</td>
        <td>Rate Limiting</td>
      </tr>
      <tr>
        <td colspan="3" style="text-align: center;"><b>🚨 5xx - Server Errors (<i>Our Fault</i>)</b></td>
      </tr>
      <tr>
        <td>500</td>
        <td>Internal Server Error</td>
        <td>Generic Server Error (<i>Catch-ALL</i>)</td>
      </tr>
      <tr>
        <td>502</td>
        <td>Bad Gateway</td>
        <td>Upstream Server Failed</td>
      </tr>
      <tr>
        <td>503</td>
        <td>Service Unavailable</td>
        <td>Server Down for Maintenance/Overloaded</td>
      </tr>
      <tr>
        <td>504</td>
        <td>Gateway Timeout</td>
        <td>Upstream Server Timeout</td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### CRUD Operations Mapping

```js
// CREATE
POST /users
  → 201 Created (Success)
  → 400 Bad Request (Validation Fail)
  → 409 Conflict (Duplicate)

// READ
GET /users
  → 200 OK (with Data)
  → 404 Not Found (NO User)
GET /users/:id
  → 200 OK (User Found!)
  → 404 Not Found

// UPDATE
PUT /users/:id
  → 200 OK (Updated)
  → 204 No Content (Updated, NO Data)
  → 404 Not Found
  → 409 Conflict

// DELETE
DELETE /users/:id
  → 204 No Content (Success)
  → 404 Not Found
```

<br />

#### Common Scenarios

```js
// Try to Access Protected Route WITHOUT Token
GET /api/admin → 401 Unauthorized

// Try with Invalid Token
GET /api/admin → 401 Unauthorized

// Try with Valid Token, But Insufficient Permissions
GET /api/admin → 403 Forbidden

// EVERYTHING OK
GET /api/admin → 200 OK
```

<br />

#### Form/API Validation

```js
// Missing Required Field
POST /api/users { "name": "" }
  → 422 Unprocessable Entity

// Invalid Email Format
POST /api/users { "email": "not-an-email" }
  → 422 Unprocessable Entity

// Duplicate Email
POST /api/users { "email": "existing@email.com" }
  → 409 Conflict
```

<br />

#### Rate Limiting

```js
// Too Many Requests from Same IP
GET /api/data (100 times in 1 minute)
  → 429 Too Many Requests

// Headers Usually Included:
// Retry-After: 60  // Wait 60 seconds
```

---
