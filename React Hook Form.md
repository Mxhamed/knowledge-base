## 📋 [React Hook Form (_RHF_)](https://youtu.be/u6PQ5xZAv7Q?si=nw_EpSUhfCCcz8Xx)

```bash
npm i react-hook-form
```

Lightweight Library for **Form State, Submission, and Validation** with:

- **Minimal Re-Renders**

- **Less Boilerplate**

- **Improved Performance**

---

### 🏗️ Form Setup & Registration

RHF Manages Input Fields by **Registering Them** into the Form State (_NO Extra State Hooks or Refs Needed_).

> **Keep UI & Logic Separate** → Let RHF Handle form State, Keep Your Components Focused on Layout.

```jsx
import { useForm } from "react-hook-form";

const { register, setFocus } = useForm();
```

<br />

#### `register()`

Connects Inputs to the Form's State + Validation System.

```jsx
<input
  id="username"
  type="text"
  placeholder="Enter Your Username"
  {...register("username")}
/>
```

**`...register("key")` Returns Four Props**:

- **`name`** → Sets `key` as the Field Identifier inside the Form Data.

- **`ref`** → Connects the Input to RHF’s Internals.

- **`onChange`** → Keeps Form State in Sync as You Type.

- **`onBlur`** → Triggers Validation when Field Loses Focus.

<br />

#### `setFocus()`

Programmatically Focus on a Field **WITHOUT Using Refs**.

```jsx
// Focus "username" on Mount
useEffect(() => {
  setFocus("username");
}, [setFocus]);
```

<br />

#### `defaultValues`

Pass an Object to Pre-Fill Inputs, Keys MUST **Match the Field Names** Passed into `register()`.

```jsx
useForm({
  defaultValues: {
    username: "Batman",
    password: "",
    rePassword: "",
  },
});
```

> ALWAYS Define them Upfront to Avoid “Uncontrolled to Controlled” Warnings.

---

### ✔️ Form Validation

RHF Handles Validation **Directly Inside `register()`**, Removing the Need for Extra State or Libraries.

<br />

#### Disable Browser Validation

Prevent Conflicts Between **Browser Defaults** and RHF by Adding the `noValidate` Prop:

```jsx
<form noValidate>{/* Inputs Here */}</form>
```

<br />

#### Basic Validation

Pass an **Object of Rules** as the Second Argument to `register()`:

<div style="overflow-x: auto;">
  <table>
    <thead>
      <tr>
        <th style="min-width: 150px;">Rule</th>
        <th style="min-width: 250px;">Purpose</th>
        <th style="min-width: 300px;">Example</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><code>required</code></td>
        <td>Field MUST NOT be Empty</td>
        <td><code>required: "Username is Required!"</code></td>
      </tr>
      <tr>
        <td><code>minLength</code> / <code>maxLength</code></td>
        <td>Restrict String Length</td>
        <td><code>minLength: { value: 2, message: "Too Short" }</code></td>
      </tr>
      <tr>
        <td><code>min</code> / <code>max</code></td>
        <td>Restrict Numeric Values</td>
        <td><code>min: { value: 18, message: "Must be 18+" }</code></td>
      </tr>
      <tr>
        <td><code>pattern</code></td>
        <td>Validate Format Using a Regex</td>
        <td><code>pattern: { value: /^[A-Z]/, message: "Must Start with Uppercase" }</code></td>
      </tr>
      <tr>
        <td><code>valueAsNumber</code></td>
        <td>Cast Input to a Number</td>
        <td><code>valueAsNumber: true</code></td>
      </tr>
      <tr>
        <td><code>valueAsDate</code></td>
        <td>Cast Input to a Date Object</td>
        <td><code>valueAsDate: true</code></td>
      </tr>
    </tbody>
  </table>
</div>

<br />

#### Example

```jsx
<input
  id="age"
  type="number"
  placeholder="Enter Age"
  {...register("age", {
    valueAsNumber: true, // Auto-Casts to Number
    min: { value: 18, message: "MUST be 18 or Older" },
  })}
/>
```

