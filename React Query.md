## 🏝️ React Query

```bash
npm i @tanstack/react-query
```

Powerful Library for **Managing Remote (_Server_) State** → Simplifies **Fetching, Caching, and Syncing Data**.

---

### ⚙️ Basic Setup

Works like **Context / Redux** → Stores Data in a **Central Place** (_Query Client_) and Shares it via a **Provider Pattern**.

```jsx
// main.jsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";

const queryClient = new QueryClient();

ReactDOM.createRoot(document.getElementById("root")).render(
  <QueryClientProvider client={queryClient}>
    <App />
  </QueryClientProvider>
);
```

- **QueryClient** → The "Brain" that Stores and Manages ALL Queries (_Create ONE per App_).

- **QueryClientProvider** → Makes the Client Available to the Whole App (_ANY Component can Fetch / Mutate Data_).

---

### 📥 `useQuery()`

Primary Hook for **Fetching + Caching** Remote State.

```jsx
import { useQuery } from "@tanstack/react-query";
import { getPosts } from "../services/apiPosts";

const {
  data: posts,
  isPending,
  error,
} = useQuery({
  queryKey: ["posts"],
  queryFn: getPosts,
});
```

> Think of `useQuery()` as the **Go-To Tool** for Syncing your UI with Server Data.

<br />

#### Query States

```jsx
const {
  data, // Successfully Fetched Data
  isPending, // Initial Loading Spinner
  isFetching, // Background Refetch Indicator
  error, // Error Object if Request Failed
  refetch, // Manually Trigger a Refetch
} = useQuery({ ... });
```

<img src="https://i.postimg.cc/Jn73MZds/Picsart-25-08-22-01-36-40-515.png" style="display: block; max-width: 100%;" alt="isPending, isFetching & error Flowchart" />

<br />

#### Essential Options

```jsx
useQuery({
  // REQUIRED:
  queryKey: ["posts", postId], // Unique Identifier
  queryFn: fetchUser, // Promise-Returning Function

  // OPTIONAL:
  staleTime: 5 * 60 * 1000, // Data Stays Fresh for 5 mins
  retry: 3, // Retry Attempts if Failed
  enabled: !!postId, // Conditional Querying
  select: (data) => data.users, // Transform/Filter Fetched Data
});
```

- **`enabled`** → Turns Query On/Off Depending on a Condition (_e.g., ONLY if `postId` Exists_).

- **`select`** → Post-Process the Result before Reaching Your Component.

<br />

#### Caching

**`queryKey`** → Unique Cache Identifier.

- Allows Multiple Components to **Share + Reuse** the Same Data.

- Prevents Duplicate Requests.

  > Include Variables/IDs in the `queryKey` Array to Differentiate between Different Data Items (_e.g., `["user", 42]` vs `["user", 43]`_).

<br />

**Cached Data Can be**:

- **Fresh** → Instantly Reused (_NO Re-Fetch_).

- **Stale** → Marked Old, Triggers a **Background Re-Fetch**.

<br />

**`staleTime`** → Duration (_in Milliseconds_) Before Cached Data Becomes **Stale**.

- `0` (_Default_) → ALWAYS Stale, ALWAYS Re-Fetches.

- `Infinity` → NEVER Stale, Fetch ONLY if Invalidated.

<br />

#### Default Options

**Global Defaults** Can be Applied when Creating the `QueryClient`:

```jsx
new QueryClient({
  defaultOptions: {
    queries: {
      // DEFAULTS:
      staleTime: 0,
      gcTime: 5 * 60 * 1000, // 5 Minutes

      refetchOnWindowFocus: true, // Refetch when Tab Regains Focus
      refetchOnReconnect: true, // Refetch when Network Reconnects
      refetchOnMount: true, // Refetch when Component Mounts

      retry: 3,
    },
  },
});
```

- **`gcTime`** → How Long **Stale Data** Stays in Cache before Cleanup.

---

