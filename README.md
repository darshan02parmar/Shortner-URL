# 🔗 URL Shortener

A modern, full-stack URL shortener application built with React and Node.js. Create short, memorable URLs that redirect to your original long URLs with user authentication and URL management features.

## ✨ Features

- **URL Shortening**: Convert long URLs into short, shareable links
- **User Authentication**: Secure registration and login system
- **URL Management**: View, manage, and track your shortened URLs
- **Responsive Design**: Modern UI built with Tailwind CSS
- **Real-time Updates**: Fast and responsive user interface
- **Secure**: JWT-based authentication with HTTP-only cookies

## 🚀 Tech Stack

### Frontend
- **React 18** - Modern React with hooks
- **Vite** - Fast build tool and dev server
- **TanStack Router** - Type-safe routing
- **TanStack Query** - Data fetching and caching
- **Redux Toolkit** - State management
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - HTTP client for API requests

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - JSON Web Tokens for authentication
- **bcryptjs** - Password hashing
- **nanoid** - URL-safe unique ID generator
- **CORS** - Cross-origin resource sharing

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **MongoDB** (local installation or MongoDB Atlas account)

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd Shortner-URL
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd Backend

# Install dependencies
npm install

# Create environment file
cp .env.example .env
```

**Configure your `.env` file:**
```env
MONGO_URI=mongodb://localhost:27017/urlshortener
# OR for MongoDB Atlas:
# MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/urlshortener

JWT_SECRET=your-super-secret-jwt-key-here
NODE_ENV=development
```

**Start the backend server:**
```bash
# Development mode (with auto-restart)
npm run dev

# Production mode
npm start
```

The backend server will run on `http://localhost:3000`

### 3. Frontend Setup

```bash
# Navigate to frontend directory (in a new terminal)
cd FRONTEND

# Install dependencies
npm install

# Start the development server
npm run dev
```

The frontend application will run on `http://localhost:5173`

## 🗂️ Project Structure

```
Shortner-URL/
├── Backend/                 # Node.js/Express backend
│   ├── src/
│   │   ├── api/            # API route handlers
│   │   ├── components/     # React components
│   │   ├── config/         # Configuration files
│   │   ├── controller/     # Route controllers
│   │   ├── dao/            # Data access objects
│   │   ├── middleware/     # Express middleware
│   │   ├── models/         # Mongoose models
│   │   ├── pages/          # React pages
│   │   ├── routes/         # Express routes
│   │   ├── routing/        # React routing
│   │   ├── services/       # Business logic
│   │   ├── store/          # Redux store
│   │   └── utils/          # Utility functions
│   ├── app.js              # Express app entry point
│   └── package.json
├── FRONTEND/               # React frontend
│   ├── src/
│   │   ├── api/            # API service functions
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── routing/        # Route definitions
│   │   ├── store/          # Redux store configuration
│   │   └── utils/          # Utility functions
│   ├── index.html          # HTML template
│   ├── main.jsx           # React app entry point
│   └── vite.config.js     # Vite configuration
└── README.md
```

## 🔧 API Endpoints

### Authentication
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

### URL Management
- `POST /api/create` - Create short URL
- `GET /api/user/urls` - Get user's URLs
- `GET /:id` - Redirect to original URL

### User Management
- `GET /api/user/profile` - Get user profile
- `PUT /api/user/profile` - Update user profile

## 🎯 Usage

1. **Register/Login**: Create an account or sign in to your existing account
2. **Create Short URL**: Enter a long URL and get a shortened version
3. **Manage URLs**: View all your shortened URLs in the dashboard
4. **Share**: Use the short URLs anywhere - they'll redirect to your original URLs

## 🧪 Development

### Running Tests
```bash
# Backend tests
cd Backend
npm test

# Frontend tests
cd FRONTEND
npm test
```

### Code Formatting
```bash
# Backend
cd Backend
npm run lint

# Frontend
cd FRONTEND
npm run lint
```

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Commit your changes**: `git commit -m 'Add some amazing feature'`
4. **Push to the branch**: `git push origin feature/amazing-feature`
5. **Open a Pull Request**

### Development Guidelines

- Follow the existing code style and conventions
- Write meaningful commit messages
- Add tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting

### Code Style

- Use ESLint configuration provided in the project
- Follow React best practices
- Use meaningful variable and function names
- Add comments for complex logic

## 📝 Environment Variables

### Backend (.env)
```env
MONGO_URI=mongodb://localhost:27017/urlshortener
JWT_SECRET=your-jwt-secret-key
NODE_ENV=development
PORT=3000
```

### Frontend
The frontend automatically connects to `http://localhost:3000` for the API. Update `src/utils/axiosInstance.js` for different environments.

## 🚀 Deployment

### Backend Deployment
1. Set up MongoDB Atlas or your preferred MongoDB hosting
2. Configure environment variables in your hosting platform
3. Deploy to platforms like Heroku, Railway, or Vercel

### Frontend Deployment
1. Build the production version: `npm run build`
2. Deploy the `dist` folder to platforms like Vercel, Netlify, or GitHub Pages

## 🐛 Troubleshooting

### Common Issues

**MongoDB Connection Error**
- Ensure MongoDB is running locally or check your Atlas connection string
- Verify the `MONGO_URI` in your `.env` file

**CORS Issues**
- Check that the frontend URL is whitelisted in the backend CORS configuration
- Ensure credentials are properly configured

**Authentication Issues**
- Verify JWT_SECRET is set in environment variables
- Check that cookies are being sent with requests

## 📄 License

This project is licensed under the ISC License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Your Name** - *Initial work* - [YourGitHub](https://github.com/yourusername)

## 🙏 Acknowledgments

- Thanks to all contributors who have helped improve this project
- Built with modern web technologies and best practices

---

**Happy URL Shortening! 🎉**