<br />

#### Displaying Error Messages

Access Validation Errors via **`formState.errors`**:

```jsx
const {
  formState: { errors },
} = useForm();
```

`errors` is an Object that Maps EACH Field Name to Its Error.

```jsx
{
  errors.username && <p>{errors.username.message}</p>;
}
```

---

### 🔎 Custom Validations

When Built-in Rules AREN’T Enough, RHF Lets You Define **Custom Validation Functions** with the `validate` Property.

These Functions Return either:

- **`true`** → Valid ✅

- **String Message** → Error ❌

<br />

#### Single Rule

Use a **Single Function** if You’re Validating Against Another Field or Adding One Custom Condition:

```jsx
const { getValues } = useForm();

const rePasswordValidation = (rePassword) => {
  const currentPassword = getValues("password");

  // Skip Validation if Password is Empty or Invalid
  if (!currentPassword || errors.password) return true;

  // ONLY Check Match if Password is Valid
  return rePassword === currentPassword || "Passwords MUST Match";
};

<input
  id="rePassword"
  type="password"
  placeholder="Confirm Your Password"
  {...register("rePassword", {
    required: "Please Confirm Your Password!",
    validate: rePasswordValidation,
  })}
/>;
```

> `getValues("fieldName")` Lets You Cross-Check Values between Fields (_e.g., Password Confirmation_).

<br />

#### Multiple Rules

For Complex Requirements, Pass an **Object of Functions** to `validate`.

Each Function is Named → Helpful for Debugging + Error Management.

```jsx
const passwordValidation = {
  required: "Password is Required!",
  minLength: {
    value: 8,
    message: "Password MUST be at Least 8 Characters",
  },
  validate: {
    hasLowercase: (password) =>
      /[a-z]/.test(password) || "MUST Contain a Lowercase Letter",
    hasUppercase: (password) =>
      /[A-Z]/.test(password) || "MUST Contain an Uppercase Letter",
    hasNumber: (password) => /\d/.test(password) || "MUST Contain a Number",
    hasSpecialChar: (password) =>
      /[@$!%*?&]/.test(password) ||
      "MUST Contain a Special Character (@$!%*?&)",
  },
};

<input
  id="password"
  type="password"
  placeholder="Enter Your Password"
  {...register("password", passwordValidation)}
/>;
```

> **Centralize Validation Logic** → Extract Rules into Objects/Functions for Reusability and Cleaner Inputs.

> You Can Mix Built-in Rules (_`minLength`, `required`, etc._) with `validate` for **Layered Validation**.

---

### 🎨 Styling Different Form States

RHF Provides Access to Useful State Objects for **Dynamic Styling** (_e.g., Green Borders for Valid Inputs, Red for Invalid_).

```jsx
const {
  formState: { dirtyFields, errors },
} = useForm({
  defaultValues: { username: "" }, // MUST Provide Defaults
  mode: "onTouched",
});
```

- **`dirtyFields`** → Object Tracking Which Fields Have Changed from their Initial `defaultValues`.

- **`mode`** → Controls **When Validation Runs**:

  - **`onSubmit`** → Validate **ONLY** After Submitting (_Default_).

  - **`onTouched`** → After the First Blur, Validate on **Every Change** Until Valid.

<br />

#### Helper Function

```jsx
const getFieldClassName = (fieldName) => {
  const isDirty = dirtyFields[fieldName];
  const hasError = errors[fieldName];

  // ONLY Apply Classes After Interaction
  if (!isDirty) return "";
  return hasError ? "invalid" : "valid";
};
```

<br />

#### Usage Example

```jsx
<input
  id="username"
  className={
    getFieldClassName("username")
  }
  type="text"
  {...register("username", { ... })}
/>
```

---

### 📨 Submission Handling

Handles the **Critical Moment** when Users Submit their Data, Ensuring Everything is Valid and Ready before Processing.

