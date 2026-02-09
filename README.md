# YelpCamp

A full-stack web application for discovering and sharing campgrounds. This project was built using the **MVC (Model-View-Controller)** design pattern to ensure a clean separation of concerns and scalable code.



## 📁 Project Structure

The repository is organized into the following directories:

* **`models/`**: Contains Mongoose schemas for `Campground`, `Comment`, and `User`.
* **`routes/`**: Modularized Express routes for cleaner code management (Campgrounds, Comments, and Auth).
* **`views/`**: EJS templates for the UI. Includes `partials/` for reusable components like headers and footers.
* **`middleware/`**: Contains logic for authentication and authorization (e.g., checking if a user is the owner of a post).
* **`public/`**: Static assets, including custom CSS stylesheets for the landing and main pages.
* **`app.js`**: The central configuration file for the Express application.
* **`seeds.js`**: A script to seed the database with initial data for development and testing.

## 🚀 Key Features

* **User Authentication**: Secure signup and login functionality.
* **Authorization**: Permission-based access (users can only edit/delete their own posts).
* **Flash Messages**: Real-time feedback for user actions (e.g., "Successfully logged in").
* **Responsive UI**: Styled with Bootstrap and custom CSS for a mobile-friendly experience.

## 🛠️ Tech Stack

| Technology | Usage |
| :--- | :--- |
| **Node.js** | Runtime Environment |
| **Express.js** | Web Framework |
| **MongoDB** | NoSQL Database |
| **Mongoose** | MongoDB Object Modeling |
| **EJS** | Server-side Templating |
| **Passport.js** | Authentication Middleware |
