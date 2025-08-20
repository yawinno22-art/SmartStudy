# SmartStudy GH - Deployment Guide

This guide will walk you through deploying the SmartStudy GH application to production.

## Prerequisites

- Firebase account
- Netlify account (for frontend)
- Render account (for backend)
- Git repository

## Step 1: Firebase Setup

### 1.1 Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Add project"
3. Enter project name: "SmartStudy GH"
4. Enable Google Analytics (optional)
5. Click "Create project"

### 1.2 Enable Authentication
1. In Firebase Console, go to "Authentication"
2. Click "Get started"
3. Go to "Sign-in method" tab
4. Enable "Email/Password" provider
5. Click "Save"

### 1.3 Create Firestore Database
1. In Firebase Console, go to "Firestore Database"
2. Click "Create database"
3. Choose "Start in test mode" (for development)
4. Select a location close to your users
5. Click "Done"

### 1.4 Get Firebase Configuration
1. In Firebase Console, go to "Project settings"
2. Scroll down to "Your apps" section
3. Click the web icon (</>) to add a web app
4. Register app with name "SmartStudy GH Web"
5. Copy the Firebase config object

### 1.5 Generate Service Account Key
1. In Firebase Console, go to "Project settings"
2. Go to "Service accounts" tab
3. Click "Generate new private key"
4. Download the JSON file
5. Keep this file secure - it contains sensitive credentials

## Step 2: Backend Deployment (Render)

### 2.1 Prepare Backend
1. Ensure your backend code is in a Git repository
2. Make sure all dependencies are in `server/package.json`
3. Verify the server starts with `npm start`

### 2.2 Deploy to Render
1. Go to [Render Dashboard](https://dashboard.render.com/)
2. Click "New" → "Web Service"
3. Connect your Git repository
4. Configure the service:
   - **Name**: smartstudy-gh-backend
   - **Root Directory**: server
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Plan**: Free (or paid for better performance)

### 2.3 Set Environment Variables
In Render dashboard, go to "Environment" tab and add:

```env
NODE_ENV=production
PORT=10000
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_PRIVATE_KEY_ID=your_private_key_id
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@your_project.iam.gserviceaccount.com
FIREBASE_CLIENT_ID=your_client_id
FIREBASE_AUTH_URI=https://accounts.google.com/o/oauth2/auth
FIREBASE_TOKEN_URI=https://oauth2.googleapis.com/token
FIREBASE_AUTH_PROVIDER_X509_CERT_URL=https://www.googleapis.com/oauth2/v1/certs
FIREBASE_CLIENT_X509_CERT_URL=https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-xxxxx%40your_project.iam.gserviceaccount.com
JWT_SECRET=your_secure_jwt_secret
```

### 2.4 Deploy
1. Click "Create Web Service"
2. Wait for deployment to complete
3. Note the service URL (e.g., `https://smartstudy-gh-backend.onrender.com`)

## Step 3: Frontend Deployment (Netlify)

### 3.1 Prepare Frontend
1. Ensure your frontend code is in a Git repository
2. Make sure all dependencies are in `client/package.json`
3. Verify the app builds with `npm run build`

### 3.2 Deploy to Netlify
1. Go to [Netlify Dashboard](https://app.netlify.com/)
2. Click "New site from Git"
3. Connect your Git repository
4. Configure the build settings:
   - **Base directory**: client
   - **Build command**: `npm run build`
   - **Publish directory**: build
   - **Node version**: 16 (or higher)

### 3.3 Set Environment Variables
In Netlify dashboard, go to "Site settings" → "Environment variables" and add:

```env
REACT_APP_FIREBASE_API_KEY=your_api_key
REACT_APP_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
REACT_APP_FIREBASE_PROJECT_ID=your_project_id
REACT_APP_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
REACT_APP_FIREBASE_APP_ID=your_app_id
REACT_APP_API_URL=https://your-backend-url.onrender.com/api
```

### 3.4 Deploy
1. Click "Deploy site"
2. Wait for deployment to complete
3. Note the site URL (e.g., `https://smartstudy-gh.netlify.app`)

## Step 4: Database Setup

### 4.1 Seed Sample Data
1. Clone your repository locally
2. Navigate to server directory
3. Set up environment variables in `.env` file
4. Run the seed script:
   ```bash
   npm run seed
   ```

### 4.2 Create Admin User
1. Use the registration page to create an admin user
2. Or manually create a user in Firebase Console with admin role

## Step 5: Security Configuration

### 5.1 Firebase Security Rules
Update Firestore security rules in Firebase Console:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users can read their own profile
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Notes - read for all authenticated users, write for admins
    match /notes/{noteId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // Quizzes - read for all authenticated users, write for admins
    match /quizzes/{quizId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
        get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    
    // Quiz attempts - users can read/write their own attempts
    match /quiz_attempts/{attemptId} {
      allow read, write: if request.auth != null && 
        resource.data.userId == request.auth.uid;
    }
  }
}
```

### 5.2 CORS Configuration
Update the CORS settings in `server/server.js` with your frontend domain:

```javascript
app.use(cors({
  origin: ['https://your-frontend-domain.netlify.app'],
  credentials: true
}));
```

## Step 6: Testing

### 6.1 Test Authentication
1. Visit your frontend URL
2. Try registering a new user
3. Test login functionality
4. Verify role-based access

### 6.2 Test CRUD Operations
1. Login as admin user
2. Test creating notes and quizzes
3. Login as student user
4. Test viewing notes and taking quizzes

### 6.3 Test API Endpoints
Use tools like Postman to test:
- `GET /health` - Health check
- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `GET /api/notes` - Get notes
- `GET /api/quizzes` - Get quizzes

## Step 7: Monitoring and Maintenance

### 7.1 Set Up Monitoring
1. Enable Firebase Analytics
2. Set up error tracking (Sentry, LogRocket)
3. Monitor API performance in Render dashboard

### 7.2 Regular Maintenance
1. Keep dependencies updated
2. Monitor Firebase usage and costs
3. Backup database regularly
4. Review security settings

## Troubleshooting

### Common Issues

1. **CORS Errors**
   - Check CORS configuration in backend
   - Verify frontend URL is correct

2. **Firebase Authentication Issues**
   - Verify Firebase config in frontend
   - Check service account credentials

3. **Build Failures**
   - Check Node.js version compatibility
   - Verify all dependencies are installed

4. **Environment Variables**
   - Ensure all variables are set correctly
   - Check for typos in variable names

### Support
- Check Firebase documentation
- Review Render and Netlify documentation
- Check application logs for errors

## Performance Optimization

1. **Enable Firebase Caching**
2. **Use CDN for static assets**
3. **Optimize images and assets**
4. **Implement lazy loading**
5. **Use pagination for large datasets**

## Security Best Practices

1. **Never commit environment variables**
2. **Use strong JWT secrets**
3. **Implement rate limiting**
4. **Regular security audits**
5. **Keep dependencies updated**

---

**Congratulations!** Your SmartStudy GH application is now deployed and ready for use! 🎉

For additional support or questions, refer to the main README.md file or contact the development team.
