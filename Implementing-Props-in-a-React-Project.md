# **Implementing Props in a React Project**


### **1. Overview**
This guide demonstrates how to use the **props system** in React to customize multiple instances of a reusable component (`ProfileCard`). By passing unique data from the parent (`App`) to each child, we ensure that each card displays distinct content.

---

### **2. Problem Statement**
Currently, all three `ProfileCard` components display identical content. To enhance functionality:
- Pass unique props (e.g., `title`, `handle`) to each `ProfileCard`.
- Ensure each card dynamically renders its respective data.

---

### **3. Solution Approach**
#### **3.1 Goal**
Customize the three `ProfileCard` instances to display:
- Card 1: Title = "Alexa", Handle = "@Alexa99"
- Card 2: Title = "Cortana", Handle = "@Cortana32"
- Card 3: Title = "Siri", Handle = "@Siri01"

#### **3.2 Steps**
1. **Define Props in Parent (`App`)**:
   - Add attributes (`title`, `handle`) to each `<ProfileCard>` instance.
2. **Collect Props into Objects**:
   - React automatically gathers these attributes into separate `props` objects for each instance.
3. **Pass Props to Child (`ProfileCard`)**:
   - The `props` object is passed as the first argument to the `ProfileCard` function.
4. **Access and Use Props in Child**:
   - Inside `ProfileCard`, access the `props` object to dynamically render content.

---

### **4. Code Implementation**
#### **4.1 Parent Component (`App.js`)**
```jsx
function App() {
  return (
    <div>
      <ProfileCard title="Alexa" handle="@Alexa99" />
      <ProfileCard title="Cortana" handle="@Cortana32" />
      <ProfileCard title="Siri" handle="@Siri01" />
    </div>
  );
}
```
- Each `<ProfileCard>` receives unique `title` and `handle` props.

#### **4.2 Child Component (`ProfileCard.js`)**
```jsx
function ProfileCard(props) {
  return (
    <div className="card">
      <h3>{props.title}</h3>
      <p>Twitter: {props.handle}</p>
    </div>
  );
}
```
- The `props` object is used to dynamically display the `title` and `handle`.

---

### **5. Key Concepts**
#### **5.1 Attribute Naming**
- When creating custom components, you can choose meaningful attribute names (e.g., `title`, `handle`).
- These names are not predefined by React unless they conflict with reserved keywords.

#### **5.2 Data Flow**
- **Step 1**: Define attributes in the parent component.
- **Step 2**: React collects these attributes into a `props` object.
- **Step 3**: The `props` object is passed to the child component.
- **Step 4**: The child component accesses and uses the `props` object.

#### **5.3 Example of Props Flow**
| **Parent (`App`)** | **Props Object** | **Child (`ProfileCard`)** |
|---------------------|------------------|---------------------------|
| `<ProfileCard title="Alexa" handle="@Alexa99" />` | `{ title: "Alexa", handle: "@Alexa99" }` | `<h3>Alexa</h3><p>Twitter: @Alexa99</p>` |

---

### **6. Benefits of Using Props**
- **Customization**: Allows each instance of a component to display unique content.
- **Reusability**: A single component can adapt to different contexts based on the props it receives.
- **Maintainability**: Centralizes data management in the parent, reducing redundancy.

---

### **7. Additional Notes**
- **Attribute Flexibility**: You can pass various types of data via props (strings, numbers, objects, functions).
- **Read-Only Nature**: Props should not be mutated within the child component; treat them as immutable.

---

### **8. Next Steps**
- Extend the functionality by adding images and descriptions to the `ProfileCard`.
- Explore advanced topics like default props, prop validation, and handling complex data structures.

---

### **9. Tags**
React, Props, Custom Components, Data Flow, Reusability