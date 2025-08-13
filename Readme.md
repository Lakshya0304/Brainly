# Brainly Project

## Overview

Brainly is a full-stack application for managing and sharing content such as tweets, videos, and links. It features a modern React client and a Node.js/Express server with MongoDB. The app supports user authentication, content management, sharing, and a responsive UI with dark mode.

---
## API Endpoints

### User Routes

| Method | Endpoint           | Description                        |
|--------|--------------------|------------------------------------|
| POST   | `/signup`          | User registration.                 |
| POST   | `/signin`          | User login.                        |
| POST   | `/changepassword`  | Change user password.              |
| GET    | `/profile`         | Get user profile info.             |
| PUT    | `/profile`         | Update user profile info.          |

### Content Routes

| Method | Endpoint           | Description                        |
|--------|--------------------|------------------------------------|
| POST   | `/content`         | Add new content.                   |
| GET    | `/content`         | Get all content.                   |
| GET    | `/content/:id`     | Get specific content.              |
| PUT    | `/content/:id`     | Update content.                    |
| DELETE | `/content`         | Delete all content.                |
| DELETE | `/content/:id`     | Delete specific content.           |

### Sharing Routes

| Method | Endpoint           | Description                        |
|--------|--------------------|------------------------------------|
| POST   | `/shareon`         | Enable sharing for user content.   |
| POST   | `/shareoff`        | Disable sharing.                   |
| GET    | `/shareon`         | Get sharing status.                |
| GET    | `/share/:id`       | Access shared content by link.     |

---

## Directory Structure

### Client

```
brainly-client/
├── public/
├── src/
│   ├── components/   # UI components (Navbar, Sidebar, UI, etc.)
│   ├── lib/          # Utility functions
│   ├── pages/        # Page components (Dashboard, Tweets, Videos, etc.)
│   ├── store/        # State management (Recoil atoms)
```

### Server

```
brainly-server/
├── app/
│   ├── controller/   # Route controllers
│   ├── database/     # DB connection
│   ├── jwt/          # JWT utilities
│   ├── model/        # Mongoose models
│   ├── routes/       # Express routes
```

---

## How to Run

### Prerequisites
- Node.js and npm installed.
- MongoDB connection string.

### Client
1. Navigate to `brainly-client/`.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Add a `.env ` file with:
    ```
    VITE_API_BASE="http://localhost:3000"
4. Start the development server:
   ```bash
   npm run dev
   ```

### Server
1. Navigate to `brainly-server/`.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Add a `.env` file with:
   ```
   JWT_SECRET_KEY="your_secret_key"
   MONGODB_URI="your_mongo_db_url"
   CORS_ORIGIN="http://localhost:5173"
   ```
4. Start the server:
   ```bash
   npm run dev
   ```

---

## Acknowledgments
- **React**: Frontend framework.
- **TailwindCSS**: Modern, responsive design.
- **MongoDB**: Database.
- **Express**: Backend framework.
- **Zod**: Input validation.
- **Recoil**: State management.
- **React Icons**: Modern icons.
- **React Hot Toast**: Toast notifications.
