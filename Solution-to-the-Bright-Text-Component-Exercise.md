# **Solution to the Bright Text Component Exercise**

---

### **1. Overview**
This guide explains the solution to an exercise where a parent component (`App`) customizes child components (`BrightText`) using props. The focus is on passing a `color` prop to each instance of `BrightText` to modify its behavior.

---

### **2. Problem Statement**
The exercise involves:
- A parent component (`App`) rendering three instances of a child component (`BrightText`).
- Customizing each `BrightText` instance by passing a `color` prop with values: `red`, `green`, and `blue`.

---

### **3. Solution Approach**
#### **3.1 Understanding the `BrightText` Component**
- By examining the `BrightText.js` file, you can see that the component uses **destructuring** to extract a `color` prop from the `props` object:
  ```jsx
  function BrightText({ color }) {
    return <div style={{ color }}>Customized Text</div>;
  }
  ```
- The `color` prop determines the text color displayed by the component.

#### **3.2 Implementing the Solution in `App.js`**
- In the `App` component, add the `color` prop to each `<BrightText>` instance:
  ```jsx
  function App() {
    return (
      <div>
        <BrightText color="red" />
        <BrightText color="green" />
        <BrightText color="blue" />
      </div>
    );
  }
  ```

#### **3.3 Result**
- Each `<BrightText>` instance now displays text in the specified color:
  - First instance: Red text.
  - Second instance: Green text.
  - Third instance: Blue text.

---

### **4. Key Concepts**
#### **4.1 Destructuring Props**
- Destructuring allows you to extract specific properties from the `props` object directly in the function's parameter list:
  ```jsx
  function Component({ prop1, prop2 }) {
    // Use prop1 and prop2 directly
  }
  ```

#### **4.2 Passing Props**
- Props enable customization of reusable components:
  - Parent component (`App`) defines the props.
  - Child component (`BrightText`) uses the props to adjust its behavior.

#### **4.3 Reading Component Requirements**
- To determine what props a component expects:
  - Check the component's code for destructured props or usage of `this.props`.
  - Refer to documentation or exercise instructions.

---

### **5. Final Code**
#### **`BrightText.js`**
```jsx
function BrightText({ color }) {
  return <div style={{ color }}>Customized Text</div>;
}

export default BrightText;
```

#### **`App.js`**
```jsx
function App() {
  return (
    <div>
      <BrightText color="red" />
      <BrightText color="green" />
      <BrightText color="blue" />
    </div>
  );
}

export default App;
```

---

### **6. Why This Works**
- The `color` prop passed from `App` is used by `BrightText` to dynamically style its content.
- This approach ensures reusability and flexibility, as the same `BrightText` component can display different colors based on the props it receives.

---

### **7. Next Steps**
- Experiment with additional props (e.g., `size`, `text`) to further customize the `BrightText` component.
- Explore more advanced React concepts, such as state management and event handling.

---

### **8. Tags**
React, Props, Destructuring, Customization, Reusability