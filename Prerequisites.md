**Lesson: JavaScript & React Fundamentals for Mobile App Development**

**Objective:** By the end of this lesson, students will be able to:

*   Understand and use key ES6+ JavaScript features (`let`/`const`, arrow functions, template literals, destructuring, `async/await`).
*   Explain the core concepts of React: Components, Props, and State (`useState` hook).
*   Write basic functional React components using JSX.
*   Understand the purpose of TypeScript and apply basic type annotations to variables and functions.

**Target Audience:** Students with some programming basics but potentially new to modern JavaScript, React, or TypeScript.

**Estimated Duration:** 90-120 minutes (depending on practice time).

**Materials:**

*   Computer with a modern web browser.
*   Code editor (like VS Code).
*   Node.js installed (for running examples locally, though online playgrounds like CodeSandbox or StackBlitz can also be used).

---

**Part 1: Modern JavaScript Essentials (ES6+)**

**(Approx. 30-40 minutes)**

**Introduction:** JavaScript has evolved! Modern features (often called ES6 or ES2015 and later) make code cleaner, more readable, and more powerful, especially for building complex applications like our dictionary app.

**1. `let` and `const` vs `var`**

*   **Concept:** How we declare variables. `var` has some tricky behaviors (function scope, hoisting). `let` and `const` are block-scoped (`{}`) and generally safer.
*   **`let`:** Use for variables whose value *might need to change* later.
*   **`const`:** Use for variables whose value *should not be reassigned* after declaration. This is preferred for most variables to prevent accidental changes. (Note: For objects/arrays declared with `const`, the *contents* can still change, but the variable cannot be reassigned to a *different* object/array).
*   **Why:** Block scope (`let`/`const`) is more predictable than `var`'s function scope. Using `const` by default makes code safer and easier to reason about.

    ```javascript
    // Old way (avoid)
    var count = 0;
    if (true) {
      var count = 5; // Re-declares the same variable!
    }
    console.log(count); // Output: 5 (unexpected for some)

    // New way
    let score = 0;
    const highScore = 100;

    if (true) {
      let score = 10; // This is a NEW variable, scoped to the block
      // highScore = 110; // This would cause an error - cannot reassign const
      console.log("Block score:", score); // Output: 10
    }
    console.log("Outer score:", score); // Output: 0
    console.log("High score:", highScore); // Output: 100
    ```

**2. Arrow Functions (`=>`)**

