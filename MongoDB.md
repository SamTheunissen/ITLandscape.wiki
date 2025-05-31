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

Like we did with WordPress, let's first get the image from Docker Hub with the following command:

```bash
docker pull mongo
```

Then choose a directory you want your files to end up in and make another Docker-compose.yml file with as contents:

```bash
version: '3.7'
services:
  mongodb:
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
```
![afbeelding](https://github.com/user-attachments/assets/55c8cca7-d02c-4a1e-8118-592466c5580e)