### ⏳ `useSuspenseQuery()`

A Variant of `useQuery()` that **Guarantees Data Exists** when Accessed.

```jsx
import { useSuspenseQuery } from "@tanstack/react-query";

const { data } = useSuspenseQuery({
  queryKey: ["posts"],
  queryFn: getPosts,
});
```

- With Regular `useQuery()`, `data` May be `undefined` on First Render.

- With `useSuspenseQuery()`, `data` is **ALWAYS Defined** (_NO Need for Optional Chaining_).

<br />

#### Loading with Suspense

Wrap the Component inside a React `Suspense` Boundary for Built-in Loading Fallbacks:

```jsx
<Suspense fallback={<PreLoader />}>
  <SuspenseQueryComponent />
</Suspense>
```

- **`fallback`** → Component Shown UNTIL the Query Resolves.

- **Cleaner UI** → NO Need for `isPending` Checks Inside the Component.

<br />

#### Error Handling

Unlike `useQuery()`, **Errors AREN’T Stored in an `error` Property**.

Instead, they’re **Thrown**, and React Expects you to Handle them with an **Error Boundary**.

```jsx
<ErrorBoundary fallback={<ErrorScreen />}>
  <Suspense fallback={<PreLoader />}>
    <SuspenseQueryComponent />
  </Suspense>
</ErrorBoundary>
```

- **ErrorBoundary** → Catches Errors Thrown by `useSuspenseQuery()`.

- **Suspense** → Handles Loading State.

- Together → Cleaner, Declarative Handling of **Loading + Error** UI.

---

### ♾️ Infinite Querying

Fetch HUGE Data Sets **Incrementally** → Breaking into **Chunks / Pages**.

```jsx
import { useInfiniteQuery } from "@tanstack/react-query";

const {
  data,
  fetchNextPage, // Fetch Next Chunk of Data
  isFetchingNextPage, // Loading State for Pagination
  hasNextPage, // Boolean → Are More Pages Available?
} = useInfiniteQuery({ ... });
```

<br />

#### Setup

```jsx
useInfiniteQuery({
  // REQUIRED:
  queryKey: ["posts"],
  queryFn: ({ pageParam = 1 }) => getPosts({ page: pageParam, limit: 12 }),

  // PAGINATION:
  initialPageParam: 1,
  getNextPageParam: (lastPage) => {
    const { currentPage, hasMore } = lastPage.pagination; // From API Response
    return hasMore ? currentPage + 1 : null;
  },
});
```

- **`pageParam`** → Auto-Passed to `queryFn` → Holds Current Page Number.

- **`initialPageParam`** → The Starting Page (_Usually `1` or `0`_).

- **`getNextPageParam`** → Looks at the Last Page Response to Decide the Next Page.

  - Returns a **Number** (_Next Page Index_) if More Data Exists.

  - Returns **`null`** if NO More Pages (_Stops Infinite Fetching_).

<br />

#### Data Structure

The Return Value has a Special Shape:

```js
console.log(data);

/*
{
  pages: [ // Array of Page Data
    { posts: [...], pagination: {...} }, // Page 1
    { posts: [...], pagination: {...} }, // Page 2
  ],
  pageParams: [1, 2, ...] // The Params Used for Each Page
}
*/
```

- **`pages`** → Each Element = Response of a Page.

- **`pageParams`** → History of Params Passed (_Useful for Debugging_).

<br />

#### Usage

```jsx
<button onClick={fetchNextPage} disabled={!hasNextPage || isFetchingNextPage}>
  {isFetchingNextPage ? "Loading..." : "Load More"}
</button>
```

<br />

#### Flattening Pages

If You Want to Display **ALL Data in a Single List** (_Instead of Separating by Pages_):

```jsx
const allPosts = data.pages.flatMap((page) => page.posts);

return (
  <ul>
    {allPosts.map((post) => (
      <li key={post.id}>{post.title}</li>
    ))}
  </ul>
);
```

