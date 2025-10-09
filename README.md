# 🧠 MongoDB Crash Course – Beginner to Pro (Professional Edition)

Welcome to your MongoDB crash course!  
This guide covers all the **essential MongoDB commands**, explained simply and with examples.  
Perfect for learning, quick revision, or project reference.

---

## Table of Contents

1. [What is MongoDB?](#what-is-mongodb)
2. [Project Structure](#project-structure)
3. [MongoDB Workflow Diagram](#mongodb-workflow-diagram)
4. [Getting Started](#getting-started)
5. [Database Commands](#database-commands)
6. [Collection Commands](#collection-commands)
7. [Insert Documents](#insert-documents)
8. [Query Documents](#query-documents)
9. [Update Documents](#update-documents)
10. [Delete Documents](#delete-documents)
11. [Sorting & Limiting](#sorting--limiting)
12. [Projection](#projection)
13. [Count & Distinct](#count--distinct)
14. [Aggregation](#aggregation)
15. [Extra Goodies](#extra-goodies)
16. [Tips & Notes](#tips--notes)
17. [Quick Command Summary](#quick-command-summary)
18. [Practice & Next Steps](#practice--next-steps)

---

## 🚀 What is MongoDB?

MongoDB is a **NoSQL (Not Only SQL)** database that stores data in **documents** (like JSON).  
It’s flexible, fast, and perfect for modern web applications.

A single record in MongoDB looks like this:

```json
{
  "name": "Priyanshu",
  "role": "Software Engineer",
  "skills": ["React", "Node.js", "MongoDB"],
  "experience": 2
}
```

---

## 📁 Project Structure

```
MongoDB_playground/
│
├── README.md
├── src/
│   └── index.js
└── diagrams/
    └── mongodb-flowchart.png
```

---

## 📊 MongoDB Workflow Diagram

```mermaid
flowchart TD
    A[Start Project] --> B[Install MongoDB]
    B --> C[Connect to Mongo Shell]
    C --> D[Create/Use Database]
    D --> E[Create Collection]
    E --> F[Insert Documents]
    F --> G[Query Documents]
    G --> H[Update/Delete Documents]
    H --> I[Aggregation & Analysis]
    I --> J[Connect with Node.js/Mongoose]
    J --> K[Deploy/Scale]
```

---

## ⚙️ Getting Started

Start the Mongo shell:

```bash
mongosh
```
You’ll see a `>` prompt — type commands here.

---

## 🧱 Database Commands

- **Show all databases**
  ```js
  show dbs
  ```
- **Create or switch to a database**
  ```js
  use inventory
  ```
- **Check current database**
  ```js
  db
  ```
- **Delete current database**
  ```js
  db.dropDatabase()
  ```

---

## 📦 Collection Commands

- **Show all collections**
  ```js
  show collections
  ```
- **Create a collection**
  ```js
  db.createCollection("products")
  ```
- **Delete a collection**
  ```js
  db.products.drop()
  ```

---

## 🧩 Insert Documents

- **Insert one document**
  ```js
  db.products.insertOne({
    name: "Laptop",
    price: 55000,
    stock: 10,
    category: "Electronics"
  })
  ```
- **Insert multiple documents**
  ```js
  db.products.insertMany([
    { name: "Smartphone",  price: 25000, stock: 25, category: "Electronics" },
    { name: "Headphones",  price: 2000,  stock: 40, category: "Accessories" },
    { name: "Keyboard",    price: 1500,  stock: 30, category: "Accessories" },
    { name: "Monitor",     price: 12000, stock: 15, category: "Electronics" },
    { name: "Office Chair",price: 7000,  stock: 12, category: "Furniture" },
    { name: "Water Bottle",price: 400,   stock: 50, category: "Home & Kitchen" }
  ])
  ```

---

## 🔍 Query Documents

- **Show all documents**
  ```js
  db.products.find()
  ```
- **Show one document**
  ```js
  db.products.findOne()
  ```
- **Filter results**
  ```js
  db.products.find({ category: "Electronics" })
  ```
- **Comparison operators**
  ```js
  db.products.find({ price: { $gt: 5000 } })   // greater than
  db.products.find({ stock: { $lte: 20 } })    // less than or equal
  ```
- **Logical operators**
  ```js
  db.products.find({ $or: [ { category: "Electronics" }, { price: { $lt: 1000 } } ] })
  db.products.find({ $and: [ { stock: { $gt: 10 } }, { category: "Accessories" } ] })
  ```

---

## ✏️ Update Documents

- **Update one document**
  ```js
  db.products.updateOne(
    { name: "Laptop" },
    { $set: { price: 52000 } }
  )
  ```
- **Update many documents**
  ```js
  db.products.updateMany(
    { category: "Accessories" },
    { $set: { discount: "10%" } }
  )
  ```

### Useful Update Operators

| Operator | Description           | Example                        |
|----------|----------------------|--------------------------------|
| `$set`   | Change/add a field   | `{ $set: { stock: 20 } }`      |
| `$unset` | Remove a field       | `{ $unset: { discount: "" } }` |
| `$inc`   | Increment value      | `{ $inc: { stock: 5 } }`       |
| `$push`  | Add to array         | `{ $push: { tags: "new" } }`   |
| `$pull`  | Remove from array    | `{ $pull: { tags: "old" } }`   |

---

## ❌ Delete Documents

- **Delete one**
  ```js
  db.products.deleteOne({ name: "Water Bottle" })
  ```
- **Delete many**
  ```js
  db.products.deleteMany({ category: "Accessories" })
  ```

---

## 🔢 Sorting & Limiting

- **Sort ascending / descending**
  ```js
  db.products.find().sort({ price: 1 })   // ascending
  db.products.find().sort({ price: -1 })  // descending
  ```
- **Limit results**
  ```js
  db.products.find().limit(3)
  ```

---

## 🎯 Projection

Select specific fields:

```js
db.products.find({}, { name: 1, price: 1, _id: 0 })
```
Shows only name and price, hides `_id`.

---

## 🧮 Count & Distinct

```js
db.products.countDocuments({ category: "Electronics" })
db.products.distinct("category")
```

---

## ⚡ Aggregation

Aggregation = perform calculations like group, sum, count.

```js
db.products.aggregate([
  { $match: { category: "Electronics" } },
  { $group: { _id: "$category", totalProducts: { $sum: 1 } } }
])
```
Result:
```json
{ "_id": "Electronics", "totalProducts": 3 }
```

---

## 🧭 Extra Goodies

- **Find products by regex (pattern)**
  ```js
  db.products.find({ name: { $regex: "phone", $options: "i" } })
  ```
- **Increase stock of all items by 5**
  ```js
  db.products.updateMany({}, { $inc: { stock: 5 } })
  ```
- **Remove a field from all documents**
  ```js
  db.products.updateMany({}, { $unset: { discount: "" } })
  ```

---

## 🪄 Tips & Notes

- MongoDB is schema-less; documents in the same collection can have different fields.
- Every document has a unique `_id`.
- Use **MongoDB Compass** for GUI-based exploration.
- Use **MongoDB Atlas** for cloud-hosted databases.

---

## 🧰 Quick Command Summary

| Action            | Command                        |
|-------------------|-------------------------------|
| Show all DBs      | `show dbs`                    |
| Use/create DB     | `use myDB`                    |
| Show collections  | `show collections`            |
| Insert data       | `insertOne()` / `insertMany()`|
| Find data         | `find()` / `findOne()`        |
| Update data       | `updateOne()` / `updateMany()`|
| Delete data       | `deleteOne()` / `deleteMany()`|
| Drop collection   | `db.collection.drop()`        |
| Drop database     | `db.dropDatabase()`           |

---

## 🌟 Practice & Next Steps

Play around with these commands — insert your own products, run filters, and watch how MongoDB handles data so flexibly.  
Once you’re comfortable here, you can connect it to Node.js using **Mongoose** and start building real-world projects!

---

## 🧡 Made for learners who love simplicity and clarity.

---






