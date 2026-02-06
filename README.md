# express-postgresql-join-update-api-
This project implements an Express.js REST API that updates data across two related PostgreSQL tables (employe and staff) using database transactions.

---
## 📂 Project Structure
```js
Express-postgresql-insert-api
│
├── db.js # PostgreSQL connection pool
├── update.js # Express server & API routes
├── package.json
└── README.md
```
## ⚙️ Configure the PostgreSQL connection pool (`db.js`)
```js
const { Pool } = require('pg');
const pool = new Pool({
   user: 'your_username',
   host: 'localhost',
   database: 'your_database_name',
   password: 'YOUR_PASSWORD',
   port: 5432,                     // Default PostgreSQL port

  });
  
  module.exports = pool;
```
## Create Your Express Server
Create a file: update.js
```js
// update.js
// server.js
const express = require('express');
const { body, validationResult } = require('express-validator');
const pool = require('./db');
const bodyParser = require('body-parser');
const app = express();
const PORT = 2000;

app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', '*'); // Or specify your origin
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, OPTIONS, PUT, DELETE');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type, Authorization');
  res.setHeader('Access-Control-Allow-Credentials', true); // If needed
  next();
});

// Middleware to parse JSON
app.use(bodyParser.json());

app.get('/',(req, res) => {
    res.send(`<h1>EXPRESS JS API</h1>`);
});
//---------------------------------with bodyParser--------------------------------------
// Define a route to query the database
app.put('/update-employe-staff', async (req, res) => {
   // Obtain a dedicated client for running a transaction(single connection)
   const client = await pool.connect();

    try {
      
      const { name, mobile, age, city, id } = req.body;
      // Start a database transaction temporary(काम शुरू)
      await client.query('BEGIN');

      //  update into employe
      const empResult = await client.query( 'UPDATE employe SET name = $1, mobile = $2 WHERE id = $3',[name, mobile, id]);
        if (empResult.rowCount === 0) {
        throw new Error('Employe not found');
      }

       //  update into staff
      await client.query('UPDATE staff SET age = $1, city = $2 WHERE id = $3',[ age, city, id]);

      // Save all changes permanently and end the transaction(काम पक्का)
      await client.query('COMMIT');

      res.status(200).json({
        status: 'success',
        message: 'Employe & Staff update successfully',
        id: id
      });

    } catch (err) {
      await client.query('ROLLBACK');   // Roll back the transaction if any error occurs(काम cancel)
      console.error(err);
      res.status(500).json({
        status: 'error',
        message: 'Transaction failed'
      });
    } finally {
      client.release();   // Release the client back to the pool
    }
  }
);

 //------------------------------with validation-----------------------------
// Define a route to query the database
app.put('/update-employe-staffs',

  // ✅ Validation rules
  [
    body('name').notEmpty().withMessage('name is required'),
    body('mobile').notEmpty().withMessage('mobile is required').isLength({ min: 10, max: 10 }).withMessage('mobile must be 10 digits'),
    body('age').notEmpty().withMessage('age is required').isInt({ min: 18 }).withMessage('age must be 18 or above'),
    body('city').notEmpty().withMessage('city is required'),
    body('id').notEmpty().withMessage('id is required')
  ],

  async (req, res) => {
    //  validation error handle
    const errors = validationResult(req);
    if (!errors.isEmpty()) {
      return res.status(400).json({
        status: 'validation_error',
        errors: errors.array()
      });
    }
      // Obtain a dedicated client for running a transaction(single connection)
      const client = await pool.connect();

    try {
      
      const { name, mobile, age, city, id } = req.body;
       // Start a database transaction temporary(काम शुरू)
      await client.query('BEGIN');

      //  update into employe
      const empResult = await client.query( 'UPDATE employe SET name = $1, mobile = $2 WHERE id = $3',[name, mobile, id]);
        if (empResult.rowCount === 0) {
        throw new Error('Employe not found');
      }

       //  update into staff
      await client.query('UPDATE staff SET age = $1, city = $2 WHERE id = $3',[age, city, id]);

      // Save all changes permanently and end the transaction(काम पक्का)
      await client.query('COMMIT');

      res.status(200).json({
        status: 'success',
        message: 'Employe & Staff update successfully',
        id: id
      });

    } catch (err) {
      await client.query('ROLLBACK');     // Roll back the transaction if any error occurs( काम cancel)
      console.error(err);
      res.status(500).json({
        status: 'error',
        message: 'Transaction failed'
      });
    } finally {
      client.release();     // Release the client back to the pool
    }
  }
);
 // Start the server
  app.listen(PORT,() => {
    console.log(`Server running on http://localhost:${PORT}`);
  });  
  ```
## 🚀 API Endpoints
### 🔹 Test API
GET /
#### Response:
```js
<h1>EXPRESS JS API</h1>
```
### 🔹 Update Employee (Without Validation)
PUT /update-employe-staff
#### Request Body:
```js
{
    "id": "14",
    "name": "Ramu bhai",
    "mobile": "9876543210",
    "age": "21",
    "city": "Raipur"
}
```
### 🔹 Update Employee (With Validation)
PUT /update-employe-staffs
#### Request Body:
```js

  {
    "id": "14",
    "name": "Ramu bhai",
    "mobile": "9876543210",
    "age": "21",
    "city": "Raipur"
}
```
- Validation Rules
- id is required
- mobile is required
- name is required
```js
Success Response
{
  "status": "success",
  "message": "Employe & Staff update successfully",
  "id": "14"
}
Error Response (ID Not Found)
{
  "status": "validation_error",
  "errors": [
    {
      "type": "field",
      "msg": "id is required",
      "path": "id",
      "location": "body"
    }
  ]
}
```  
  ## 🎯 Learning Outcomes
- Handling PUT requests in Express.js
- Updating data in PostgreSQL using Node.js
- Performing atomic UPDATE operations with database transactions
- Using BEGIN, COMMIT, and ROLLBACK for data consistency
- Validating request data with express-validator
- Managing database connections using connection pooling
- Implementing error handling in real-world backend APIs
  
## 👨‍💻 Author

- Kumlesh Kurre
- Backend Developer
- Skills: Express.js | Node.js | PostgreSQL | REST APIs
 
## ⭐ Support
If you like this project, please ⭐ star the repository to support my work!
    

  
