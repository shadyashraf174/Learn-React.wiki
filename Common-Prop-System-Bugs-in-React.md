# **Common Prop System Bugs in React**

---

### **1. Overview**
As you begin working with the props system in React, you may encounter several common issues. This guide highlights the most frequent problem developers face when passing props between components and provides strategies to debug and resolve these issues.

---

### **2. The Most Common Issue**
The primary issue arises when the **attribute names** used in the parent component do not match the **prop names** expected by the child component. This mismatch can lead to unexpected behavior or missing data in the rendered output.

---

### **3. Understanding the Problem**
#### **3.1 Attribute Names Are Developer-Defined**
- When passing props from a parent to a child, the attribute names (e.g., `title`, `handle`) are defined by the developer.
- These names must match exactly between the parent and child components, including spelling and capitalization.

#### **3.2 Example of a Mismatch**
Consider the following scenario:
- **Parent Component (`App.js`)**:
  ```jsx
  <ProfileCard tatle="Alexa" handle="@alexa99" />
  ```
- **Child Component (`ProfileCard.js`)**:
  ```jsx
  function ProfileCard({ title, handle }) {
    return (
      <div>
        <div>Title is {title}</div>
        <div>Handle is {handle}</div>
      </div>
    );
  }
  ```
- In this case, the parent uses `tatle` instead of `title`. As a result:
  - The `ProfileCard` component receives an object like `{ tatle: "Alexa", handle: "@alexa99" }`.
  - Since the `ProfileCard` expects `title` and not `tatle`, `props.title` will be `undefined`.

#### **3.3 Rendering Behavior**
- If a prop is `undefined`, it will not render anything in the browser.
- For example, the output might look like:
  ```
  Title is 
  Handle is @alexa99
  ```

---

### **4. Debugging Strategies**
#### **4.1 Verify Prop Names**
- Always ensure that the attribute names in the parent match the prop names in the child.
- Example:
  - Parent: `<ProfileCard title="Alexa" handle="@alexa99" />`
  - Child: `function ProfileCard({ title, handle }) { ... }`

#### **4.2 Use Console Logs**
- Add a `console.log` statement in the child component to inspect the received props:
  ```jsx
  function ProfileCard({ title, handle }) {
    console.log("Props:", { title, handle });
    return (
      <div>
        <div>Title is {title}</div>
        <div>Handle is {handle}</div>
      </div>
    );
  }
  ```
- This allows you to verify whether the correct data is being passed.

#### **4.3 Check for Typos**
- Common mistakes include:
  - Misspelled attribute names (e.g., `tatle` instead of `title`).
  - Incorrect capitalization (e.g., `Title` instead of `title`).

#### **4.4 Use PropTypes for Validation**
- Define expected prop types in the child component to catch errors early:
  ```jsx
  import PropTypes from 'prop-types';

  function ProfileCard({ title, handle }) {
    return (
      <div>
        <div>Title is {title}</div>
        <div>Handle is {handle}</div>
      </div>
    );
  }

  ProfileCard.propTypes = {
    title: PropTypes.string.isRequired,
    handle: PropTypes.string.isRequired,
  };
  ```
- This ensures that the correct props are provided and alerts you if they are missing or incorrect.

---

### **5. Practical Example**
#### **5.1 Incorrect Prop Name**
- **Parent Component**:
  ```jsx
  <ProfileCard tatle="Alexa" handle="@alexa99" />
  ```
- **Child Component**:
  ```jsx
  function ProfileCard({ title, handle }) {
    return (
      <div>
        <div>Title is {title}</div>
        <div>Handle is {handle}</div>
      </div>
    );
  }
  ```
- **Output**:
  ```
  Title is 
  Handle is @alexa99
  ```

#### **5.2 Correct Prop Name**
- **Parent Component**:
  ```jsx
  <ProfileCard title="Alexa" handle="@alexa99" />
  ```
- **Child Component**:
  ```jsx
  function ProfileCard({ title, handle }) {
    return (
      <div>
        <div>Title is {title}</div>
        <div>Handle is {handle}</div>
      </div>
    );
  }
  ```
- **Output**:
  ```
  Title is Alexa
  Handle is @alexa99
  ```

---

### **6. Best Practices**
1. **Consistent Naming**:
   - Use clear and descriptive names for props.
   - Stick to a consistent naming convention across your project.

2. **PropTypes Validation**:
   - Use `PropTypes` to define and validate expected prop types.
   - This helps catch errors during development.

3. **Console Logging**:
   - Add `console.log` statements in the child component to inspect received props.

4. **React Developer Tools**:
   - Use the React Developer Tools extension to visualize the component tree and inspect props.

---

### **7. Key Takeaways**
- Ensure that attribute names in the parent match the prop names in the child.
- Use debugging tools like `console.log` or React Developer Tools to verify prop values.
- Leverage `PropTypes` for prop validation to prevent runtime errors.

---

### **8. Conclusion**
Prop mismatches are one of the most common issues when starting with React. By carefully verifying prop names, using validation tools, and leveraging debugging techniques, you can avoid these pitfalls and build robust applications.

---

### **9. Tags**
React, Props, Debugging, PropTypes, Component Communication