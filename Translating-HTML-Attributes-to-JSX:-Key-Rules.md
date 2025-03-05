# Translating HTML Attributes to JSX: Key Rules

## Overview
When transitioning from plain HTML to JSX in React, certain adjustments must be made to ensure that HTML attributes work correctly. Below are the key rules for translating HTML attributes into JSX props.

---

## Rule 1: Use CamelCase for Prop Names

### Explanation
In JSX, all prop names follow camelCase notation. If an HTML attribute consists of multiple words joined together (e.g., `maxlength`, `autocapitalize`, or `novalidate`), it should be written in camelCase when used in JSX.

#### Examples:
- **HTML**: `<input maxlength="50" />`
- **JSX**: `<input maxLength={50} />`

- **HTML**: `<textarea autocapitalize="on" />`
- **JSX**: `<textarea autoCapitalize="on" />`

- **HTML**: `<form novalidate />`
- **JSX**: `<form noValidate />`

### Why This Matters
React enforces camelCase for props to align with JavaScript conventions and improve readability.

### How React Helps
If you forget to use camelCase, React will often provide a warning in the browser's console. For example:
```
Warning: Invalid DOM property 'autofocus'. Did you mean 'autoFocus'?
```

#### Example:
```javascript
<textarea autoFocus />
```
After applying camelCase, the `autoFocus` attribute works as expected, focusing the textarea automatically when the page loads.

---

## Remaining Rules (Brief Overview)

### Rule 2: Boolean Attributes Require Explicit Values
In HTML, boolean attributes like `checked` or `disabled` can be written without values. In JSX, they must be explicitly set to `true` or `false`.

#### Examples:
- **HTML**: `<input disabled />`
- **JSX**: `<input disabled={true} />`

If the attribute is not needed, set it to `false`:
```javascript
<input disabled={false} />
```

---

### Rule 3: Replace Certain Attribute Names
Some HTML attributes have different names in JSX due to conflicts with JavaScript reserved words or conventions.

| HTML Attribute | JSX Equivalent |
|----------------|----------------|
| `class`        | `className`    |
| `for`          | `htmlFor`      |

#### Examples:
- **HTML**: `<div class="container">`
- **JSX**: `<div className="container">`

- **HTML**: `<label for="name">Name</label>`
- **JSX**: `<label htmlFor="name">Name</label>`

---

### Rule 4: Style Attributes Use JavaScript Objects
The `style` attribute in HTML accepts a string of CSS declarations. In JSX, it requires a JavaScript object with camelCased property names.

#### Example:
- **HTML**: `<div style="border: 1px solid red; padding: 10px;">`
- **JSX**:
```javascript
<div style={{ border: "1px solid red", padding: "10px" }} />
```

---

### Rule 5: Event Handlers Use CamelCase and Functions
Event handlers in HTML are written as attributes (e.g., `onclick`). In JSX, they use camelCase and require functions instead of strings.

#### Example:
- **HTML**: `<button onclick="alert('Hello')">Click Me</button>`
- **JSX**:
```javascript
<button onClick={() => alert("Hello")}>Click Me</button>
```

---

## Summary of Key Differences

| HTML Attribute         | JSX Equivalent         | Notes                                                                 |
|------------------------|------------------------|----------------------------------------------------------------------|
| `maxlength`            | `maxLength`           | Use camelCase for multi-word attributes.                             |
| `disabled`             | `disabled={true}`     | Boolean attributes require explicit values (`true` or `false`).       |
| `class`                | `className`           | Avoid conflicts with JavaScript reserved words.                      |
| `for`                  | `htmlFor`             | Reserved word conflict resolution.                                   |
| `style`                | `style={{...}}`       | Use JavaScript objects for inline styles.                            |
| `onclick`              | `onClick={() => {}}`  | Use camelCase and pass a function for event handling.                 |

---

## Practical Example: Applying All Rules

Here’s an example of translating an HTML snippet into JSX while following the rules:

#### HTML:
```html
<div class="container" style="background-color: blue;" onclick="handleClick()">
  <input type="text" maxlength="10" disabled />
  <label for="email">Email</label>
</div>
```

#### JSX:
```javascript
<div 
  className="container" 
  style={{ backgroundColor: "blue" }} 
  onClick={handleClick}
>
  <input type="text" maxLength={10} disabled={true} />
  <label htmlFor="email">Email</label>
</div>
```

---

## Conclusion

By understanding and applying these five rules, you can effectively translate HTML attributes into JSX props. While the rules may seem overwhelming at first, React provides helpful warnings in the console to guide you. As you gain more experience, these translations will become second nature.