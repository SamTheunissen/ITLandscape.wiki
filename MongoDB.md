# MongoDB
MongoDB is a powerful, open-source NoSQL database designed to handle large volumes of unstructured data with speed, flexibility, and scalability. Whether you're building a small application or a large-scale enterprise solution, MongoDB provides the tools and features to meet your data storage and management needs.

On this page, you'll discover everything you need to know about MongoDB — from its core concepts and advantages to its use cases and advanced features. Whether you're a developer, data engineer, or just curious about NoSQL databases, you'll find valuable insights into why MongoDB is a popular choice for modern applications.

## NoSQL
The definition from Wikipedia is as follows:

_NoSQL (originally meaning "**N**ot **O**nly [**SQL**](https://en.wikipedia.org/wiki/SQL)" or "non-relational") refers to a type of [database](https://en.wikipedia.org/wiki/Database) design that stores and retrieves data differently from the traditional table-based structure of [relational databases](https://en.wikipedia.org/wiki/Relational_database). Unlike relational databases, which organize data into rows and columns like a spreadsheet, NoSQL databases use a single data structure—such as key–value pairs, wide columns, graphs, or documents—to hold information._

From which we can already seperate some usefull knowledge:

* NoSQL databases are not strictly limited to SQL queries. They may use other methods to store, retrieve, and manage data.
* NoSQL databases are designed for scenarios where relational databases (like MySQL or PostgreSQL) may not be as efficient or flexible.
* The main variants of storing data are Key-Value, Wide-Column, Document and/or Graph.

### Advantages
One of the key advantages of NoSQL databases is their flexibility. Since they don’t require a fixed schema like relational databases, you can add new fields or structures to your data without breaking existing records.

Scalability is another important feature. NoSQL databases are often designed to scale horizontally, meaning they can handle large amounts of data by adding more servers or nodes, rather than scaling up (adding more power to a single machine), which is common with relational databases.

## Setup

### First attempt (not succesful)

Like we did with WordPress, let's first get the image from Docker Hub with the following command:

```bash
docker pull mongo
```

Then choose a directory you want your files to end up in and make another Docker-compose.yml file with as contents:

```bash
services:
  mongodb:
    restart: always
    image: mongo:latest
    container_name: mongodb_container
    environment:
      MONGO_INITDB_ROOT_USERNAME: root
      MONGO_INITDB_ROOT_PASSWORD: 12345678
    ports:
      - 27017:27017
    volumes:
      - ./docker/mongodb_data:/data/db
      - ./docker/init-mongo.js:/docker-entrypoint-initdb.d/init-mongo.js
  mongo-express:
    image: mongo-express
    container_name: mongo-express
    restart: always
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: root
      ME_CONFIG_MONGODB_ADMINPASSWORD: 12345678
      ME_CONFIG_MONGODB_SERVER: mongo
      ME_CONFIG_BASICAUTH_USERNAME: test
      ME_CONFIG_BASICAUTH_PASSWORD: test
```

Sadly this did not seem to work for me as shown in the image below, the command gets stuck untill you forcibly stop it with ctrl+c.

![afbeelding](https://github.com/user-attachments/assets/55c8cca7-d02c-4a1e-8118-592466c5580e)

Although I dislike the idiom, it's nonetheless true that there is more than one way to skin a cat. So let's try once more.

### Second attempt 

Like before let's get the image from Docker Hub, now with a more specific command:

```bash
docker pull mongodb/mongodb-community-server:latest
```
![afbeelding](https://github.com/user-attachments/assets/bd75bb9c-dc00-4cbe-8c28-bd1f40bfb145)

Now let's start this newly gained image right up.

```bash
docker run --name mongodb -p 27017:27017 -d mongodb/mongodb-community-server:latest
```
![afbeelding](https://github.com/user-attachments/assets/80b6535c-2de9-462f-940f-d46786af936c)

Now let's set up the connection with our new shiny database.

But first we now need to install the shell required for this connection: [Link here](https://www.mongodb.com/try/download/shell)

When that is done you might need to restart your CMD for the best result and then run following command:

```bash
mongosh --port 27017
```
![afbeelding](https://github.com/user-attachments/assets/b764153c-59c4-4605-9064-0e3233ba9132)

Now let's begin creating.

```bash
use TestDatabase
db.myCollection.insertOne({ name: "Bob" })

```
![afbeelding](https://github.com/user-attachments/assets/4bc5cd54-d70e-4508-a70b-b51027ab842a)

## Improving your database

The rest is up to you, but here are some basic commands to get you started:

![afbeelding](https://github.com/user-attachments/assets/0e8b1be0-b601-4735-8632-3f41e4c9004b)

| **Command**                                                                                                         | **Explanation**                                                                       |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `mongosh`                                                                                                           | Starts the MongoDB shell and connects to a local MongoDB instance.                    |
| `mongosh "mongodb://localhost:27017/myDatabase"`                                                                    | Connects to a specific database on a local MongoDB instance.                          |
| `mongosh "mongodb://username:password@remote_host:27017/myDatabase"`                                                | Connects to a remote MongoDB instance with authentication.                            |
| `show dbs`                                                                                                          | Lists all databases on the current MongoDB server.                                    |
| `use myDatabase`                                                                                                    | Switches to the specified database (or creates it if it doesn't exist).               |
| `show collections`                                                                                                  | Lists all collections (tables) in the current database.                               |
| `use newDatabase`                                                                                                   | Creates or switches to a new database.                                                |
| `db.dropDatabase()`                                                                                                 | Drops the current database.                                                           |
| `db.createCollection("myCollection")`                                                                               | Creates a new collection (table) in the current database.                             |
| `db.myCollection.drop()`                                                                                            | Drops a collection from the current database.                                         |
| `db.myCollection.find()`                                                                                            | Finds and displays all documents in the specified collection.                         |
| `db.myCollection.insertOne({ name: "Alice", age: 30 })`                                                             | Inserts a single document into the collection.                                        |
| `db.myCollection.insertMany([{ name: "Bob", age: 25 }, { name: "Charlie", age: 35 }])`                              | Inserts multiple documents into the collection.                                       |
| `db.myCollection.find()`                                                                                            | Finds all documents in the collection.                                                |
| `db.myCollection.find({ age: { $gte: 30 } })`                                                                       | Finds documents in the collection where the `age` is greater than or equal to 30.     |
| `db.myCollection.findOne({ name: "Alice" })`                                                                        | Finds a single document matching the query.                                           |
| `db.myCollection.find().pretty()`                                                                                   | Pretty prints the query results in a human-readable format.                           |
| `db.myCollection.updateOne({ name: "Alice" }, { $set: { age: 31 } })`                                               | Updates a single document that matches the query.                                     |
| `db.myCollection.updateMany({ age: { $lt: 30 } }, { $set: { status: "young" } })`                                   | Updates multiple documents that match the query.                                      |
| `db.myCollection.deleteOne({ name: "Bob" })`                                                                        | Deletes a single document that matches the query.                                     |
| `db.myCollection.deleteMany({ age: { $lt: 30 } })`                                                                  | Deletes multiple documents that match the query.                                      |
| `db.myCollection.createIndex({ name: 1 })`                                                                          | Creates an index on the specified field (`name` in this case, 1 for ascending order). |
| `db.myCollection.getIndexes()`                                                                                      | Lists all indexes on the current collection.                                          |
| `db.myCollection.dropIndex("name_1")`                                                                               | Drops an index by its name.                                                           |
| `db.getName()`                                                                                                      | Displays the name of the current database.                                            |
| `db.serverStatus()`                                                                                                 | Provides a status report of the current MongoDB server.                               |
| `db.myCollection.stats()`                                                                                           | Returns statistics for a specific collection.                                         |