```jsx
const { handleSubmit } = useForm();
```

<br />

#### `handleSubmit(callbackFn)`

- Automatically **Prevents Default Submit Behavior**.

- Runs **Validation**.

- Calls your `callbackFn` ONLY if **ALL Fields are Valid**.

```jsx
// Called with Validated Form Data
const onSubmit = (data) => {
  console.log(data); // { username: "Batman" }
  // Submit Logic Here...
};

// Attach to the <form>
<form onSubmit={handleSubmit(onSubmit)} noValidate>
  {/* Your Form Inputs */}
</form>;
```

<br />

#### Cleaning & Resetting

Use `reset()` to Reset Fields Back to their **Default Values** (_NOT Necessarily Empty Fields_).

Combine with **`isSubmitSuccessful`** to Reset **ONLY after a Successful Submission**.

```jsx
const {
  reset,
  formState: { isSubmitSuccessful },
} = useForm();

useEffect(() => {
  if (isSubmitSuccessful) reset();
}, [isSubmitSuccessful, reset]);
```

<br />

#### Disabling Submit Button

**Disable Submit while Submitting** → Prevent Accidental Double Submissions and Guide the User with Feedback.

```jsx
const {
  formState: { isSubmitting, isValid, isDirty },
} = useForm();

<button type="submit" disabled={isSubmitting || !isValid || !isDirty}>
  {isSubmitting ? "Submitting..." : "Submit"}
</button>;
```

---

### 🏷️ Dynamic Fields

Used for Handling **Arrays of Inputs** (_e.g., Tags, Hobbies, Skills_).

```jsx
import { useForm, useFieldArray } from "react-hook-form";

const { control, register, handleSubmit, setError, clearErrors } = useForm({
  defaultValues: { hobbies: [] },
});

const { fields, append, remove } = useFieldArray({
  control,
  name: "hobbies",
});

const inputRef = useRef(null);

const onSubmit = (data) => {
  console.log(data.hobbies);
  // Example: [{ value: "Coding" }, { value: "Gaming" }]
};

const handleAddTag = (value) => {
  const trimmedValue = value.trim();
  if (!trimmedValue) return;

  // Prevent Duplicates
  const isDuplicate = fields.some((field) => field.value === trimmedValue);
  if (isDuplicate) {
    setError("hobbies", { message: "Duplicate Hobbies are NOT Allowed" });
    return;
  }

  // Append & Clear Errors
  clearErrors("hobbies");
  append({ value: trimmedValue });

  // Reset and Focus Input
  if (inputRef.current) {
    inputRef.current.value = "";
    inputRef.current.focus();
  }
};
```

<br />

#### JSX Example

```jsx
<form onSubmit={handleSubmit(onSubmit)} noValidate>
  <label htmlFor="tag">Hobbies</label>

  <div>
    {/* Render Existing Tags */}
    {fields.map((field, index) => (
      <div key={field.id}>
        <span>{field.value}</span>

        {/* Hidden Input (RHF Tracks It) */}
        <input
          type="hidden"
          {...register(`hobbies.${index}.value` as const, {
            required: "Tag MUST have a Value",
          })}
        />

        {/* Remove Tag */}
        <button
          type="button"
          onClick={() => remove(index)}
          aria-label={`Remove ${field.value}`}
        >
          ×
        </button>
      </div>
    ))}

    {/* Visible Input for Adding Tags */}
    <input
      id="tag"
      ref={inputRef}
      type="text"
      placeholder={fields.length === 0 ? "Add a Hobby..." : ""}
      onKeyDown={(e) => {
        if (e.key === "Enter" || e.key === ",") {
          e.preventDefault();
          handleAddTag(e.currentTarget.value);
        }
      }}
    />
  </div>

  <button type="submit">Submit</button>
</form>
```

<br />

> **`type="button`"** → Prevents Default Form Submission.

> **`as const`** → Preserves the Exact String Type (`"hobbies.0.value"`) instead of Widening it.

---
