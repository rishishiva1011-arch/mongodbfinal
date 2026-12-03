# Exp 7 CRUD Operations on Products Collection using MongoDB

## **Date: 03/12/2026**

## AIM:

To implement **CRUD (Create, Read, Update, and Delete) Operations using MongoDB** on a Products collection to store, retrieve, modify, and delete product information.

## DESIGN STEPS:

### Step 1:

Fork the given repository and clone the forked repository from GitHub.

### Step 2:

Open **MongoDB Shell (mongosh)** or MongoDB Compass and create a database for storing product information.

### Step 3:

Create a collection named **Products** with the fields **id, name, brand, price, category, stock,** and **tags**.

### Step 4:

Insert the following product records into the Products collection.

| id | name       | brand    | price | category    | stock | tags                       |
| -- | ---------- | -------- | ----: | ----------- | ----: | -------------------------- |
| 1  | Laptop     | Dell     | 55000 | Electronics |    30 | ["computer", "technology"] |
| 2  | Smartphone | Samsung  | 30000 | Electronics |    50 | ["mobile", "android"]      |
| 3  | Headphones | Sony     |  2500 | Accessories |   100 | ["audio", "music"]         |
| 4  | Smartwatch | Apple    | 45000 | Electronics |    20 | ["wearable", "ios"]        |
| 5  | Keyboard   | Logitech |  1200 | Accessories |    80 | ["computer", "typing"]     |

### Step 5:

Perform the **Create operation** by inserting all the given product documents into the Products collection.

### Step 6:

Perform the **Read operation** to display all the documents available in the Products collection.

### Step 7:

Retrieve products based on conditions such as **product ID, category, price, brand, stock,** and **tags**.

### Step 8:

Perform the **Update operation** to modify selected product information such as **price, stock,** or **tags**.

### Step 9:

Perform an update operation on multiple documents belonging to a particular product category.

### Step 10:

Perform the **Delete operation** to remove a selected product document from the Products collection.

### Step 11:

Display the final Products collection and verify the changes made through the CRUD operations.

### Step 12:

Execute all the MongoDB commands, capture the required outputs, commit the completed experiment, and push the changes to the forked GitHub repository.

## PROGRAM:

### To create a database
```
use mydatabase
```

### To create collection "products"
```
db.createCollection("products")
```

### To insert all product in product collections
```
db.products.insertMany([
    {
      _id: 1,
      name: "Laptop",
      brand: "Dell",
      price: 55000,
      category: "Electronics",
      stock: 30,
      tags: ["computer", "technology"]
    },
    {
      _id: 2,
      name: "Smartphone",
      brand: "Samsung",
      price: 30000,
      category: "Electronics",
      stock: 50,
      tags: ["mobile", "android"]
    },
    {
      _id: 3,
      name: "Headphones",
      brand: "Sony",
      price: 2500,
      category: "Accessories",
      stock: 100,
      tags: ["audio", "music"]
    },
    {
      _id: 4,
      name: "Smartwatch",
      brand: "Apple",
      price: 45000,
      category: "Electronics",
      stock: 20,
      tags: ["wearable", "ios"]
    },
    {
      _id: 5,
      name: "Keyboard",
      brand: "Logitech",
      price: 1200,
      category: "Accessories",
      stock: 80,
      tags: ["computer", "typing"]
    }
  ])
```

### To read all product in products collection
```
db.products.find().pretty()
```

### To read products below 5000
```
db.products.find({ price: { $lt: 5000 } })
```

### To read only accessories
```
db.products.find({ category: "Accessories" })
```

### To read electronics below 50,000
```
db.products.find({
  $and: [
    { category: "Electronics" },
    { price: { $lt: 50000 } }
  ]
})
```

### To update laptop price
```
db.products.updateOne(
  { name: "Laptop" },
  { $set: { price: 52000 } }
)
```

### To increase keyboard stock by 10
```
db.products.updateOne(
  { name: "Keyboard" },
  { $inc: { stock: 10 } }
)
```

### To add premium tag to smartwatch
```
db.products.updateOne(
  { name: "Smartwatch" },
  { $push: { tags: "premium" } }
)
```

### To delete Keyboard
```
db.products.deleteOne({
  name: "Keyboard"
})
```
## OUTPUT:

### After inserting all products

<img width="1386" height="273" alt="image" src="https://github.com/user-attachments/assets/303005b9-76c0-4f00-aa0b-d55d34844d00" />


### After reading all products

<img width="924" height="2001" alt="image" src="https://github.com/user-attachments/assets/bfd5e9b1-9cfa-4ea1-a048-2324ee3a70bb" />


### After reading products priced below 5000

<img width="1395" height="1047" alt="image" src="https://github.com/user-attachments/assets/7a4e8aba-927f-43a3-9709-d4abdfcb1c14" />


### After reading only accessories

<img width="1398" height="1047" alt="image" src="https://github.com/user-attachments/assets/786017fc-79d8-428d-89e8-4d397948c749" />


### After reading electronics priced below 50000

<img width="1419" height="1065" alt="image" src="https://github.com/user-attachments/assets/3a05d043-3c52-4fe6-936f-aec2145973a7" />


### After updating the products collection

<<img width="903" height="2007" alt="image" src="https://github.com/user-attachments/assets/e419ea55-a40b-47b9-a724-b787a0541565" />

### After deleting Keyboard

<img width="1302" height="1938" alt="image" src="https://github.com/user-attachments/assets/efa776ae-f877-4a3f-8966-496447bafd95" />


## RESULT:

The **CRUD Operations on the Products Collection using MongoDB** were implemented successfully. The product documents were created, retrieved, updated, and deleted using appropriate MongoDB commands, and the final changes were successfully verified in the Products collection.
