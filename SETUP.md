# Project Setup Guide

This guide will help you set up both OSM_Website and Admin_Portal projects.

## Prerequisites

- Node.js (v18 or higher)
- npm (v9 or higher)
- Git
- A Firebase account (free tier is sufficient)
- A code editor (VS Code recommended)

## Initial Setup

### 1. Clone and Install Dependencies

```bash
# Install dependencies for OSM_Website
cd OSM_Website
npm install

# Install dependencies for Admin_Portal
cd ../Admin_Portal
npm install
```

### 2. Firebase Setup

#### Create Firebase Projects

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Create two new projects:
   - One for OSM_Website (e.g., "osm-website-prod")
   - One for Admin_Portal (e.g., "admin-portal-prod")
3. For each project, enable the following services:
   - **Authentication**: Enable Email/Password and Google sign-in providers
   - **Firestore Database**: Create in production mode
   - **Storage**: Create a default bucket

#### Get Firebase Configuration

For each project:

1. Go to Project Settings > General
2. Scroll to "Your apps" section
3. Click "Add app" and select Web (</>)
4. Register your app and copy the configuration object

#### Configure Environment Files

For **OSM_Website**:

```bash
cd OSM_Website/src/environments
cp environment.local.example.ts environment.local.ts
```

Edit `environment.local.ts` and replace the placeholders with your Firebase config.

For **Admin_Portal**:

```bash
cd Admin_Portal/src/environments
cp environment.local.example.ts environment.local.ts
```

Edit `environment.local.ts` and replace the placeholders with your Firebase config.

### 3. Install Firebase Dependencies

Both projects need Firebase installed:

```bash
# In OSM_Website directory
npm install firebase @angular/fire

# In Admin_Portal directory
npm install firebase @angular/fire
```

### 4. Update Angular Configuration

Add the following to your `angular.json` under "configurations" to use the local environment:

```json
"local": {
  "fileReplacements": [
    {
      "replace": "src/environments/environment.ts",
      "with": "src/environments/environment.local.ts"
    }
  ]
}
```

Then update `package.json` to add a local dev script:

```json
"scripts": {
  "start:local": "ng serve --configuration=local"
}
```

## Running the Projects

### Development Mode

```bash
# OSM_Website
cd OSM_Website
npm start
# Opens at http://localhost:4200

# Admin_Portal (in a new terminal)
cd Admin_Portal
npm start
# Opens at http://localhost:4200
```

To run with local environment configuration:

```bash
npm run start:local
```

### Production Build

```bash
# OSM_Website
cd OSM_Website
npm run build
# Output in dist/osm-website

# Admin_Portal
cd Admin_Portal
npm run build
# Output in dist/admin-portal
```

## Project Structure

Both projects follow the same structure:

```
src/
├── app/
│   ├── core/                    # Core application services and models
│   │   ├── services/
│   │   │   ├── firebase-auth.service.ts
│   │   │   ├── theme.service.ts
│   │   │   └── toast.service.ts (Admin_Portal only)
│   │   └── models/
│   │       ├── user.model.ts
│   │       └── api.model.ts
│   ├── shared/                  # Shared components (to be created)
│   ├── features/                # Feature modules (to be created)
│   └── layouts/                 # Layout components (to be created)
├── environments/                # Environment configurations
│   ├── environment.ts          # Development config
│   ├── environment.prod.ts     # Production config
│   └── environment.local.ts    # Local config (gitignored)
└── styles.css                   # Global styles with theme system
```

## Theming System

Both projects have a comprehensive theming system with light and dark modes.

### Using the Theme Service

```typescript
import { ThemeService } from './core/services/theme.service';

export class MyComponent {
  constructor(public themeService: ThemeService) {}

  toggleTheme() {
    this.themeService.toggleTheme();
  }
}
```

### Using CSS Variables

```css
.my-component {
  background-color: var(--color-surface);
  color: var(--color-text-primary);
  border: 1px solid var(--color-border);
}
```

### OSM_Website Colors

- **Primary**: Warm Terracotta (#ef5a34)
- **Secondary**: Urban Slate (#717e8d)
- **Accent**: Natural Green (#389064)

### Admin_Portal Colors

- **Primary**: Professional Blue (#3b82f6)
- **Secondary**: Neutral Gray (#6b7280)
- **Accent**: Professional Teal (#14b8a6)

## Authentication

### OSM_Website

Basic authentication for customers:
- Email/Password sign in/up
- Google OAuth
- Password reset

### Admin_Portal

Advanced authentication with RBAC:
- Email/Password sign in
- Google OAuth
- Role-based access control (Super Admin, Admin, Manager, User, Guest)
- Permission-based actions

## Using Toast Notifications (Admin_Portal)

```typescript
import { ToastService } from './core/services/toast.service';

export class MyComponent {
  constructor(private toastService: ToastService) {}

  showSuccess() {
    this.toastService.success('Operation completed successfully!');
  }

  showError() {
    this.toastService.error('An error occurred', 'Error');
  }
}
```

## Best Practices

### Code Style

- Use Prettier for formatting (already configured)
- Follow the naming conventions in `.claude` file
- Write tests for new features
- Document complex logic with comments

### Git Workflow

1. Create a feature branch: `git checkout -b feature/my-feature`
2. Make your changes
3. Commit with descriptive messages: `git commit -m "feat: add user profile page"`
4. Push and create a pull request

### Security

- **NEVER** commit `environment.local.ts` files
- **NEVER** commit Firebase service account keys
- Keep Firebase security rules up to date
- Validate all user input
- Use HTTPS in production

## Firebase Security Rules

### Firestore Rules (Basic Example)

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Users collection
    match /users/{userId} {
      allow read: if request.auth != null;
      allow write: if request.auth.uid == userId ||
                      get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }

    // Add more collections as needed
  }
}
```

### Storage Rules (Basic Example)

```javascript
rules_version = '2';
service firebase.storage {
  match /b/{bucket}/o {
    match /{allPaths=**} {
      allow read: if request.auth != null;
      allow write: if request.auth != null &&
                      request.resource.size < 10 * 1024 * 1024; // 10MB limit
    }
  }
}
```

## Troubleshooting

### Port Already in Use

If port 4200 is in use:
```bash
ng serve --port 4300
```

### Firebase Not Configured Error

Make sure you:
1. Installed @angular/fire: `npm install @angular/fire`
2. Configured environment files with your Firebase config
3. Uncommented the Firebase initialization code in the services

### Theme Not Working

Make sure:
1. Theme service is provided in root (already configured)
2. CSS variables are imported in styles.css (already done)
3. Document element has data-theme attribute

## Next Steps

1. **Create your first components**
   ```bash
   ng generate component features/home
   ng generate component features/auth/login
   ```

2. **Set up routing** in `app.routes.ts`

3. **Create Firebase collections** in Firestore Console

4. **Implement authentication UI** using the FirebaseAuthService

5. **Create shared components** (header, footer, navigation)

## Resources

- [Angular Documentation](https://angular.dev)
- [Firebase Documentation](https://firebase.google.com/docs)
- [TailwindCSS v4 Documentation](https://tailwindcss.com)
- [Angular Fire Documentation](https://github.com/angular/angularfire)

## Support

If you encounter issues:
1. Check the console for error messages
2. Verify environment configuration
3. Ensure all dependencies are installed
4. Check Firebase console for service status
5. Ask Claude Code for help with specific issues

Happy coding!
