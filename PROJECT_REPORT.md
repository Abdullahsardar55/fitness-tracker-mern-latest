# FitTrack Pro Project Report

## 1. Introduction and Objectives
FitTrack Pro is a full-stack fitness tracking web application developed using the MERN Stack. The application helps users manage workouts, meals, fitness goals, and weight progress through a clean dashboard and visual analytics.

The main objectives are:
- To develop a complete MERN Stack application.
- To implement authentication and protected user data.
- To perform CRUD operations using REST APIs.
- To store records in MongoDB using Mongoose schemas.
- To create a responsive React interface using Bootstrap.
- To display useful fitness progress through charts.

## 2. Problem Statement
Fitness tracking often becomes difficult when users need to manage exercise records, food intake, calorie targets, and weight progress separately. FitTrack Pro solves this by providing a single dashboard where users can log and monitor all important fitness information.

## 3. System Architecture
The system follows MERN architecture:

```txt
React Frontend  ->  Axios API Calls  ->  Express/Node Backend  ->  Mongoose Models  ->  MongoDB Database
```

Authentication flow:
```txt
User Register/Login -> Backend validates credentials -> JWT generated -> Token stored in localStorage -> Protected API requests use Bearer token
```

## 4. Features and Modules

### Authentication Module
- User registration
- User login
- JWT token generation
- Password hashing using bcrypt
- Protected API routes

### Workout Module
- Add workout
- View workout list
- Edit workout
- Delete workout
- Fields: exercise name, duration, intensity, calories burned, date

### Diet Module
- Add meal
- View meal list
- Edit meal
- Delete meal
- Fields: food name, calories, protein, carbs, fats, date

### Goal Module
- Set daily calorie goal
- Set weekly workout goal
- Set target weight
- View progress bars

### Weight Module
- Add weight entries
- Edit weight entries
- Delete weight entries
- View weight progress chart

### Analytics Module
- Daily calorie intake vs goal chart
- Weekly workout frequency chart
- Nutrition breakdown pie chart
- Weight progress line chart

## 5. Database Design

### User Collection
```js
{
  name: String,
  email: String,
  password: String
}
```

### Workout Collection
```js
{
  user: ObjectId,
  exerciseName: String,
  duration: Number,
  intensity: String,
  caloriesBurned: Number,
  workoutDate: Date
}
```

### Meal Collection
```js
{
  user: ObjectId,
  foodName: String,
  calories: Number,
  protein: Number,
  carbs: Number,
  fats: Number,
  mealDate: Date
}
```

### Goal Collection
```js
{
  user: ObjectId,
  dailyCalories: Number,
  weeklyWorkouts: Number,
  targetWeight: Number
}
```

### WeightEntry Collection
```js
{
  user: ObjectId,
  weight: Number,
  entryDate: Date
}
```

## 6. API Explanation

### Auth APIs
- `POST /api/auth/register` - Register a user
- `POST /api/auth/login` - Login a user
- `GET /api/auth/profile` - Get logged-in user profile

### Workout APIs
- `GET /api/workouts` - Get user workouts
- `POST /api/workouts` - Create workout
- `PUT /api/workouts/:id` - Update workout
- `DELETE /api/workouts/:id` - Delete workout

### Meal APIs
- `GET /api/meals` - Get user meals
- `POST /api/meals` - Create meal
- `PUT /api/meals/:id` - Update meal
- `DELETE /api/meals/:id` - Delete meal

### Goal APIs
- `GET /api/goals` - Get user goals
- `PUT /api/goals` - Update user goals
- `GET /api/goals/weights` - Get weight entries
- `POST /api/goals/weights` - Add weight entry
- `PUT /api/goals/weights/:id` - Update weight entry
- `DELETE /api/goals/weights/:id` - Delete weight entry

## 7. Screenshots of the Project
Add screenshots here after running the project:
- Login screen
- Dashboard screen
- Workout screen
- Diet screen
- Goals screen
- Analytics screen

## 8. Challenges Faced During Development
- Designing a clean schema structure for multiple user-related collections.
- Protecting routes so users only access their own records.
- Creating reusable React components for each feature section.
- Managing real-time chart data from workouts, meals, goals, and weight entries.
- Handling validation on both frontend and backend.

## 9. Conclusion and Future Improvements
FitTrack Pro successfully demonstrates a complete MERN Stack application with frontend, backend, database, authentication, CRUD operations, responsive design, and charts. Future improvements can include admin dashboard, exercise suggestions, meal recommendations, image upload, mobile app support, and AI-based fitness recommendations.
