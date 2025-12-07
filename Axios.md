## 📡 Axios

```bash
npm i axios
```

Library for **Making HTTP Requests**, but UNLIKE `fetch()` it:

- Works in **ALL Browsers**.

- Automatically **Stringifies & Parses JSON**.

- **Throws Errors** for Non-`2xx` Status Codes.

- Built-In **Timeout Configuration**.

- Built-In **Upload/Download Progress Tracking**.

---

### 🌍 Instances & Globals

```js
import axios from "axios";

// Create a Base Instance for a Specific API
const apiClient = axios.create({
  baseURL: "https://api.example.com/v1",
  timeout: 10 * 1000, // 10 Seconds
});
```

> ALWAYS Name the Instance Based on its Purpose (_e.g., `authClient`, `paymentClient`_).

```js
// Set Default Headers for ALL Requests from this Instance
apiClient.defaults.headers.common["X-API-Key"] = "your-api-key-here";
apiClient.defaults.headers.post["Content-Type"] = "application/json";
apiClient.defaults.headers.get["Accept"] = "application/json";
```

---

### 🔧 Methods

Axios Methods Map to Standard HTTP Verbs.
Each Method Accepts up to **3 Arguments**:

```ts
axios.method(URL, [data], [config]);
```

- **`URL`** → Endpoint String.

- **`data`** → Request Body (_for `POST`, `PUT`, `PATCH`_).

  > To Omit the `data`, Pass **`null`**.

- **`config`** → Object for Headers, Params, Timeout, etc.

  ```js
  // Common `config` Options:
  {
    headers: { ... }, // Custom Headers
    params: { ... }, // URL Query Params
    timeout: 5 * 1000, // Timeout in ms
    signal: abortSignal, // For Cancelling the Request
  }
  ```

<br />

#### `GET`

```js
// Basic GET
apiClient.get("/users");
```

<br />

#### `POST`

```js
// Basic POST with Body
apiClient.post("/users", { name: "Alice", age: 25 });
```

<br />

#### `PUT` / `PATCH`

```js
// Update Entire Resource
apiClient.put(
  "/users/1",
  { name: "Alice Updated" },
  {
    headers: { Authorization: "Bearer token" },
  }
);

// Partial Update
apiClient.patch(
  "/users/1",
  { age: 26 },
  {
    headers: { "X-Source": "mobile-app" },
  }
);
```

<br />

#### `DELETE`

```js
// Basic DELETE with Config
apiClient.delete("/users/1", {
  headers: { Authorization: "Bearer token" },
  params: { force: true },
});
```

> `GET` and `DELETE` DON'T Have Request Bodies → Data Goes in `config` ONLY.

---

### 🚫 Request Cancellation

Use the **Modern `AbortController()`** to Cancel Axios Requests (_Instead of the Deprecated Cancel Tokens_).

```js
const controller = new AbortController();

await apiClient.get("/users", {
  signal: controller.signal, // Attach Abort Signal
});

// Cancel the Request
controller.abort("User Navigated Away");
```

> Useful for **Search Bars**, **Component Unmounts**, or Avoiding **Race Conditions** (_e.g., Fast Tab Switching_).

---

### 🪲 Error Handling

Axios **Wraps ALL Errors** into a Single `error` Object, But different Cases Require different Handling.

```js
// Abort Error
if (axios.isCancel(error)) {
  console.warn("Request Cancelled:", err.message);
}

// Timeout Error
else if (error.code === "ECONNABORTED") {
  console.warn("Request Timed Out!");
}

// Non-2xx Response (Server Error / Validation Error)
else if (error.response) {
  const { data, status, headers } = error.response;
  console.error("Server Error:", status, data, headers);
}

// Request Made but NO Response (Network Down, CORS, Timeout, Aborted)
else if (error.request) {
  console.error("NO Response:", error.request);
}

// Config / Setup Error
else {
  console.error("Error:", error.message);
}
```

---
