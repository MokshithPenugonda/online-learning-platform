# 🎓 EduQuest - Explore, Learn, and Thrive

<div align="center">

![React](https://img.shields.io/badge/React-19.2.0-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7.2.4-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Chakra UI](https://img.shields.io/badge/Chakra_UI-3.30.0-319795?style=for-the-badge&logo=chakraui&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-7.9.6-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)

**A modern, full-featured e-learning platform built with React and Chakra UI**

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Usage](#-usage) • [Tech Stack](#-tech-stack)

</div>

---

## 📋 Overview

EduQuest is a comprehensive e-learning platform that allows users to browse courses, read educational blog posts, and interact with the platform's content. It includes a powerful admin dashboard for managing courses, blogs, and viewing user messages. The platform features authentication, dark/light mode, responsive design, and data visualization.

## Features

### User Features
- **Browse & Search Courses** - Find courses with real-time search and filtering
- **Course Details** - View comprehensive information about each course
- **Blog Articles** - Read educational content and insights
- **Team & Testimonials** - Learn about instructors and read reviews
- **Pricing Plans** - Explore subscription options
- **Contact Form** - Send messages and inquiries
- **Dark/Light Mode** - Toggle between themes with persistent preference


### Admin Features
- **Analytics Dashboard** - View statistics and insights
- **Data Visualizations** - Bar and pie charts for enrollment data
- **Course Management** - Full CRUD operations on courses
- **Blog Management** - Create, edit, and delete blog posts
- **Message Inbox** - View messages from contact form
- **Protected Routes** - Role-based access control


### Light Mode
- Modern and clean interface with teal accents
- Easy on the eyes for daytime use

### Dark Mode
- Automatic color scheme adaptation
- Comfortable viewing in low-light environments

## Demo

### Demo Credentials

**Admin Account:**
- Email: `admin@eduquest.com`
- Password: `admin123`

**Regular User Account:**
- Email: `user@eduquest.com`
- Password: `user123`

## Tech Stack

### Frontend
- **React 19.2.0** - Modern UI library with latest features
- **Vite 7.2.4** - Lightning-fast build tool and dev server
- **Chakra UI 3.30.0** - Accessible component library
- **React Router DOM 7.9.6** - Client-side routing
- **Axios 1.13.2** - HTTP client for API requests
- **Chart.js 4.5.1** - Data visualization library
- **React Chart.js 2** - React wrapper for Chart.js
- **next-themes 0.4.6** - Theme management system
- **React Icons 5.5.0** - Icon library

### Backend (Mock)
- **JSON Server 1.0.0-beta.3** - Fake REST API for development

### Development Tools
- **ESLint** - Code linting
- **Concurrently** - Run multiple commands simultaneously
- **Vite TSConfig Paths** - Path alias support

## Installation

### Prerequisites
- Node.js 16+ installed
- npm or yarn package manager

### Steps

1. **Clone the repository**
```bash
git clone <repository-url>
cd eduquest
```

2. **Install dependencies**
```bash
npm install
```

3. **Start development servers**
```bash
npm run dev:all
```

This starts both the Vite dev server (port 5173) and JSON Server (port 3001).

### Alternative: Run Separately

**Frontend only:**
```bash
npm run dev
```

**Backend only:**
```bash
npm run server
```

## Usage

### Development
```bash
npm run dev:all
```
- Frontend: http://localhost:5173
- Backend API: http://localhost:3001

### Production Build
```bash
npm run build
```
Creates optimized production build in `dist/` folder.


## Key Features Explained

### Authentication System
- Context API for global auth state
- LocalStorage persistence
- Role-based access (admin/user)
- Protected routes for admin pages

### Theme Management
- Integrates Chakra UI with next-themes
- Automatic color mode detection
- Persistent theme preference
- All components adapt automatically

### API Service Layer
- Centralized Axios configuration
- Separate service files for each resource
- Easy to swap mock API with real backend
- Error handling and loading states


## Database Schema

The `db.json` file contains:
- **users** - User accounts with roles
- **courses** - Course catalog
- **blogs** - Blog articles
- **testimonials** - User testimonials
- **team** - Team member profiles
- **pricing** - Subscription plans
- **contacts** - Contact form submissions


## 📝 License

This project is open source and available for educational purposes.

## 👨‍💻 Author

Built with ❤️ for learning and educational purposes.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!

Made with React and Chakra UI

</div>
