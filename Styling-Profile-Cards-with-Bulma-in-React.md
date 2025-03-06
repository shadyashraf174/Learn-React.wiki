# **Styling Profile Cards with Bulma in React**


### **1. Overview**
This guide explains how to style the `ProfileCard` component using the **Bulma CSS framework** in a React project. It covers modifying the JSX structure to align with Bulma's expectations and ensuring proper layout for multiple cards.

---

### **2. Adding Bulma to the Project**

#### **2.1 Installing Bulma via NPM**
- Stop the development server:
  ```bash
  Ctrl + C
  ```
- Install Bulma as a dependency:
  ```bash
  npm install bulma
  ```
- Restart the development server:
  ```bash
  npm start
  ```

#### **2.2 Importing Bulma in `App.js`**
- Add the following line at the top of `App.js` to import Bulma's CSS:
  ```javascript
  import 'bulma/css/bulma.css';
  ```
- This imports the main Bulma stylesheet, enabling its styles across the application.

---

### **3. Modifying the `ProfileCard` Component**

#### **3.1 Understanding Bulma's Card Structure**
- Bulma provides pre-designed card components. To use them:
  - Follow the exact HTML structure outlined in the [Bulma Card Documentation](https://bulma.io/documentation/components/card/).
  - Use specific class names like `card`, `card-image`, and `card-content`.

#### **3.2 Updating JSX in `ProfileCard.js`**
- Replace the existing JSX with Bulma-compatible structure:
  ```jsx
  function ProfileCard({ image, title, handle }) {
    return (
      <div className="card">
        <div className="card-image">
          <figure className="image is-1by1">
            <img src={image} alt="PDA Logo" />
          </figure>
        </div>
        <div className="card-content">
          <p className="title is-4">{title}</p>
          <p className="subtitle is-6">@{handle}</p>
        </div>
      </div>
    );
  }
  ```
- Explanation:
  - `className="card"`: Wraps the entire card.
  - `className="card-image"`: Contains the image element.
  - `className="image is-1by1"`: Ensures the image maintains a 1:1 aspect ratio.
  - `className="card-content"`: Holds the title and handle text.
  - `className="title is-4"` and `className="subtitle is-6"`: Apply Bulma-specific styling to the text.

---

### **4. Adjusting Layout for Multiple Cards**

#### **4.1 Problem Statement**
By default, the three profile cards may appear stacked or misaligned. To fix this:
- Use Bulma's **column layout** to arrange the cards horizontally.

#### **4.2 Updating JSX in `App.js`**
- Wrap the `<ProfileCard>` instances in Bulma-compatible layout elements:
  ```jsx
  <div className="container">
    <section className="section">
      <div className="columns">
        <div className="column is-four">
          <ProfileCard 
            image={AlexaImage} 
            title="Alexa" 
            handle="@alexa99" 
          />
        </div>
        <div className="column is-four">
          <ProfileCard 
            image={CortanaImage} 
            title="Cortana" 
            handle="@cortana32" 
          />
        </div>
        <div className="column is-four">
          <ProfileCard 
            image={SiriImage} 
            title="Siri" 
            handle="@siri01" 
          />
        </div>
      </div>
    </section>
  </div>
  ```
- Explanation:
  - `className="container"`: Centers the content on the page.
  - `className="section"`: Adds spacing around the cards.
  - `className="columns"`: Creates a row for the cards.
  - `className="column is-four"`: Allocates one-third of the row width to each card.

#### **4.3 Optional Tweaks**
- If the images are too large, adjust the column width:
  - Change `is-four` to `is-three` for narrower cards:
    ```jsx
    <div className="column is-three">
    ```
- Experiment with other Bulma classes (e.g., `is-half`, `is-one-quarter`) for different layouts.

---

### **5. Key Concepts**

#### **5.1 Contract Between Developer and CSS Library**
- When using a CSS library like Bulma:
  - Follow the documented HTML structure and class names.
  - Bulma automatically applies styles if the structure matches.

#### **5.2 Accessibility**
- Always include an `alt` attribute for `<img>` tags:
  ```jsx
  <img src={image} alt="PDA Logo" />
  ```
- Screen readers use the `alt` text to describe images for visually impaired users.

#### **5.3 JSX vs. HTML**
- In React, use `className` instead of `class`:
  ```jsx
  <div className="card">
  ```
- This ensures compatibility with JSX syntax.

---

### **6. Common Issues and Solutions**

#### **6.1 Images Are Too Large**
- Solution: Use Bulma's responsive image classes (e.g., `is-1by1`, `is-4by3`) to control image size.

#### **6.2 Cards Are Misaligned**
- Solution: Ensure the correct Bulma layout structure (`container`, `section`, `columns`, `column`) is applied.

#### **6.3 Missing Styles**
- Verify that:
  - Bulma was installed correctly (`node_modules/bulma` exists).
  - The `import 'bulma/css/bulma.css';` statement is present in `App.js`.

---

### **7. Final Code**

#### **7.1 Updated `ProfileCard.js`**
```jsx
function ProfileCard({ image, title, handle }) {
  return (
    <div className="card">
      <div className="card-image">
        <figure className="image is-1by1">
          <img src={image} alt="PDA Logo" />
        </figure>
      </div>
      <div className="card-content">
        <p className="title is-4">{title}</p>
        <p className="subtitle is-6">@{handle}</p>
      </div>
    </div>
  );
}
```

#### **7.2 Updated `App.js`**
```jsx
import AlexaImage from './images/Alexa.png';
import CortanaImage from './images/Cortana.png';
import SiriImage from './images/Siri.png';

function App() {
  return (
    <div className="container">
      <section className="section">
        <div className="columns">
          <div className="column is-four">
            <ProfileCard 
              image={AlexaImage} 
              title="Alexa" 
              handle="@alexa99" 
            />
          </div>
          <div className="column is-four">
            <ProfileCard 
              image={CortanaImage} 
              title="Cortana" 
              handle="@cortana32" 
            />
          </div>
          <div className="column is-four">
            <ProfileCard 
              image={SiriImage} 
              title="Siri" 
              handle="@siri01" 
            />
          </div>
        </div>
      </section>
    </div>
  );
}
```

---

### **8. Additional Notes**

#### **8.1 Customizing Styles**
- While Bulma provides pre-designed styles, you can override them with custom CSS:
  ```css
  .card {
    background-color: #f8f8f8;
    border-radius: 10px;
  }
  ```

#### **8.2 RTL Support**
- If targeting right-to-left languages, use Bulma's `rtl` files:
  ```javascript
  import 'bulma/css/bulma.rtl.css';
  ```

#### **8.3 Alternative Installation Methods**
- Instead of NPM, you can include Bulma via CDN in `public/index.html`:
  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bulma@0.9.4/css/bulma.min.css">
  ```

---

### **9. Conclusion**
By integrating Bulma into your React project, you can quickly enhance the visual appeal of your components without writing extensive custom CSS. Following the documented structure ensures that Bulma's styles are applied correctly, resulting in a professional-looking layout. While initial setup may seem complex, it becomes intuitive with practice.

---

### **10. Tags**
React, Bulma, CSS Libraries, Styling, JSX, Accessibility, Layout