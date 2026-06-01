# Firebase Setup Instructions

## Firestore Security Rules

To deploy the Firestore security rules to your Firebase project:

1. Install Firebase CLI (if not already installed):
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

3. Initialize Firebase in your project (if not already done):
```bash
firebase init firestore
```
- Select your existing project: `aidietrec`
- Accept default names for rules and indexes files

4. Deploy the security rules:
```bash
firebase deploy --only firestore:rules
```

## Security Rules Explanation

The `firestore.rules` file contains the following security rules:

- **Users Collection**: Users can only read and write their own user document
- **Diet Plans Subcollection**: Users can only access their own diet plans
- **Default Deny**: All other access is denied by default

These rules ensure that:
- Users must be authenticated to access data
- Users can only access their own data
- No user can read or modify another user's information

## Firebase Console Setup

You may also need to enable the following in Firebase Console:

1. **Authentication**:
   - Go to Authentication > Sign-in method
   - Enable "Email/Password" provider
   - Enable "Google" provider (add your app's domain to authorized domains)

2. **Firestore Database**:
   - Go to Firestore Database
   - Create database if not exists (start in production mode)
   - The security rules will be deployed from the command line

## Testing

After deploying the rules, test the security:

1. Try to access data while logged out (should fail)
2. Try to access another user's data (should fail)
3. Access your own data (should succeed)
