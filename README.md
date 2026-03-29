# 📘 Simple Membership System (Project-Based Learning)

## 📌 Overview

This project is a **beginner-friendly membership system** designed to help you apply:

* JavaScript Objects
* JSON (data storage/format)
* Basic API concepts (fetch)
* DOM Manipulation

You will build a small system where users can:

* Register
* View members
* Update member info
* Delete members

---

## 🎯 Learning Objectives

By completing this project, you should be able to:

* Create and manipulate JavaScript objects
* Convert objects to/from JSON
* Use `fetch()` to interact with an API
* Dynamically update the DOM
* Structure a small front-end project

---

## 🧱 Project Structure

```
membership-system/
│── index.html
│── style.css
│── script.js
│── data.json (optional/mock)
```

---

## 🧩 Core Features (Requirements)

### 1. Register Member

Create a form that allows users to input:

* Full Name
* Email
* Age
* Membership Type (Dropdown)

  * Basic
  * Premium
  * VIP

#### Behavior:

* On submit, create a **JavaScript object**
* Convert it to JSON
* Store it locally OR send to API

#### Example Object:

```js
{
  id: 1,
  name: "Juan Dela Cruz",
  email: "juan@email.com",
  age: 21,
  membership: "Premium"
}
```

---

### 2. Display Members

Display all members in a table or card layout.

#### Fields to Show:

* ID
* Name
* Email
* Age
* Membership Type

#### Requirements:

* Use JavaScript to render data dynamically
* Loop through an array of objects

---

### 3. Edit Member

Allow updating member details.

#### Behavior:

* Click "Edit"
* Populate form with existing data
* Update object after submission

---

### 4. Delete Member

Allow removing a member.

#### Behavior:

* Click "Delete"
* Remove from array
* Re-render UI

---

## 🌐 API Integration (Basic)

Use a fake API like:

* [https://jsonplaceholder.typicode.com/](https://jsonplaceholder.typicode.com/)
* OR mock your own using `data.json`

### Required API Actions:

| Action        | Method | Description       |
| ------------- | ------ | ----------------- |
| Get Members   | GET    | Fetch all members |
| Add Member    | POST   | Add new member    |
| Update Member | PUT    | Update member     |
| Delete Member | DELETE | Remove member     |

---

## 🔄 Data Handling

### Convert Object to JSON

```js
JSON.stringify(member)
```

### Convert JSON to Object

```js
JSON.parse(data)
```

---

## 🎨 UI Requirements

* Clean layout (use Flexbox or Grid)
* Responsive design (basic)
* Sections:

  * Form Section
  * Member List Section

---

## 🧪 Bonus Features (Optional)

* Search member by name
* Filter by membership type
* LocalStorage saving
* Validation (required fields)

---

## ⚙️ Constraints (Important)

* ❌ No frameworks (React, Vue, etc.)
* ✅ Pure HTML, CSS, JavaScript only
* ✅ Focus on logic, not design perfection

---

## 🚀 Development Steps

1. Build HTML form
2. Style using CSS
3. Create JS object on submit
4. Store in array
5. Render members
6. Add edit/delete functionality
7. Integrate API (fetch)

---

## 🧠 Key Concepts to Practice

* Objects
* Arrays
* Loops (`forEach`)
* Events (`addEventListener`)
* DOM Manipulation
* JSON handling
* Fetch API

---

## 📦 Expected Output

A working web app where:

* Users can register members
* Data is displayed dynamically
* CRUD operations are functional

---

## 🏁 Goal

By the end of this project, you should be comfortable building **data-driven front-end applications** using JavaScript.
