# Quick Start Guide - Firebase Integration

## 🚀 Getting Started

### 1. Install Dependencies (Already Done)
```bash
npm install
```

### 2. Configure Firebase Console

#### Enable Authentication:
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your project: **aidietrec**
3. Go to **Authentication** → **Sign-in method**
4. Enable **Email/Password** provider
5. Enable **Google** provider
   - Add your domain to authorized domains (e.g., `localhost` for development)

#### Set Up Firestore:
1. Go to **Firestore Database**
2. Click **Create database** (if not exists)
3. Start in **production mode**

### 3. Deploy Firestore Security Rules

```bash
# Install Firebase CLI (if not already installed)
npm install -g firebase-tools

# Login to Firebase
firebase login

# Initialize Firebase (select Firestore only)
firebase init firestore

# Select your project: aidietrec
# Use the existing firestore.rules file

# Deploy security rules
firebase deploy --only firestore:rules
```

### 4. Run the Application

```bash
npm run dev
```

The app will be available at `http://localhost:5173`

## 🧪 Testing the Implementation

### Test Authentication:
1. Click **"Get Started"** on home page
2. You'll be redirected to login page
3. Create a new account with email/password
4. Try Google Sign-In
5. Verify user info appears in navbar

### Test Diet Plan Creation:
1. After logging in, fill out the form
2. Submit the form
3. Check for **"Diet plan saved successfully!"** message
4. Verify plan appears on results page

### Test History Feature:
1. Click on your name in navbar
2. Select **"My Plans"**
3. View your saved diet plans
4. Click on a plan to view details
5. Click **"Load This Plan"** to pre-fill form

### Test Auto-Load Last Plan:
1. Go to form page
2. If you have previous plans, you'll see a prompt
3. Click **"Load"** to load last plan
4. Click **"Start Fresh"** to start over

### Test Security:
1. Try accessing form without logging in → redirects to login
2. Try accessing history without logging in → redirects to login
3. Log out and verify you can't access protected pages

## 🔧 Troubleshooting

### Firebase errors in console:
- Make sure you've enabled Email/Password in Firebase Console
- Make sure you've enabled Google Sign-In in Firebase Console
- Check that your domain is in authorized domains list

### Security rules errors:
- Deploy the firestore.rules file: `firebase deploy --only firestore:rules`
- Verify rules in Firebase Console → Firestore → Rules tab

### Google Sign-In popup blocked:
- Allow popups for localhost in your browser
- Or use redirect method instead of popup

### Plans not saving:
- Check browser console for errors
- Verify user is authenticated
- Check Firestore rules are deployed
- Verify Firestore database is created

## 📱 Features Available

✅ **Authentication**
- Email/Password signup and login
- Google Sign-In
- User profile in navbar
- Logout functionality

✅ **Diet Plans**
- Auto-save on generation
- View all saved plans
- Delete old plans
- Load previous plans

✅ **Protected Routes**
- Login required for form
- Login required for results
- Login required for history

✅ **User Experience**
- Load last plan prompt
- Success notifications
- Error handling
- Loading states

## 🎯 Next Features You Could Add

- Email verification
- Password reset
- Profile editing
- Plan sharing
- Export to PDF
- Meal reminders
- Progress tracking
- Social features

Enjoy your AI Diet Recommendation System with Firebase! 🎉
