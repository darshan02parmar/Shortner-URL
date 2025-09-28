# 🔗 URL Shortener - Frontend

The frontend application for the URL Shortener, built with React, Vite, and modern web technologies.

## 🚀 Tech Stack

- **React 18** - Modern React with hooks and concurrent features
- **Vite** - Fast build tool and development server
- **TanStack Router** - Type-safe routing with file-based routing
- **TanStack Query** - Powerful data synchronization for React
- **Redux Toolkit** - Predictable state container for JavaScript apps
- **Tailwind CSS** - Utility-first CSS framework
- **Axios** - Promise-based HTTP client

## 📋 Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Backend server running (see Backend README)

## 🛠️ Installation

```bash
# Install dependencies
npm install

# Start development server
npm run dev
```

The application will run on `http://localhost:5173`

## 📁 Project Structure

```
FRONTEND/
├── src/
│   ├── api/                # API service functions
│   │   ├── shortUrl.api.js
│   │   └── user.api.js
│   ├── components/         # Reusable UI components
│   │   ├── LoginForm.jsx
│   │   ├── NavBar.jsx
│   │   ├── RegisterForm.jsx
│   │   ├── UrlForm.jsx
│   │   └── UserUrl.jsx
│   ├── pages/              # Page components
│   │   ├── AuthPage.jsx
│   │   ├── DashboardPage.jsx
│   │   └── HomePage.jsx
│   ├── routing/            # Route definitions
│   │   ├── auth.route.js
│   │   ├── dashboard.js
│   │   ├── homepage.js
│   │   └── routeTree.js
│   ├── store/              # Redux store configuration
│   │   ├── slice/
│   │   │   └── authSlice.js
│   │   └── store.js
│   ├── utils/              # Utility functions
│   │   ├── axiosInstance.js
│   │   ├── errorHandler.js
│   │   └── helper.js
│   ├── main.jsx           # React app entry point
│   ├── RootLayout.jsx     # Root layout component
│   └── index.css          # Global styles
├── index.html             # HTML template
├── vite.config.js        # Vite configuration
└── package.json
```

## 🎨 UI Components

### Core Components
- **NavBar** - Navigation bar with authentication state
- **LoginForm** - User login form with validation
- **RegisterForm** - User registration form
- **UrlForm** - URL shortening form
- **UserUrl** - Display component for user's URLs

### Pages
- **HomePage** - Landing page with URL shortening
- **AuthPage** - Authentication page (login/register)
- **DashboardPage** - User dashboard with URL management

## 🔄 State Management

### Redux Store
- **authSlice** - Authentication state management
  - User login/logout state
  - Authentication tokens
  - User profile information

### TanStack Query
- Data fetching and caching
- Background updates
- Optimistic updates
- Error handling

## 🛣️ Routing

### TanStack Router Configuration
- **File-based routing** - Routes defined in separate files
- **Type-safe routing** - Compile-time route validation
- **Nested routes** - Hierarchical route structure
- **Route guards** - Protected routes for authenticated users

### Route Structure
```
/                    # HomePage - Public URL shortening
/auth               # AuthPage - Login/Register
/dashboard          # DashboardPage - User URLs (Protected)
```

## 🎯 Features

### Authentication
- User registration and login
- Secure token management
- Protected routes
- Automatic token refresh

### URL Management
- Create short URLs
- View user's URL history
- Click tracking
- URL deletion (if implemented)

### User Experience
- Responsive design
- Loading states
- Error handling
- Form validation
- Real-time updates

## 🔧 Configuration

### Vite Configuration
```javascript
// vite.config.js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [
    react(),
    tailwindcss()
  ],
})
```

### API Configuration
```javascript
// src/utils/axiosInstance.js
const axiosInstance = axios.create({
  baseURL: "http://localhost:3000",
  timeout: 10000,
  withCredentials: true
})
```

## 🧪 Development

### Available Scripts
```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run preview      # Preview production build
npm run lint         # Run ESLint
```

### Development Server
- **Hot Module Replacement (HMR)** - Instant updates during development
- **Fast Refresh** - Preserves component state during updates
- **ESLint Integration** - Real-time linting

## 🎨 Styling

### Tailwind CSS
- Utility-first CSS framework
- Responsive design utilities
- Custom component classes
- Dark mode support (if implemented)

### Global Styles
- CSS reset and base styles
- Custom CSS variables
- Component-specific styles

## 🔌 API Integration

### Axios Instance
- Configured base URL
- Request/response interceptors
- Error handling
- Credential management

### API Services
- **shortUrl.api.js** - URL shortening operations
- **user.api.js** - User management operations

## 🚀 Build & Deployment

### Production Build
```bash
npm run build
```

This creates a `dist` folder with optimized production files.

### Deployment Options
- **Vercel** - Zero-config deployment
- **Netlify** - Static site hosting
- **GitHub Pages** - Free hosting for public repos
- **AWS S3** - Scalable cloud storage

### Build Optimization
- Code splitting
- Tree shaking
- Asset optimization
- Bundle analysis

## 🐛 Troubleshooting

### Common Issues

**API Connection Errors**
- Ensure backend server is running on port 3000
- Check CORS configuration in backend
- Verify API base URL in axiosInstance

**Build Errors**
- Clear node_modules and reinstall: `rm -rf node_modules && npm install`
- Check for TypeScript errors if using TS
- Verify all imports are correct

**Styling Issues**
- Ensure Tailwind CSS is properly configured
- Check for conflicting CSS classes
- Verify Tailwind directives in CSS

## 📱 Responsive Design

The application is fully responsive and works on:
- Desktop (1024px+)
- Tablet (768px - 1023px)
- Mobile (320px - 767px)

## 🔒 Security Considerations

- HTTP-only cookies for authentication
- CSRF protection
- Input validation
- XSS prevention
- Secure API communication

## 🧪 Testing

### Testing Setup (if implemented)
```bash
npm test             # Run tests
npm run test:watch   # Run tests in watch mode
npm run test:coverage # Run tests with coverage
```

### Testing Libraries
- **Vitest** - Fast unit testing framework
- **React Testing Library** - Component testing utilities
- **Jest** - JavaScript testing framework

## 📈 Performance

### Optimization Features
- Code splitting with React.lazy()
- Memoization with React.memo()
- Optimized re-renders
- Bundle size optimization
- Image optimization

### Performance Monitoring
- Bundle analyzer
- Lighthouse audits
- Core Web Vitals tracking

## 🎯 Future Enhancements

- [ ] Dark mode toggle
- [ ] URL analytics dashboard
- [ ] Bulk URL operations
- [ ] Custom short URLs
- [ ] QR code generation
- [ ] URL expiration dates
- [ ] Social sharing features

---

**Frontend Application Documentation** 📱✨