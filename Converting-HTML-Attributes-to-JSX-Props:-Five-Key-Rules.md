# Converting HTML Attributes to JSX Props: Five Key Rules

## Overview
When transitioning from plain HTML to JSX in React, certain adjustments must be made to ensure that attributes work correctly. Below are the five key rules for converting HTML attributes into JSX props.

---

## Rule 1: Use CamelCase for Prop Names

### Explanation
In JSX, all prop names follow camelCase notation. If an HTML attribute consists of multiple words joined together (e.g., `maxlength`, `autocapitalize`), it should be written in camelCase when used in JSX.

#### Examples:
- **HTML**: `<input maxlength="50" />`
- **JSX**: `<input maxLength={50} />`

- **HTML**: `<textarea autocapitalize="on" />`
- **JSX**: `<textarea autoCapitalize="on" />`

---

## Rule 2: Provide Numbers as JavaScript Values

### Explanation
In HTML, numeric attributes are often provided as strings. In JSX, numbers should be passed as JavaScript values using curly braces `{}`.

#### Example:
- **HTML**: `<input maxlength="5" />`
- **JSX**: `<input maxLength={5} />`

If you pass a number as a string (e.g., `maxLength="5"`), it may still work but will generate a warning in the console. Always use curly braces to avoid potential issues.

---

## Rule 3: Boolean Attributes Are Simplified

### Explanation
In HTML, boolean attributes like `spellcheck` can be written as strings (`true` or `false`). In JSX, you can write the prop name by itself for `true` or use `{false}` for `false`.

#### Examples:
- **HTML**: `<input spellcheck="true" />`
- **JSX**: `<input spellCheck />` (equivalent to `spellCheck={true}`)

- **HTML**: `<input spellcheck="false" />`
- **JSX**: `<input spellCheck={false} />`

---

## Rule 4: Replace `class` with `className`

### Explanation
In HTML, the `class` attribute is used for applying CSS styles. In JSX, this is replaced with `className` to avoid conflicts with the `class` keyword in JavaScript.

#### Example:
- **HTML**: `<div class="container">`
- **JSX**: `<div className="container">`

This change ensures compatibility with JavaScript syntax and avoids confusion.

---

## Rule 5: Inline Styles Use JavaScript Objects

### Explanation
In HTML, inline styles are provided as strings. In JSX, styles are passed as JavaScript objects with camelCased property names.

#### Examples:
- **HTML**: `<div style="border: 1px solid blue; padding: 10px;">`
- **JSX**:
```javascript
<div 
  style={{ border: "1px solid blue", padding: "10px" }} 
/>
```

### Key Points:
- Use curly braces `{}` to wrap the style object.
- Property names must be written in camelCase (e.g., `text-decoration` becomes `textDecoration`).
- Values are strings or numbers, depending on the property.

#### Example Conversion:
- **HTML**: `style="padding-top: 10px;"`
- **JSX**: `style={{ paddingTop: "10px" }}`

---

## Summary of Key Differences

| HTML Attribute         | JSX Equivalent         | Notes                                                                 |
|------------------------|------------------------|----------------------------------------------------------------------|
| `maxlength`            | `maxLength={50}`      | Use camelCase and provide the value as a JavaScript number.           |
| `spellcheck`           | `spellCheck` or `spellCheck={false}` | Write the prop name for `true` or use `{false}` for `false`.          |
| `class`                | `className="container"` | Avoid conflicts with the `class` keyword in JavaScript.               |
| `style`                | `style={{...}}`       | Use JavaScript objects with camelCased property names.               |

---

## Practical Example: Applying All Rules

Here’s an example of translating an HTML snippet into JSX while following the rules:

#### HTML:
```html
<input type="text" maxlength="10" spellcheck="true" class="input-field" style="border: 1px solid red;" />
```

#### JSX:
```javascript
<input 
  type="text" 
  maxLength={10} 
  spellCheck 
  className="input-field" 
  style={{ border: "1px solid red" }} 
/>
```

---

## Conclusion

By understanding and applying these five rules, you can effectively translate HTML attributes into JSX props. While the rules may seem overwhelming at first, React provides helpful warnings in the console, and your code editor will guide you through the process. As you gain more experience, these translations will become second nature.

Throughout the course, we will revisit these rules and provide additional examples to reinforce your understanding. For now, focus on being aware of these guidelines and how they differ from traditional HTML.