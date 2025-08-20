# SmartStudy GH - Education Platform

A comprehensive web application for students and administrators to manage course notes, take quizzes, and enhance learning through third-party API integrations.

## 🚀 Features

### User Authentication
- **Firebase Authentication** for secure user management
- **Role-based access**: Student and Admin roles
- Sign up, login, and logout functionality

### CRUD Operations
- **Admin Features**:
  - Create, edit, and delete course notes
  - Create, edit, and delete quizzes
  - Manage study materials
- **Student Features**:
  - View course notes
  - Take interactive quizzes
  - Track learning progress

### Third-Party API Integration
- **Dictionary API** integration for word definitions in quizzes
- **Study tips** powered by external education APIs
- Enhanced learning experience with real-time data

### Responsive Design
- **Mobile-first** approach with TailwindCSS
- **Cross-platform** compatibility
- **Modern UI/UX** design

## 🛠️ Tech Stack

### Frontend
- **React 18** with functional components and hooks
- **TailwindCSS** for styling
- **React Router** for navigation
- **Axios** for API calls
- **Firebase SDK** for authentication

### Backend
- **Node.js** with Express.js
- **Firebase Admin SDK** for server-side operations
- **Firebase Firestore** as the database
- **JWT** for secure authentication
- **CORS** enabled for cross-origin requests

### Database & Authentication
- **Firebase Firestore** for data persistence
- **Firebase Authentication** for user management
- **Real-time** data synchronization

### Deployment
- **Frontend**: Netlify
- **Backend**: Render
- **Database**: Firebase (hosted)

## 📁 Project Structure

```
SmartStudy-GH/
├── client/                 # React Frontend
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── context/
│   │   ├── hooks/
│   │   └── utils/
│   ├── package.json
│   └── tailwind.config.js
├── server/                 # Node.js Backend
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── config/
│   ├── package.json
│   └── server.js
└── README.md
```

## 🚀 Setup Instructions

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Firebase account
- Git

### 1. Clone the Repository
```bash
git clone <repository-url>
cd SmartStudy-GH
```

### 2. Firebase Setup
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create a new project
3. Enable Authentication (Email/Password)
4. Create Firestore Database
5. Get your Firebase config

### 3. Environment Variables Setup

#### Frontend (.env)
Create `client/.env`:
```env
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
REACT_APP_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
REACT_APP_FIREBASE_APP_ID=your_app_id
REACT_APP_API_URL=http://localhost:5000/api
```

#### Backend (.env)
Create `server/.env`:
```env
PORT=5000
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_PRIVATE_KEY_ID=your_private_key_id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your_project.iam.gserviceaccount.com
FIREBASE_CLIENT_ID=your_client_id
FIREBASE_AUTH_URI=https://accounts.google.com/o/oauth2/auth
FIREBASE_TOKEN_URI=https://oauth2.googleapis.com/token
FIREBASE_AUTH_PROVIDER_X509_CERT_URL=https://www.googleapis.com/oauth2/v1/certs
FIREBASE_CLIENT_X509_CERT_URL=https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-xxxxx%40your_project.iam.gserviceaccount.com
JWT_SECRET=your_jwt_secret
```

### 4. Install Dependencies

#### Frontend
```bash
cd client
npm install
```

#### Backend
```bash
cd server
npm install
```

### 5. Run the Application

#### Development Mode
```bash
# Terminal 1 - Backend
cd server
npm run dev

# Terminal 2 - Frontend
cd client
npm start
```

The application will be available at:
- Frontend: http://localhost:3000
- Backend: http://localhost:5000

## 🚀 Deployment Guide

### Frontend Deployment (Netlify)

1. **Build the React App**
```bash
cd client
npm run build
```

2. **Deploy to Netlify**
   - Connect your GitHub repository to Netlify
   - Set build command: `npm run build`
   - Set publish directory: `build`
   - Add environment variables in Netlify dashboard

### Backend Deployment (Render)

1. **Prepare for Deployment**
   - Ensure all environment variables are set in Render dashboard
   - Update CORS settings for production domain

2. **Deploy to Render**
   - Connect your GitHub repository to Render
   - Set build command: `npm install`
   - Set start command: `npm start`
   - Add environment variables in Render dashboard

### Environment Variables for Production

Update the frontend API URL to point to your deployed backend:
```env
REACT_APP_API_URL=https://your-backend-url.onrender.com/api
```

## 📊 Sample Data

The application includes sample data for testing:

### Sample Notes
- Introduction to React
- JavaScript Fundamentals
- CSS Grid and Flexbox
- Node.js Basics

### Sample Quizzes
- React Fundamentals Quiz
- JavaScript Quiz
- Web Development Quiz

## 🔐 Security Features

- **Firebase Authentication** for secure user management
- **JWT tokens** for API authentication
- **Role-based access control**
- **Input validation** and sanitization
- **CORS** protection
- **Environment variables** for sensitive data

## 🧪 Testing

### Manual Testing
1. **Authentication Flow**
   - Register new user
   - Login with credentials
   - Test role-based access

2. **Admin Features**
   - Create/edit/delete notes
   - Create/edit/delete quizzes
   - Manage user access

3. **Student Features**
   - View course notes
   - Take quizzes
   - View results

### API Testing
Use tools like Postman or Thunder Client to test backend endpoints:
- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/notes`
- `POST /api/notes`
- `GET /api/quizzes`
- `POST /api/quizzes`

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📝 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## 🔄 Updates

- **v1.0.0**: Initial release with core features
- Authentication system
- CRUD operations for notes and quizzes
- Third-party API integration
- Responsive design
- Deployment ready

---

**SmartStudy GH** - Empowering education through technology! 🎓✨
