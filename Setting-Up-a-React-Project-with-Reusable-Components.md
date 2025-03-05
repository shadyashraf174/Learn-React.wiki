# **Setting Up a React Project with Reusable Components**


### **1. Overview**
This guide explains the initial setup of a React project to create a web page displaying information about personal digital assistants (PDAs). The focus is on creating reusable components and organizing the project structure effectively.

---

### **2. Initial Setup**
#### **2.1 Directory Navigation**
- After generating the project, navigate into the project directory:
  ```bash
  cd pdas
  ```
- Open the project in your code editor:
  ```bash
  code .
  ```
- Start the development server:
  ```bash
  npm start
  ```

#### **2.2 Default App**
- Once the server starts, the default React app will appear in the browser.

---

### **3. Project Structure**
#### **3.1 Cleaning the `src` Directory**
- Delete all files inside the `src` directory to start fresh.

#### **3.2 Creating New Files**
- Create three files:
  - **`index.js`**: Entry point for the application.
  - **`App.js`**: Main component that renders child components.
  - **`ProfileCard.js`**: Reusable component for displaying PDA information.

---

### **4. Developing the Components**
#### **4.1 ProfileCard Component**
- In `ProfileCard.js`, define a basic functional component:
  ```jsx
  function ProfileCard() {
    return <div>Profile Card</div>;
  }

  export default ProfileCard;
  ```
- This component will eventually display details about a single PDA.

#### **4.2 App Component**
- In `App.js`, import the `ProfileCard` component:
  ```jsx
  import ProfileCard from './ProfileCard';
  ```
- Define the `App` component with a more complex JSX structure:
  ```jsx
  function App() {
    return (
      <div>
        <div style={{ background: 'green', color: 'white', padding: '10px', textAlign: 'center' }}>
          Personal Digital Assistants
        </div>
        <ProfileCard />
        <ProfileCard />
        <ProfileCard />
      </div>
    );
  }

  export default App;
  ```
- Explanation:
  - A green header displays "Personal Digital Assistants."
  - Three instances of `ProfileCard` are rendered below the header.

#### **4.3 Index File**
- In `index.js`, set up the entry point for the application:
  ```jsx
  import React from 'react';
  import ReactDOM from 'react-dom/client';
  import App from './App';

  const rootElement = document.getElementById('root');
  const root = ReactDOM.createRoot(rootElement);

  root.render(<App />);
  ```
- Explanation:
  - Imports necessary modules (`React`, `ReactDOM`, `App`).
  - Renders the `App` component into the DOM element with ID `root`.

---

### **5. Testing the Setup**
- Save all files and refresh the browser.
- You should see:
  - A green banner with the text "Personal Digital Assistants."
  - Three identical cards displaying "Profile Card."

#### **5.1 Verifying Reusability**
- Modify the text in `ProfileCard.js` (e.g., add exclamation marks):
  ```jsx
  return <div>Profile Card!!!</div>;
  ```
- Save the file and observe the changes in the browser:
  - All three cards now display "Profile Card!!!."

---

### **6. Next Steps**
Currently, all three `ProfileCard` instances display identical content. To make the app functional:
- **Customize Each Card**: Pass unique data (e.g., image, name, description) to each `ProfileCard` instance using **props**.
- **Dynamic Data Handling**: Explore how to manage and pass data efficiently between components.

---

### **7. Key Takeaways**
- **Reusability**: By creating a reusable `ProfileCard` component, you reduce code duplication and improve maintainability.
- **Component Hierarchy**: Understand the relationship between parent (`App`) and child (`ProfileCard`) components.
- **Props**: Learn how to pass data from parent to child components to customize their behavior and appearance.

---

### **8. Tags**
React, Components, Props, Reusability, Component Hierarchy