*   **Concept:** A shorter syntax for writing functions.
*   **Why:** More concise, especially for simple functions or callbacks. They also handle the `this` keyword differently (lexical `this`), which is often helpful in React (though we won't dive deep into `this` here).

    ```javascript
    // Old way
    function add(a, b) {
      return a + b;
    }

    const numbers = [1, 2, 3];
    const doubledOld = numbers.map(function(n) {
      return n * 2;
    });

    // New way (Arrow Functions)
    const multiply = (a, b) => {
      return a + b;
    };

    // If only one expression, return is implicit
    const subtract = (a, b) => a - b;

    // If only one parameter, parentheses are optional
    const square = n => n * n;

    const doubledNew = numbers.map(n => n * 2); // Much shorter!

    console.log(add(2, 3)); // Output: 5
    console.log(multiply(2, 3)); // Output: 5
    console.log(subtract(5, 2)); // Output: 3
    console.log(square(4)); // Output: 16
    console.log(doubledOld); // Output: [ 2, 4, 6 ]
    console.log(doubledNew); // Output: [ 2, 4, 6 ]
    ```

**3. Template Literals (Backticks `` ` ``)**

*   **Concept:** An easier way to create strings, especially those containing variables or multiple lines.
*   **Why:** More readable than concatenating strings with `+`. Allows embedding expressions directly using `${expression}`. Supports multi-line strings without special characters.

    ```javascript
    const name = "Alice";
    const age = 30;

    // Old way
    const messageOld = "Hello, my name is " + name + " and I am " + age + " years old.";

    // New way
    const messageNew = `Hello, my name is ${name} and I am ${age} years old.`;
    const multiLine = `This is line one.
    This is line two.`;

    console.log(messageOld);
    console.log(messageNew);
    console.log(multiLine);
    ```

**4. Destructuring Assignment**

*   **Concept:** A way to unpack values from arrays or properties from objects into distinct variables.
*   **Why:** Makes code cleaner when you need to access multiple elements or properties. Very common in React for props and state.

    ```javascript
    // --- Array Destructuring ---
    const coordinates = [10, 20, 30];
    // Old way
    // const x = coordinates[0];
    // const y = coordinates[1];
    // New way
    const [x, y, z] = coordinates;
    console.log(x, y, z); // Output: 10 20 30

    // --- Object Destructuring ---
    const user = { id: 1, username: "bob", email: "bob@example.com" };
    // Old way
    // const id = user.id;
    // const username = user.username;
    // New way
    const { id, username } = user; // Variable names match property names
    console.log(id, username); // Output: 1 bob

    // Can also rename variables
    const { email: userEmail } = user;
    console.log(userEmail); // Output: bob@example.com
    ```

**5. Promises and `async/await`**

*   **Concept:** Handling asynchronous operations (like fetching data from an API) without getting stuck in "callback hell".
*   **Promises:** An object representing the eventual completion (or failure) of an asynchronous operation and its resulting value. They have methods like `.then()` (for success) and `.catch()` (for failure).
*   **`async/await`:** Special syntax built *on top of* Promises that makes asynchronous code *look* and behave a bit more like synchronous code, making it easier to read and write.
    *   `async` keyword: Used before a function declaration to indicate it contains asynchronous operations. `async` functions always implicitly return a Promise.
    *   `await` keyword: Used *inside* an `async` function to pause execution until a Promise settles (either resolves or rejects). It then "unwraps" the resolved value or throws the rejected error.
*   **Why:** Essential for interacting with APIs (like our dictionary API) or performing other operations that take time, without blocking the rest of the application. `async/await` is generally preferred over raw `.then()` chains for readability.

    ```javascript
    // Example: Fetching data (conceptual - needs a browser/Node environment)

    // Using .then()
    function fetchDataOld(url) {
      fetch(url)
        .then(response => {
          if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
          }
          return response.json(); // This also returns a Promise
        })
        .then(data => {
          console.log("Data received (then):", data);
        })
        .catch(error => {
          console.error("Error fetching data (then):", error);
        });
    }

    // Using async/await
    async function fetchDataNew(url) {
      try {
        const response = await fetch(url); // Pauses here until fetch completes
        if (!response.ok) {
          throw new Error(`HTTP error! status: ${response.status}`);
        }
        const data = await response.json(); // Pauses here until json parsing completes
        console.log("Data received (async/await):", data);
      } catch (error) {
        console.error("Error fetching data (async/await):", error);
      }
    }

    // To test (replace with a valid API endpoint if running):
    // fetchDataOld('https://jsonplaceholder.typicode.com/todos/1');
    // fetchDataNew('https://jsonplaceholder.typicode.com/todos/1');
    ```

---

**Part 2: Core React Concepts**

**(Approx. 30-40 minutes)**

**Introduction:** React is a JavaScript library for building user interfaces. It lets us create reusable pieces called Components. React Native uses React principles to build native mobile apps.

**1. JSX (JavaScript XML)**

*   **Concept:** A syntax extension for JavaScript that looks very similar to HTML. It lets you write UI structures in a familiar way within your JavaScript code.
*   **Important:** JSX is *not* HTML. It gets converted (transpiled) into regular JavaScript function calls (`React.createElement`).
*   **Rules:**
    *   You can embed JavaScript expressions (variables, function calls) inside curly braces `{}`.
    *   JSX tags must be closed (`<Component />` or `<Component></Component>`).
    *   Components must return a *single* root element (use `<>` or `<React.Fragment>` if you need multiple top-level elements without adding an extra `div`).
    *   HTML attributes like `class` become `className` in JSX. `for` becomes `htmlFor`. Style is passed as an object: `style={{ color: 'blue', fontSize: 16 }}`.

    ```jsx
    const userName = "Charlie";
    const element = (
      <div className="greeting"> {/* Note className */}
        <h1>Hello, {userName}!</h1> {/* Embedding JS expression */}
        <p>Welcome to React.</p>
      </div>
    );
    // This conceptually becomes:
    // React.createElement('div', {className: 'greeting'},
    //   React.createElement('h1', null, 'Hello, ', userName, '!'),
    //   React.createElement('p', null, 'Welcome to React.')
    // );
    ```

**2. Components**

*   **Concept:** Reusable, independent pieces of UI. Think of them like custom HTML tags you create. We primarily use **Functional Components**.
*   **Functional Components:** JavaScript functions that accept an optional argument called `props` (properties) and return JSX describing the UI.

    ```jsx
    // A simple functional component
    function WelcomeMessage(props) {
      // props is an object containing data passed from the parent
      return <h1>Hello, {props.name}!</h1>;
    }

    // How to use the component
    const appElement = <WelcomeMessage name="Students" />;
    // This would render: <h1>Hello, Students!</h1>
    ```

**3. Props (Properties)**

*   **Concept:** How components receive data from their parent components. They are passed like attributes in JSX.
*   **Flow:** Data flows *down* from parent to child via props.
*   **Read-Only:** A component should *never* modify its own props. They are immutable from the component's perspective.

    ```jsx
    function UserProfile(props) {
      // Destructuring props is common
      const { username, avatarUrl } = props;
      return (
        <div style={{ border: '1px solid grey', padding: '10px' }}>
          <img src={avatarUrl} alt={`${username}'s avatar`} width="50" />
          <h2>{username}</h2>
        </div>
      );
    }

    // Using the component and passing props
    const app = (
      <UserProfile
        username="DevUser"
        avatarUrl="https://via.placeholder.com/50"
      />
    );
    ```

**4. State (`useState` Hook)**

*   **Concept:** Data that belongs *to a component* and can *change over time* based on user interaction or other events. When state changes, React automatically re-renders the component to reflect the new state.
*   **`useState` Hook:** A special function provided by React that lets you add state to functional components.
    *   It takes the initial state value as an argument.
    *   It returns an array containing two things:
        1.  The current state value.
        2.  A function to update that state value.
*   **Why:** Allows components to be dynamic and interactive.

    ```jsx
    import React, { useState } from 'react'; // Import useState

    function Counter() {
      // Declare a state variable 'count' initialized to 0
      // 'setCount' is the function to update the state
      const [count, setCount] = useState(0);

      const increment = () => {
        setCount(count + 1); // Update the state -> triggers re-render
      };

      const decrement = () => {
        setCount(count - 1); // Update the state -> triggers re-render
      };

      return (
        <div>
          <p>Current Count: {count}</p>
          <button onClick={increment}>Increment</button>
          <button onClick={decrement}>Decrement</button>
        </div>
      );
    }
    ```

---

**Part 3: Introduction to TypeScript**

**(Approx. 20-30 minutes)**

**Introduction:** TypeScript is a "superset" of JavaScript – meaning it's JavaScript *plus* extra features, primarily a static type system. Your TypeScript code gets compiled down to regular JavaScript that browsers/Node can run.

**1. What is Static Typing?**

*   **Concept:** You (the developer) explicitly define the *type* of data a variable can hold, a function can accept, or a function can return (e.g., `string`, `number`, `boolean`, custom object shapes).
*   **Contrast:** Regular JavaScript is dynamically typed – types are checked only when the code *runs*.

**2. Why Use TypeScript?**

*   **Catch Errors Early:** The TypeScript compiler checks your types *before* you run the code, catching potential errors like typos, passing the wrong kind of data to a function, or accessing properties that don't exist. This saves debugging time.
*   **Improved Readability & Maintainability:** Types act as documentation, making it clearer what kind of data is expected or used in different parts of your code. This is especially helpful in larger projects or when working in teams.
*   **Better Tooling:** Code editors (like VS Code) use type information to provide excellent autocompletion, refactoring tools, and inline error checking.

**3. Basic Types & Annotations**

*   You add types using a colon `:` after the variable or parameter name.

    ```typescript
    let message: string = "Hello, TypeScript!";
    let version: number = 52;
    let isLearning: boolean = true;

    // Function parameter types and return type
    function greet(name: string): string {
      return `Hello, ${name}!`;
    }

    // Arrow function syntax
    const addNumbers = (a: number, b: number): number => {
      return a + b;
    };

    // message = 123; // Error! Type 'number' is not assignable to type 'string'.
    // greet(123);    // Error! Argument of type 'number' is not assignable to parameter of type 'string'.
    ```

**4. Interfaces (Defining Object Shapes)**

*   **Concept:** A way to define the structure or "shape" an object should have.
*   **Why:** Ensures objects have the expected properties with the correct types. Very useful for defining the structure of API responses or component props.

    ```typescript
    interface User {
      id: number;
      username: string;
      email?: string; // Optional property (denoted by ?)
      isAdmin: boolean;
    }

    function displayUser(user: User): void { // void means the function doesn't return anything
      console.log(`User ID: ${user.id}, Username: ${user.username}`);
      if (user.email) {
        console.log(`Email: ${user.email}`);
      }
    }

    const myUser: User = {
      id: 2,
      username: "typescript_dev",
      isAdmin: false
      // email is optional, so omitting it is fine
    };

    // const invalidUser = { id: 3, name: "Wrong" }; // Error! Property 'username' is missing... Property 'name' does not exist...

    displayUser(myUser);
    ```
*   **Connection:** In our dictionary app, we'll use an interface like `DictionaryWord` to define the expected structure of the data we get back from the API.

**5. `any` Type**

*   **Concept:** The "escape hatch". It tells TypeScript to basically ignore type checking for this variable.
*   **Why/When:** Sometimes useful when migrating JavaScript code or when dealing with complex third-party library data where types are unknown or hard to define.
*   **Caution:** Use `any` sparingly! Its overuse defeats the purpose of using TypeScript.

    ```typescript
    let looselyTypedData: any = "Could be anything";
    looselyTypedData = 123; // No error
    looselyTypedData = { complex: true }; // No error
    // console.log(looselyTypedData.nonExistentProperty); // No compile error, but will likely crash at runtime!
    ```

---

**Part 4: Practice Activity**

**(Approx. 10-15 minutes)**

1.  **JavaScript:**
    *   Take a simple function written with the `function` keyword and rewrite it as an arrow function.
    *   Create a string using template literals that includes at least two variables.
    *   Create an object with 3 properties. Use destructuring to extract two of those properties into variables.
2.  **React:**
    *   Create a simple functional component called `Button` that accepts a `label` prop and displays a `<button>` (or `<TouchableOpacity>` in React Native context) with that label.
    *   Use the `Button` component, passing different labels.
    *   Modify the `Button` component to also accept an `onClick` prop (a function) and call it when the button is pressed.
3.  **TypeScript:**
    *   Take the variables and functions from the JavaScript practice and add basic type annotations (`string`, `number`, function parameter/return types).
    *   Create a simple `Product` interface with `id` (number) and `name` (string) properties. Create a variable that conforms to this interface.

*(Provide solutions or review student attempts after they try).*

---

**Part 5: Recap & Next Steps**

*   **Recap:** We've covered essential modern JavaScript features (`let`/`const`, arrow functions, template literals, destructuring, `async/await`) that make code cleaner and better for asynchronous tasks. We learned the React basics: building UI with functional Components and JSX, passing data down with Props, and managing dynamic data with State (`useState`). We also got a first look at TypeScript and how adding types can prevent errors and improve code clarity.
*   **Next Steps:** You now have the foundational knowledge needed to start building the Interactive Dictionary app! We will use these concepts extensively. Refer back to this lesson if you need a refresher on any of these topics as you work through the main project guide.

---