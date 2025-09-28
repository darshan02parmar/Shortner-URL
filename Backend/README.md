# 🔗 URL Shortener - Backend

The backend API for the URL Shortener application, built with Node.js, Express.js, and MongoDB.

## 🚀 Tech Stack

- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing
- **nanoid** - URL-safe unique ID generator
- **CORS** - Cross-origin resource sharing
- **dotenv** - Environment variable management

## 📋 Prerequisites

- Node.js (v16 or higher)
- MongoDB (local installation or MongoDB Atlas)
- npm or yarn

## 🛠️ Installation

```bash
# Install dependencies
npm install

# Create environment file
cp .env.example .env
```

## ⚙️ Configuration

Create a `.env` file in the root directory with the following variables:

```env
MONGO_URI=mongodb://localhost:27017/urlshortener
# OR for MongoDB Atlas:
# MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/urlshortener

JWT_SECRET=your-super-secret-jwt-key-here
NODE_ENV=development
PORT=3000
```

## 🚀 Running the Server

```bash
# Development mode (with auto-restart)
npm run dev

# Production mode
npm start
```

The server will run on `http://localhost:3000`

## 📁 Project Structure

```
Backend/
├── src/
│   ├── api/                # API route handlers
│   ├── components/         # React components (if any)
│   ├── config/             # Configuration files
│   │   ├── config.js       # App configuration
│   │   └── monogo.config.js # MongoDB connection
│   ├── controller/         # Route controllers
│   │   ├── auth.controller.js
│   │   ├── short_url.controller.js
│   │   └── user.controller.js
│   ├── dao/                # Data access objects
│   │   ├── short_url.js
│   │   └── user.dao.js
│   ├── middleware/         # Express middleware
│   │   └── auth.middleware.js
│   ├── models/             # Mongoose models
│   │   ├── short_url.model.js
│   │   └── user.model.js
│   ├── routes/             # Express routes
│   │   ├── auth.routes.js
│   │   ├── short_url.route.js
│   │   └── user.routes.js
│   ├── services/           # Business logic
│   │   ├── auth.service.js
│   │   └── short_url.service.js
│   └── utils/              # Utility functions
│       ├── attachUser.js
│       ├── axiosInstance.js
│       ├── errorHandler.js
│       ├── helper.js
│       └── tryCatchWrapper.js
├── app.js                  # Express app entry point
└── package.json
```

## 🔌 API Endpoints

### Authentication Routes (`/api/auth`)
- `POST /register` - User registration
- `POST /login` - User login
- `POST /logout` - User logout

### URL Routes (`/api/create`)
- `POST /` - Create short URL

### User Routes (`/api/user`)
- `GET /profile` - Get user profile
- `PUT /profile` - Update user profile
- `GET /urls` - Get user's URLs

### Redirect Route
- `GET /:id` - Redirect to original URL

## 🔒 Authentication

The API uses JWT (JSON Web Tokens) for authentication with HTTP-only cookies for security.

### Middleware
- `attachUser` - Attaches user info to request object
- `auth.middleware` - Protects routes requiring authentication

## 🗄️ Database Models

### User Model
```javascript
{
  username: String,
  email: String,
  password: String (hashed),
  createdAt: Date,
  updatedAt: Date
}
```

### Short URL Model
```javascript
{
  originalUrl: String,
  shortId: String (unique),
  userId: ObjectId (reference to User),
  clicks: Number,
  createdAt: Date,
  updatedAt: Date
}
```

## 🛡️ Security Features

- Password hashing with bcryptjs
- JWT-based authentication
- HTTP-only cookies
- CORS configuration
- Input validation
- Error handling middleware

## 🧪 Development

### Scripts
```bash
npm start          # Start production server
npm run dev        # Start development server with nodemon
npm test           # Run tests (if configured)
```

### Environment Variables
- `MONGO_URI` - MongoDB connection string
- `JWT_SECRET` - Secret key for JWT signing
- `NODE_ENV` - Environment (development/production)
- `PORT` - Server port (default: 3000)

## 🐛 Troubleshooting

### Common Issues

**MongoDB Connection Error**
- Ensure MongoDB is running locally
- Check your MongoDB Atlas connection string
- Verify the `MONGO_URI` in your `.env` file

**Port Already in Use**
- Change the `PORT` in your `.env` file
- Kill any process using port 3000

**JWT Errors**
- Ensure `JWT_SECRET` is set in your `.env` file
- Check that cookies are being sent properly

## 📝 API Documentation

### Request/Response Examples

**Register User**
```bash
POST /api/auth/register
Content-Type: application/json

{
  "username": "johndoe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Create Short URL**
```bash
POST /api/create
Content-Type: application/json
Cookie: token=jwt_token_here

{
  "originalUrl": "https://www.example.com/very/long/url"
}
```

**Response**
```json
{
  "success": true,
  "data": {
    "originalUrl": "https://www.example.com/very/long/url",
    "shortId": "abc123",
    "shortUrl": "http://localhost:3000/abc123",
    "clicks": 0
  }
}
```

## 🚀 Deployment

1. Set up MongoDB Atlas or your preferred MongoDB hosting
2. Configure environment variables in your hosting platform
3. Deploy to platforms like:
   - Heroku
   - Railway
   - Vercel
   - DigitalOcean
   - AWS

### Production Checklist
- [ ] Set `NODE_ENV=production`
- [ ] Use strong `JWT_SECRET`
- [ ] Configure MongoDB Atlas with proper security
- [ ] Set up CORS for your frontend domain
- [ ] Enable HTTPS
- [ ] Set up monitoring and logging

---

**Backend API Documentation** 📚