- **`flatMap()`** → Combines ALL Pages into a **Single Array**.

- **Cleaner Rendering** → NO Need for Nested `.map()` Calls.

---

### 📤 `useMutation()`

Hook for **"Write" Operations** → (`POST`, `PUT`, `PATCH`, `DELETE`) that Modify Data on the Server.

```jsx
import { useMutation } from "@tanstack/react-query";
import { deletePost } from "../services/apiPosts";

const { mutate, isPending } = useMutation({
  mutationFn: deletePost,
});
```

> Both `queryFn` and `mutationFn` Accept **Only ONE Argument**.
>
> For Multiple Params → Wrap Them in an **Object**.

<br />

#### Mutation States

```jsx
const {
  mutate, // Function to Trigger the Mutation
  data, // Response Data from Successful Mutation
  error, // Error Object if Mutation Failed
  isPending, // True While Mutation in Progress
  reset, // Reset Back to Initial State
} = useMutation({ ... });
```

#### Usage

```jsx
<button onClick={() => mutate(postId)} disabled={isPending}>
  {isPending ? "Deleting..." : "Delete Post"}
</button>
```

> **`mutate(value)`** → Executes the Mutation with the Given Argument.

---

### ♻️ Cache Invalidation

Tells React Query to **Re-Fetch Queries After a Mutation**, keeping the UI in Sync with Server Changes.

```jsx
import { useQueryClient, useMutation } from "@tanstack/react-query";
import { deletePost } from "../services/apiPosts";

const queryClient = useQueryClient();

const mutation = useMutation({
  mutationFn: deletePost,

  onSuccess: () => {
    // ✅ Refetch Posts After Deletion
    queryClient.invalidateQueries({ queryKey: ["posts"] });
  },

  onError: (error) => {
    console.error("❌ Failed to Delete Post:", error.message);
  },

  onSettled: (data, error) => {
    // ALWAYS Runs → Success OR Error
    console.log("Mutation Finished", { data, error });
  },
});
```

**`.invalidateQueries({ ... })`** → Marks Matching Queries as **Stale**, Triggering an Automatic Re-Fetch the Next Time They’re Used (_Returns a Promise if you want to `await` it_).

<br />

#### `invalidateQueries` Options

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 325px;">Example</th>
        <th style="min-width: 300px;">Effect</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><b><code>.invalidateQueries({ queryKey: ["posts"] })</code></b></td>
        <td>Invalidates ALL Queries Starting With <code>["posts"]</code> → (<i>e.g. <code>["posts"]</code>, <code>["posts", 12]</code>, <code>["posts", id]</code></i>)</td>
      </tr>
      <tr>
        <td><b><code>.invalidateQueries({ queryKey: ["posts"], exact: true })</b></code></td>
        <td>Invalidates <b>ONLY</b> the Query with Key <code>["posts"]</code></td>
      </tr>
      <tr>
        <td><b><code>.invalidateQueries()</b></code></td>
        <td>Invalidates the <b>Entire Cache</b> (<i>AVOID Unless Necessary ⚠️</i>)</td>
      </tr>
    </tbody>
  </table>
</div>

---

### ⚡ Optimistic Update

A Technique to Enhance User Experience by **IMMEDIATELY Updating the UI** to Reflect the **Anticipated Success** of an Operation, Before the Server Confirms It.

<br />

#### Implementation Steps

**1. Define the Mutation with Lifecycle Callbacks**

```jsx
const key = ["posts"];
const queryClient = useQueryClient();

useMutation({
  mutationFn: addPost, // Example API Call
  onMutate: () => {},
  onError: () => {},
  onSettled: () => {},
});
```

- **`onMutate`** → Runs _Before_ the Mutation Function. Receives the Same Arguments you Pass to `mutate()`.

- **`onError`** → Runs if the Mutation Fails (_Good for Rollbacks_).

- **`onSettled`** → Runs on BOTH Success and Error (_Final Cleanup_).

