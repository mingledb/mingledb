<div align="center">
  <h1>MingleDB</h1>
</div>

<p align="center">
  <img src="https://img.shields.io/github/stars/mingledb/mingledb.svg" alt="Stars Badge"/>
  <img src="https://img.shields.io/github/forks/mingledb/mingledb.svg" alt="Forks Badge"/>
  <img src="https://img.shields.io/github/issues/mingledb/mingledb.svg" alt="Issues Badge"/>
  <img src="https://img.shields.io/github/license/mingledb/mingledb.svg" alt="License Badge"/>
  <img src="https://sonarqube.marcuwynu.space/api/project_badges/measure?project=mingledb_mingledb_9fc05a94-0923-4a08-852e-d3035fca6185&metric=alert_status&token=sqb_bee1126f4bd19cf7404353c59604298c7f35ab02" alt="Quality Gate Status"/>
</p>

**MingleDB** is a lightweight, file-based NoSQL database built on the BSON format. It supports basic authentication, schema validation, advanced query filters, and flat-file persistence, making it suitable for rapid prototyping, embedded use, CLI apps, or offline-first environments.

---

## Installation

```bash
npm install mingledb
```

---

## Features

| Feature              | Description                                                          |
| -------------------- | -------------------------------------------------------------------- |
| User Authentication  | Register, login, logout, and session tracking                        |
| Schema Definition    | Define required fields, types, and unique constraints per collection |
| Smart Querying       | Supports filters like `$gt`, `$in`, `$regex`, and ranges             |
| Compression          | Stores entries compactly using BSON and zlib                         |
| Flatfile Storage     | Saves data in `.mingleDB` files with binary headers and metadata     |
| CRUD Operations      | Simple create, read, update, and delete support                      |
| Minimal Dependencies | Runs anywhere Node.js is supported                                   |

## When to use MingleDB

Choose MingleDB when:
- You need a lightweight, embedded database with no server required
- You work with flexible/document-style data rather than strict relational tables
- You need cross-language compatibility (create data in Node, read in Python or Go)
- You need built-in authentication with salted password hashing for improved security
- You want simple CRUD operations with MongoDB-style query operators
- You need offline-first capabilities where data localness is critical
- You need session timeout and brute-force protection (lockout after 3 failed attempts)

---

## Example Usage

```js
import MingleDB from "mingledb";

const db = new MingleDB();

// User authentication
db.registerUser("admin", "secure123");
db.login("admin", "secure123");

// Define schema
db.defineSchema("users", {
  name: { type: "string", required: true },
  email: { type: "string", required: true, unique: true },
  age: { type: "number" },
});

// Insert document
db.insertOne("users", { name: "Wayne", email: "wayne@mingle.com", age: 25 });

// Query
console.log(db.findAll("users"));
console.log(db.findOne("users", { email: "wayne@mingle.com" }));

// Update and delete
db.updateOne("users", { name: "Wayne" }, { age: 26 });
db.deleteOne("users", { email: "wayne@mingle.com" });

// Logout
db.logout("admin");
```

---

## Use Cases

- Embedded or local-first databases
- Desktop applications
- CLI tools or utilities
- Offline-first storage
- Rapid prototyping with schema validation
- Lightweight backend for admin panels

---

## Configuration

```js
const db = new MingleDB("./data"); // Custom storage directory
```

Collections are stored as `.mingleDB` binary files with compressed BSON entries.

---

## License

MIT © 2025 Mark Wayne Menorca

---

## Feedback

Open issues or pull requests are welcome for improvements or bug reports.
