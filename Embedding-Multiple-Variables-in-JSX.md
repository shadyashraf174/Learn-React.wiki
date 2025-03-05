# Embedding Multiple Variables in JSX

## Overview
In React, you can embed multiple JavaScript variables inside a single JSX element using curly braces `{}`. This allows for dynamic content generation and mixing plain text with variable values. Additionally, as components grow in complexity, a common pattern emerges: performing computations or generating values at the top of the component and then rendering them in JSX at the bottom.

---

## Embedding Multiple Variables

### Example: Displaying Name and Age
You can include multiple variables inside a single JSX element by separating them with plain text or spaces. For example:
```javascript
function App() {
  const name = "Samantha";
  const age = 23;

  return (
    <h1>
      Hi, my name is {name} and my age is {age}.
    </h1>
  );
}
```
This will render:
```
Hi, my name is Samantha and my age is 23.
```

### Mixing Plain Text with Variables
You can mix plain text with variables to create more readable and meaningful output. For instance:
```javascript
function App() {
  const name = "Samantha";
  const age = 23;

  return (
    <h1>
      Hi, my name is {name}. And my age is {age}.
    </h1>
  );
}
```
This will render:
```
Hi, my name is Samantha. And my age is 23.
```

React automatically combines the variables and plain text into a cohesive string.

---

## Common Component Pattern

As you work with React components, you'll notice a recurring structure:

1. **Function Declaration**: Define the component function.
2. **Variable Initialization/Computation**: At the top of the component, declare variables or perform computations to determine what should be displayed.
3. **JSX Rendering**: Use the variables within JSX to dynamically display content.

### Example of the Pattern
Here’s an example that demonstrates this pattern:
```javascript
function App() {
  // Step 1: Declare variables or perform computations
  const name = "Samantha";
  const age = 23;
  const greeting = `Hi, my name is ${name}. And my age is ${age}.`;

  // Step 2: Return JSX with embedded variables
  return (
    <div>
      <h1>{greeting}</h1>
      <p>Here's some additional information:</p>
    </div>
  );
}
```

### Explanation
- **Step 1**: Variables (`name`, `age`, `greeting`) are defined at the top of the component. These variables store the data or computed values that will be used in the JSX.
- **Step 2**: The `return` statement contains JSX where the variables are embedded using curly braces `{}`.

---

## Key Takeaways

1. **Embedding Variables**: You can include multiple variables inside a single JSX element by using curly braces `{}`. These variables can be mixed with plain text to create dynamic content.
2. **Common Component Structure**:
   - Perform computations or declare variables at the top of the component.
   - Use these variables in JSX to dynamically generate the UI.
3. **Dynamic Content**: This approach makes it easy to build flexible and reusable components by separating logic (variable declaration) from presentation (JSX).

By following this pattern, your components will become more organized and easier to maintain as they grow in complexity.