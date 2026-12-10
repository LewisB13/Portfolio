---
title: JavaScript cheat sheet
date: 2026-06-18T13:34:00
category: Cheatsheets
tags: []
visibility: ''
---

A practical JavaScript reference covering programming fundamentals, web development, browser automation, APIs, Node.js and application development. No SQL or database integration.

## **1. JavaScript Fundamentals**

JavaScript is used to create interactive websites, web applications, browser functionality and server-side applications.

### **Variables**

```plain
// Variables
let name = "John";
const age = 30;
var city = "Dublin";

// Change a variable
name = "Sarah";

// Display values
console.log(name);
console.log(age);

// Check data type
console.log(typeof name);
```

| Keyword | Purpose |
| --- | --- |
| `let` | Variable that can be reassigned |
| `const` | Variable that cannot be reassigned |
| `var` | Older variable declaration |

### **Data Types**

```plain
let text = "Hello World";
let number = 100;
let decimal = 19.99;
let active = true;
let empty = null;
let unknown;
let users = ["John", "Sarah"];
let employee = { name: "John", age: 30 };
```

## **2. Operators**

| Operator | Meaning |
| --- | --- |
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Remainder |
| `**` | Exponent |
| `++` | Increment |
| `--` | Decrement |
| `=` | Assignment |
| `==` | Loose equality |
| `===` | Strict equality |
| `!==` | Strict inequality |
| `&&` | AND |
| `\\|\\|` | OR |
| `!` | NOT |
| `??` | Nullish coalescing |
| `?.` | Optional chaining |

Example:

```plain
let a = 10;
let b = 5;

console.log(a + b);
console.log(a * b);
console.log(a > b);
console.log(a === b);
```

## **3. Strings & Text Manipulation**

```plain
let firstName = "John";
let lastName = "Doe";

// Combine strings
let fullName = firstName + " " + lastName;

// Template literals
let message = `Hello ${firstName}`;

// String length
console.log(fullName.length);

// Convert to uppercase
console.log(fullName.toUpperCase());

// Convert to lowercase
console.log(fullName.toLowerCase());

// Replace text
console.log(fullName.replace("John", "Mike"));

// Extract part of a string
console.log(fullName.slice(0, 4));

// Check whether text exists
console.log(fullName.includes("John"));

// Remove whitespace
let username = "  admin  ";
console.log(username.trim());
```

## **4. Arrays & Objects**

### **Arrays**

```plain
let users = ["John", "Sarah", "Mike"];

// Access items
console.log(users[0]);

// Add item
users.push("David");

// Remove last item
users.pop();

// Add at beginning
users.unshift("Emma");

// Remove first item
users.shift();

// Find array length
console.log(users.length);

// Search array
console.log(users.includes("John"));

// Loop through array
users.forEach(user => {
    console.log(user);
});

// Filter results
let numbers = [10, 20, 30, 40];

let filtered = numbers.filter(num => num > 20);

console.log(filtered);

// Transform array
let doubled = numbers.map(num => num * 2);

console.log(doubled);
```

### **Objects**

```plain
const employee = {
    name: "John",
    age: 30,
    department: "IT",
    active: true
};

// Access properties
console.log(employee.name);

// Update property
employee.age = 31;

// Add property
employee.location = "Dublin";

// Delete property
delete employee.active;

// List keys
console.log(Object.keys(employee));

// List values
console.log(Object.values(employee));

// List key-value pairs
console.log(Object.entries(employee));
```

## **5. Conditions & Loops**

### **If / Else**

```plain
let age = 25;

if (age >= 18) {
    console.log("Adult");
} else {
    console.log("Under 18");
}
```

### **Switch Statement**

```plain
let role = "admin";

switch (role) {
    case "admin":
        console.log("Administrator");
        break;

    case "user":
        console.log("Standard user");
        break;

    default:
        console.log("Unknown role");
}
```

### **For Loop**

```plain
for (let i = 0; i < 10; i++) {
    console.log(i);
}
```