<br />

**2. Optimistically Update in `onMutate`**

```jsx
onMutate: (newPost) => {
  // 1️⃣ Cancel Ongoing Re-Fetches → Prevents Overwriting Our Optimistic Update
  queryClient.cancelQueries({ queryKey: key });

  // 2️⃣ Snapshot Current Cache → Store it to Rollback if Something Fails
  const oldPosts = queryClient.getQueryData(key);

  // 3️⃣ Update the Cache Optimistically
  queryClient.setQueryData(key, (prev) => [...prev, newPost]);

  // 4️⃣ Return Context (Available in onError / onSettled)
  return { oldPosts };
},
```

> **Why Cancel Queries?**
>
> If a Background Re-Fetch is In-Flight, It Could Overwrite Your Optimistic Update with **Stale Data**. Cancelling Ensures Your Update Sticks Until You Decide Otherwise.

<br />

**3. Rollback on Error**

```jsx
onError: (_error, _newPost, context) => {
  // Rollback to the Snapshot Saved in onMutate
  if (context?.oldPosts) {
    queryClient.setQueryData(key, context.oldPosts);
  }
},
```

Here the `context` Parameter Contains WHATEVER you **Returned from `onMutate`**, Making Rollbacks Possible.

<br />

**4. Invalidate on Settled**

```jsx
onSettled: () => {
  // Re-Fetch from Server to Ensure Cache is Fresh
  queryClient.invalidateQueries({ queryKey: key });
},
```

This Ensures the UI Reflects the **Actual Server State** after Success or Rollback.

---

### 🛠️ DevTools

```bash
npm i @tanstack/react-query-devtools
```

A Dedicated Interface inside the Browser to **Monitor**, **Inspect**, and **Interact** with your Application's Data Fetching + Caching.

<br />

#### Benefits

- **Query & Mutation Visualization** → See ALL Active Queries and Mutations Organized by **Query Keys**.

- **Data Explorer** → Inspect Cached Data for ANY Query (_like a Network Tab for State_).

- **Detailed Query Information** → Status, Observers, Last Updated, Retry Attempts, and More.

<br />

#### Quick Access Setup

```jsx
<QueryClientProvider client={queryClient}>
  <ReactQueryDevtools
    initialIsOpen={false} // Start Closed
    buttonPosition="bottom-left" // Toggle Button Position
  />{" "}
  {/* MUST Be the First Child */}
  <App />
</QueryClientProvider>
```

> DevTools are **Automatically Excluded** from Production Builds.

---

### 🏭 Options Factories

Extract ANY React Query **Options Object** into a Separate File → Makes them **Reusable**, **Centralized**, and Keeps Components **Clean**.

```js
// postQueries.js
import { queryOptions } from "@tanstack/react-query";
import { getPosts } from "../services/apiPosts";

export const postsQueryOptions = (options = {}) =>
  queryOptions({
    ...options,
    queryKey: ["posts"],
    queryFn: getPosts,
    // Default Configs (staleTime, gcTime, etc.)
  });

export const createPostOptions = (options = {}) => ({
  // Could Use mutationOptions() Instead of queryOptions()
});
```

<br />

#### Benefits

- **Single Source of Truth** → Centralized Query Keys (_NO More Typos_).

  ```js
  // Access Key Anywhere
  console.log(postsQueryOptions().queryKey); // ["posts"]
  ```

- **Reusability** → Import the Same Options Across Multiple Components.

- **Cleaner Components** → UI Stays Focused on Rendering, NOT Query Config.

<br />

#### Usage

```jsx
import { useQuery } from "@tanstack/react-query";
import { postsQueryOptions } from "./postQueries";

function PostsList() {
  const { data: posts } = useQuery(postsQueryOptions());

  return (
    <div>
      {posts?.map((post) => (
        <p key={post.id}>{post.title}</p>
      ))}
    </div>
  );
}
```

---
