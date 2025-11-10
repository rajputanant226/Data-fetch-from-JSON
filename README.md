# JSON Handling in JavaScript

This document explains how to **read, parse, and convert** JSON data in JavaScript. JSON (JavaScript Object Notation) is one of the most widely used data formats for API response handling, data storage, and transferring data between client and server in web applications.

---

## What is JSON?

**JSON (JavaScript Object Notation)** is a lightweight, text-based format used to store and exchange data.  
It is:

- Human-readable  
- Language-independent  
- Easy to parse and generate  

JSON is commonly used in **APIs**, **web applications**, and **server communication**.

---

## 🧩 JSON Syntax Basics

A JSON structure is built using:

| Component | Description |
|---------|-------------|
| Key     | The name of the data field (in double quotes) |
| Value   | Can be string, number, boolean, array, object |
| Object  | A collection of key/value pairs inside `{ }` |
| Array   | A list of values inside `[ ]` |

Example JSON:
```json
{
  "name": "Anant",
  "age": 21,
  "skills": ["JavaScript", "Python"]
}