### **While Loop**

```plain
let count = 0;

while (count < 5) {
    console.log(count);
    count++;
}
```

### **For...Of**

```plain
let devices = ["PC01", "PC02", "PC03"];

for (const device of devices) {
    console.log(device);
}
```

## **6. Functions**

Functions allow you to reuse code rather than writing the same instructions repeatedly.

```plain
// Standard function
function greet(name) {
    return `Hello ${name}`;
}

console.log(greet("John"));

// Arrow function
const add = (a, b) => a + b;

console.log(add(10, 20));

// Default parameter
function welcome(name = "Guest") {
    console.log(`Welcome ${name}`);
}

// Multiple arguments
function calculate(a, b, operation) {
    if (operation === "add") return a + b;
    if (operation === "subtract") return a - b;
}

console.log(calculate(10, 5, "add"));
```

## **7. DOM Manipulation**

The Document Object Model (DOM) allows JavaScript to interact with HTML webpages.

[Cheat Sheet for JS methods to work with DOM, part 2 | by Evgenii Kononov | Geek Culture | Medium](https://images.openai.com/static-rsc-4/vmHTjIF1Y0nxsjnUBLS22YKT8C6_NMfRCJel6dNcp0G-0gY4Xy-QQBWxnm5eV_Z8gHsTgmKeDwyKJuRxJXnaELZhswDDwVE3ktQCXmJ7DuakEz8oLkK4xFirbbjus8aKk8TSvpIVVVRRUBCRG-n_zWQ09CY5JBQY22_PFBhlsIA?purpose=inline)

[medium.com](https://medium.com/geekculture/cheat-sheet-for-js-methods-to-work-with-dom-part-2-c0846167965c?utm_source=chatgpt.com)

### **Selecting Elements**

```plain
// Select by ID
document.getElementById("heading");

// Select by class or CSS selector
document.querySelector(".container");

// Select all matching elements
document.querySelectorAll("p");
```

### **Changing HTML**

```plain
const heading = document.getElementById("heading");

// Change text
heading.textContent = "Welcome";

// Change HTML
heading.innerHTML = "<strong>Hello</strong>";

// Change CSS
heading.style.color = "blue";

// Add CSS class
heading.classList.add("active");

// Remove CSS class
heading.classList.remove("active");

// Toggle CSS class
heading.classList.toggle("active");
```

### **Creating Elements**

```plain
// Create element
const paragraph = document.createElement("p");

// Add text
paragraph.textContent = "Hello World";

// Add to webpage
document.body.appendChild(paragraph);

// Remove element
paragraph.remove();
```

## **8. Events & User Interaction**

Events allow websites to respond to clicks, keyboard input and other user actions.

```plain
// Button click
document.querySelector("#myButton")
    .addEventListener("click", () => {
        alert("Button clicked!");
    });

// Mouse movement
document.addEventListener("mousemove", event => {
    console.log(event.clientX, event.clientY);
});

// Keyboard input
document.addEventListener("keydown", event => {
    console.log(event.key);
});

// Form submission
document.querySelector("#myForm")
    .addEventListener("submit", event => {
        event.preventDefault();
        console.log("Form submitted");
    });
```

### **Common Events**

| Event | Purpose |
| --- | --- |
| `click` | Mouse click |
| `dblclick` | Double click |
| `mouseover` | Mouse enters element |
| `mouseout` | Mouse leaves element |
| `keydown` | Keyboard key pressed |
| `keyup` | Keyboard key released |
| `change` | Input value changes |
| `input` | Input receives changes |
| `submit` | Form submitted |
| `load` | Resource loaded |
| `scroll` | Page scrolling |

## **9. Asynchronous JavaScript**

Asynchronous programming allows JavaScript to handle operations without blocking the main execution flow.

### **setTimeout**

```plain
setTimeout(() => {
    console.log("Executed after 3 seconds");
}, 3000);
```

### **setInterval**

```plain
let counter = 0;

const timer = setInterval(() => {
    counter++;
    console.log(counter);

    if (counter === 5) {
        clearInterval(timer);
    }
}, 1000);
```

### **Promises**

```plain
const myPromise = new Promise((resolve, reject) => {
    let success = true;

    if (success) {
        resolve("Operation successful");
    } else {
        reject("Operation failed");
    }
});

myPromise
    .then(result => console.log(result))
    .catch(error => console.error(error));
```

### **Async / Await**

```plain
async function getData() {
    try {
        const response = await fetch(
            "https://jsonplaceholder.typicode.com/users"
        );

        if (!response.ok) {
            throw new Error("Request failed");
        }

        const data = await response.json();

        console.log(data);

    } catch (error) {
        console.error(error);
    }
}

getData();
```

## **10. APIs & JSON**

APIs allow JavaScript applications to communicate with external services.

### **Fetch API**

```plain
fetch("https://jsonplaceholder.typicode.com/posts")
    .then(response => response.json())
    .then(data => console.log(data))
    .catch(error => console.error(error));
```

### **JSON**

```plain
const user = {
    name: "John",
    age: 30
};

// Object to JSON
const json = JSON.stringify(user);

// JSON to object
const parsed = JSON.parse(json);

console.log(parsed.name);
```

## **11. Browser Storage**

JavaScript can store information in a user's browser.

### **Local Storage**

Data remains after the browser is closed.

```plain
// Save information
localStorage.setItem("username", "John");

// Retrieve information
let user = localStorage.getItem("username");

// Remove information
localStorage.removeItem("username");

// Clear storage
localStorage.clear();
```

### **Session Storage**

Data remains for the current browser tab session.

```plain
sessionStorage.setItem("login", "active");

console.log(sessionStorage.getItem("login"));

sessionStorage.removeItem("login");
```

_Never store passwords, authentication secrets or sensitive personal information in browser storage._

## **12. Error Handling & Debugging**

### **Try / Catch**

```plain
try {
    let result = calculateSomething();
    console.log(result);

} catch (error) {
    console.error(error.message);

} finally {
    console.log("Process completed");
}
```

### **Throw Errors**

```plain
function checkAge(age) {
    if (age < 18) {
        throw new Error("Must be 18 or older");
    }

    return "Access granted";
}

try {
    console.log(checkAge(16));
} catch (error) {
    console.log(error.message);
}
```

### **Debugging Commands**

```plain
console.log("Information");

console.warn("Warning");

console.error("Error");

console.table([
    { name: "John", age: 30 },
    { name: "Sarah", age: 25 }
]);

console.time("Timer");

// Code to measure

console.timeEnd("Timer");

console.trace("Execution trace");
```

## **13. Modern JavaScript (ES6+)**

These features are widely used in modern JavaScript development.

### **Destructuring**

```plain
const user = {
    name: "John",
    age: 30
};

const { name, age } = user;

console.log(name, age);
```

### **Spread Operator**

```plain
const numbers = [1, 2, 3];

const newNumbers = [...numbers, 4, 5];

console.log(newNumbers);
```

### **Rest Parameters**

```plain
function addAll(...numbers) {
    return numbers.reduce((total, num) => total + num, 0);
}

console.log(addAll(1, 2, 3, 4));
```

### **Map & Filter**

```plain
const numbers = [1, 2, 3, 4, 5];

// Transform values
const doubled = numbers.map(n => n * 2);

// Filter values
const even = numbers.filter(n => n % 2 === 0);

// Find a value
const found = numbers.find(n => n > 3);

// Calculate total
const total = numbers.reduce((sum, n) => sum + n, 0);
```

### **Classes**

```plain
class Employee {
    constructor(name, department) {
        this.name = name;
        this.department = department;
    }

    introduce() {
        return `I am ${this.name} from ${this.department}`;
    }
}

const employee = new Employee("John", "IT");

console.log(employee.introduce());
```
