# MongoDB Setup Guide

## MongoDB Atlas Connection String Format

Use this format in `backend/.env`:

```env
MONGO_URI=mongodb+srv://USERNAME:PASSWORD@CLUSTER.mongodb.net/fitness_tracker_db?retryWrites=true&w=majority
```

Replace:
- `USERNAME` with your MongoDB Atlas username
- `PASSWORD` with your MongoDB Atlas password
- `CLUSTER` with your cluster address

## Example Only

```env
MONGO_URI=mongodb+srv://student:student123@cluster0.xxxxx.mongodb.net/fitness_tracker_db?retryWrites=true&w=majority
```

Do not use the example directly. Create your own MongoDB Atlas database.

## MongoDB Shell / Mongosh Connection

MongoDB Atlas also gives a `mongosh` command like this:

```bash
mongosh "mongodb+srv://cluster0.xxxxx.mongodb.net/fitness_tracker_db" --apiVersion 1 --username YOUR_USERNAME
```

After connection, you can check collections:

```bash
show dbs
use fitness_tracker_db
show collections
db.users.find()
db.workouts.find()
db.meals.find()
db.goals.find()
db.weightentries.find()
```
