# **Implementing Props in React with Practical Code**


### **1. Overview**
This guide demonstrates how to implement the **props system** in a React project by customizing multiple instances of a reusable component (`ProfileCard`). By passing unique data from the parent (`App`) to each child, we ensure that each card displays distinct content.

---

### **2. Problem Statement**
Currently, all three `ProfileCard` components display identical content. To enhance functionality:
- Pass unique props (e.g., `title`, `handle`) to each `ProfileCard`.
- Ensure each card dynamically renders its respective data.

---

### **3. Solution Implementation**
#### **3.1 Parent Component (`App.js`)**
1. **Add Attributes to Child Components**:
   - In the `App` component, define attributes (`title`, `handle`) for each `<ProfileCard>` instance.
   - Example:
     ```jsx
     function App() {
       return (
         <div>
           <ProfileCard title="Alexa" handle="@alexa99" />
           <ProfileCard title="Cortana" handle="@cortana32" />
           <ProfileCard title="Siri" handle="@siri01" />
         </div>
       );
     }
     ```
   - Each `<ProfileCard>` receives unique `title` and `handle` props.

2. **React Automatically Collects Attributes**:
   - React gathers the attributes into separate `props` objects for each instance.

3. **Pass Props to Child Components**:
   - The `props` object is passed as the first argument to the `ProfileCard` function.

#### **3.2 Child Component (`ProfileCard.js`)**
1. **Receive Props**:
   - The `ProfileCard` function receives the `props` object as its first argument.
   - Example:
     ```jsx
     function ProfileCard(props) {
       return (
         <div className="card">
           <div>Title is {props.title}</div>
           <div>Handle is {props.handle}</div>
         </div>
       );
     }
     ```
   - Use the `props` object to dynamically render the `title` and `handle`.

2. **Dynamic Rendering**:
   - Access the `props` object's properties (e.g., `props.title`, `props.handle`) using curly braces `{}` within JSX.

---

### **4. Key Concepts**
#### **4.1 Attribute Naming**
- Choose meaningful attribute names (e.g., `title`, `handle`) to improve code readability.
- These names are not predefined by React unless they conflict with reserved keywords.

#### **4.2 Data Flow**
- **Step 1**: Define attributes in the parent component.
- **Step 2**: React collects these attributes into a `props` object.
- **Step 3**: The `props` object is passed to the child component.
- **Step 4**: The child component accesses and uses the `props` object.

#### **4.3 Example of Props Flow**
| **Parent (`App`)** | **Props Object** | **Child (`ProfileCard`)** |
|---------------------|------------------|---------------------------|
| `<ProfileCard title="Alexa" handle="@alexa99" />` | `{ title: "Alexa", handle: "@alexa99" }` | `<div>Title is Alexa</div><div>Handle is @alexa99</div>` |

---

### **5. Benefits of Using Props**
- **Customization**: Allows each instance of a component to display unique content.
- **Reusability**: A single component can adapt to different contexts based on the props it receives.
- **Maintainability**: Centralizes data management in the parent, reducing redundancy.

---

### **6. Additional Notes**
- **Attribute Flexibility**: You can pass various types of data via props (strings, numbers, objects, functions).
- **Read-Only Nature**: Props should not be mutated within the child component; treat them as immutable.
- **Common Conventions**:
  - Always name the first argument of a functional component `props` for clarity.
  - Use descriptive attribute names to make the code self-explanatory.

---

### **7. Output**
After implementing the above steps, the browser will display:
- Card 1: Title = "Alexa", Handle = "@alexa99"
- Card 2: Title = "Cortana", Handle = "@cortana32"
- Card 3: Title = "Siri", Handle = "@siri01"

Each card dynamically renders its respective data based on the props passed from the parent.

---

### **8. Next Steps**
- Extend the functionality by adding images and descriptions to the `ProfileCard`.
- Explore advanced topics like default props, prop validation, and handling complex data structures.

---

### **9. Tags**
React, Props, Custom Components, Data Flow, Reusability