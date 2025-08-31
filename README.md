# Library Management System API

A complete Library Management API built with **Express, TypeScript, and MongoDB (Mongoose)**.  
This system allows managing books and borrowing records with proper validation, business logic, and aggregation.

---

## 🎯 Objective

Develop a Library Management System using Express, TypeScript, and MongoDB with the following requirements:

- Proper schema validation
- Business logic enforcement (e.g., availability control on borrow)
- Use of MongoDB aggregation pipeline
- At least one Mongoose static or instance method
- Use of Mongoose middleware (pre, post)
- Filtering and sorting features

---

## 🔧 Core Requirements

- Use Express and TypeScript
- Connect to MongoDB using Mongoose
- Follow exact API endpoints and response structures

---

## 📌 Book Model Fields

| Field       | Type    | Required | Notes                                                      |
| ----------- | ------- | -------- | ---------------------------------------------------------- |
| title       | string  | Yes      | Book’s title                                               |
| author      | string  | Yes      | Book’s author                                              |
| genre       | string  | Yes      | FICTION, NON_FICTION, SCIENCE, HISTORY, BIOGRAPHY, FANTASY |
| isbn        | string  | Yes      | Unique book ISBN                                           |
| description | string  | No       | Optional summary                                           |
| copies      | number  | Yes      | Non-negative integer                                       |
| available   | boolean | No       | Defaults to true                                           |

---

## 📌 Borrow Model Fields

| Field    | Type     | Required | Notes             |
| -------- | -------- | -------- | ----------------- |
| book     | ObjectId | Yes      | Reference to book |
| quantity | number   | Yes      | Positive integer  |
| dueDate  | Date     | Yes      | Return date       |

---