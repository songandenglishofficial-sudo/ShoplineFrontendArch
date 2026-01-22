# Shopline Frontend - Architecture & Structure Documentation

## 📋 Table of Contents
1. [Project Overview](#project-overview)
2. [Technology Stack](#technology-stack)
3. [Project Structure](#project-structure)
4. [Architecture Patterns](#architecture-patterns)
5. [Key Components](#key-components)
6. [Data Flow](#data-flow)
7. [Routing Architecture](#routing-architecture)
8. [State Management](#state-management)
9. [API Integration](#api-integration)
10. [Build & Deployment](#build--deployment)

---

## 🎯 Project Overview

**Shopline Frontend** is a modern React + TypeScript Single Page Application (SPA) for managing Shopify collection sorting, filtering, and segmentation. It provides a comprehensive dashboard interface for store owners to manage their collections, products, filter profiles, sort profiles, and segments.

### Core Features
- **Dashboard**: Analytics and store performance overview
- **Collections Management**: View and manage Shopify collections with product management
- **Filter Profiles**: Create and manage filter profiles for collection filtering
- **Sort Profiles**: Configure sorting profiles for collections
- **Segments**: Define and manage collection segments
- **Account Management**: User settings and billing plan management
- **Bulk Operations**: Perform bulk actions on collections and products
- **Background Tasks**: Monitor and manage background processing tasks

---

## 🛠 Technology Stack

### Core Framework
- **React 19.2.3** - Modern UI library with hooks and concurrent features
- **TypeScript 5.9.3** - Type-safe development with strict mode
- **Vite 7.3.1** - Fast build tool and dev server with HMR

### Routing & Navigation
- **React Router 7.12.0** - Client-side routing with code splitting

### UI & Styling
- **Bootstrap 5.3.8** - CSS framework for responsive design
- **Keen Theme** - Professional UI theme and components (Metronic-based)
- **Bootstrap Icons 1.13.1** - Icon library

### Data Visualization
- **Chart.js 4.5.1** - Data visualization library

### HTTP Client
- **Axios 1.13.2** - Promise-based HTTP client

### Error Tracking
- **Sentry (@sentry/react 10.36.0)** - Error tracking and monitoring

### Development Tools
- **ESLint 9.39.2** - Code linting with flat config
- **TypeScript ESLint** - TypeScript-specific linting rules
- **Sass 1.97.3** - CSS preprocessor

### Utilities
- **clsx 2.1.1** - Conditional class names
- **react-sortablejs 6.1.4** - Drag and drop functionality

---

## 📁 Project Structure

```
shopline-frontend/
├── .github/                    # GitHub workflows and configurations
│   └── workflows/              # CI/CD pipelines
├── public/                     # Static assets
│   └── media/logos/           # Logo and favicon files
├── src/                        # Source code
│   ├── _metronic/             # Keen theme assets and utilities
│   │   ├── assets/            # Theme assets (fonts, icons, styles)
│   │   ├── helpers/           # Theme helper functions and components
│   │   └── ts/                # TypeScript utilities for theme
│   ├── components/            # Reusable UI components
│   │   ├── Charts/           # Chart components (Chart.js)
│   │   ├── Layout/           # Layout components
│   │   │   ├── sidebar/      # Sidebar navigation components
│   │   │   ├── Header.tsx    # Top header component
│   │   │   ├── Breadcrumbs.tsx
│   │   │   └── Layout.tsx    # Main layout wrapper
│   │   └── UI/               # Generic UI components
│   │       ├── Modal.tsx
│   │       ├── Message.tsx   # Toast notifications
│   │       └── DateRangePicker.tsx
│   ├── hooks/                 # Custom React hooks
│   │   ├── useAuth.tsx       # Authentication context and hook
│   │   ├── useNotifications.tsx
│   │   └── usePageTitle.tsx  # Dynamic page title management
│   ├── layout/                # Layout configuration
│   │   ├── components/       # Layout-specific components
│   │   ├── core/             # Layout core logic and configuration
│   │   └── MasterInit.tsx   # Layout initialization
│   ├── pages/                 # Page components (route-level)
│   │   ├── Collections/      # Collection management pages
│   │   │   ├── CollectionsList.tsx
│   │   │   ├── CollectionDetail.tsx
│   │   │   ├── ProductGridView.tsx
│   │   │   ├── ProductListView.tsx
│   │   │   ├── ProductPagination.tsx
│   │   │   └── BulkActionModal.tsx
│   │   ├── FilterProfiles/   # Filter profile pages
│   │   ├── SortProfiles/     # Sort profile pages
│   │   ├── Segments/         # Segment pages
│   │   ├── Dashboard.tsx
│   │   ├── Login.tsx
│   │   ├── AccountSettings.tsx
│   │   ├── BillingPlan.tsx
│   │   ├── BulkOperations.tsx
│   │   └── Tasks.tsx
│   ├── services/              # API client and business logic
│   │   └── api.ts            # Axios-based API client
│   ├── types/                 # TypeScript type definitions
│   │   └── index.ts          # All type definitions
│   ├── utils/                 # Helper functions
│   │   ├── api.ts            # API response utilities
│   │   ├── errors.ts         # Error handling utilities
│   │   ├── formatters.ts     # Data formatting functions
│   │   ├── jwt.ts            # JWT token utilities
│   │   ├── loadIconStyles.ts # Dynamic icon loading
│   │   └── sentry.ts         # Sentry initialization
│   ├── App.tsx                # Root component with routing
│   ├── main.tsx               # Application entry point
│   └── index.css              # Global styles
├── css/                       # Additional CSS files
├── .gitignore
├── AGENTS.md                  # Coding rules and guidelines
├── eslint.config.js          # ESLint configuration
├── index.html                 # HTML template
├── Makefile                   # Build automation
├── package.json               # Dependencies and scripts
├── tsconfig.json              # TypeScript configuration
├── tsconfig.node.json         # TypeScript config for Node.js
└── vite.config.ts             # Vite configuration
```

---

## 🏗 Architecture Patterns

### 1. **Component Architecture**

#### **Presentational Components**
- Located in `components/UI/` and `components/Charts/`
- Pure components that receive props and render UI
- No business logic, only presentation

#### **Container Components (Pages)**
- Located in `pages/`
- Handle data fetching, state management, and business logic
- Connect to API services and manage user interactions

#### **Layout Components**
- Located in `components/Layout/`
- Provide consistent page structure (Header, Sidebar, Breadcrumbs)
- Manage layout state and navigation

### 2. **Separation of Concerns**

```
┌─────────────────────────────────────────┐
│           Presentation Layer            │
│  (Components, Pages, Layout)            │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│         Business Logic Layer            │
│  (Custom Hooks, State Management)      │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│          Service Layer                  │
│  (API Client, Data Fetching)            │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│          External API                   │
│  (Backend REST API)                     │
└─────────────────────────────────────────┘
```

### 3. **Code Splitting Strategy**

- **Route-based splitting**: All pages are lazy-loaded using `React.lazy()`
- **Vendor chunking**: Dependencies split into logical chunks (React, Router, Sentry, Axios, Bootstrap)
- **CSS splitting**: CSS code split per route for optimal loading

### 4. **Type Safety**

- **Strict TypeScript**: All strict checks enabled
- **Centralized types**: All types defined in `types/index.ts`
- **API response typing**: All API responses have TypeScript interfaces
- **No `any` types**: Uses `unknown` and type guards when needed

---

## 🔧 Key Components

### **Application Entry Point**

#### `main.tsx`
- Initializes Sentry for error tracking
- Sets up layout configuration
- Renders root `App` component
- Loads theme styles and icons

#### `App.tsx`
- Configures React Router
- Provides authentication context
- Implements route-based code splitting
- Handles login page routing separately

### **Layout System**

#### `Layout.tsx`
- Main layout wrapper component
- Integrates Sidebar, Header, and Breadcrumbs
- Manages authentication loading state
- Provides layout context

#### `LayoutProvider` (`layout/core/_LayoutProvider.tsx`)
- Manages layout configuration (theme, sidebar state, etc.)
- Persists layout preferences to localStorage
- Handles splash screen display

### **Authentication**

#### `useAuth.tsx` (Hook & Context)
- **AuthProvider**: Context provider for authentication state
- **useAuth**: Hook to access authentication context
- Manages store information and authentication state
- Handles token validation and OAuth callbacks
- Redirects unauthenticated users to login

### **API Client**

#### `services/api.ts`
- **ApiClient**: Centralized HTTP client using Axios
- **Features**:
  - Automatic token injection in requests
  - Token refresh on 401 errors
  - Error formatting and handling
  - Token persistence in localStorage
- **Methods**: `get`, `post`, `patch`, `put`, `delete`

### **Error Handling**

#### `utils/errors.ts`
- **extractErrorMessage**: Extracts user-friendly error messages
- Supports `drf-standardized-errors` format
- Handles various error response structures

### **Routing**

#### Route Structure
```
/                    → Redirects to /dashboard
/dashboard           → Dashboard page
/collections         → Collections list
/collections/:id     → Collection detail
/filter-profiles     → Filter profiles list
/filter-profiles/create → Create filter profile
/filter-profiles/:id/edit → Edit filter profile
/sort-profiles       → Sort profiles list
/sort-profiles/create → Create sort profile
/sort-profiles/:id/edit → Edit sort profile
/segments            → Segments list
/segments/create      → Create segment
/segments/:id         → Segment detail
/account              → Account settings
/billing              → Billing plan
/bulk-operations      → Bulk operations
/tasks                → Background tasks
/login                → Login page (no layout)
```

---

## 🔄 Data Flow

### **Authentication Flow**

```
1. User visits app
   ↓
2. AuthProvider.initialize() checks for tokens
   ↓
3. If tokens exist:
   - Extract store handle from JWT
   - Fetch store data from API
   - Set store in context
   ↓
4. If no tokens:
   - Redirect to /login
   ↓
5. After login:
   - Save tokens from OAuth callback
   - Redirect to /dashboard
```

### **API Request Flow**

```
1. Component calls api.get/post/etc.
   ↓
2. ApiClient intercepts request
   - Adds Authorization header with access token
   ↓
3. Request sent to backend
   ↓
4. Response interceptor handles response:
   - Success: Return data
   - 401 Error: Attempt token refresh
     - If refresh succeeds: Retry original request
     - If refresh fails: Logout and redirect to login
   ↓
5. Component receives data or error
   ↓
6. Component handles error using extractErrorMessage()
```

### **Component Data Flow**

```
1. Component mounts
   ↓
2. useEffect triggers data fetching
   ↓
3. Component calls api service method
   ↓
4. Sets loading state to true
   ↓
5. API request completes
   ↓
6. Updates state with data or error
   ↓
7. Sets loading state to false
   ↓
8. Component re-renders with data
```

---

## 🗺 Routing Architecture

### **Route Configuration**

Routes are defined in `App.tsx` using React Router v7:

```typescript
// Lazy loading for code splitting
const Dashboard = lazy(() => import('./pages/Dashboard'))
const CollectionsList = lazy(() => import('./pages/Collections/CollectionsList'))
// ... etc
```

### **Route Protection**

- **Login page**: Rendered without Layout wrapper
- **Protected routes**: Wrapped in Layout component
- **Authentication check**: Handled by `AuthProvider` in `useAuth.tsx`
- **Automatic redirect**: Unauthenticated users redirected to `/login`

### **Code Splitting Benefits**

- **Initial bundle**: ~25 KB (gzipped) - only core app code
- **Route chunks**: Loaded on-demand when navigating
- **Vendor chunks**: Separated for better caching
- **CSS chunks**: Split per route for optimal loading

---

## 📊 State Management

### **Context API Usage**

#### **1. Authentication Context** (`useAuth.tsx`)
- **State**: `store`, `loading`, `isAuthenticated`
- **Scope**: Global (entire app)
- **Purpose**: Manage user authentication and store information

#### **2. Layout Context** (`layout/core/_LayoutProvider.tsx`)
- **State**: Layout configuration, CSS classes, attributes
- **Scope**: Global (entire app)
- **Purpose**: Manage theme, sidebar state, layout preferences

### **Local Component State**

- **useState**: Used for component-specific state (forms, UI toggles, etc.)
- **useEffect**: Used for side effects (data fetching, subscriptions)
- **useCallback**: Used for memoized callbacks passed to child components
- **useMemo**: Used for expensive calculations

### **State Management Philosophy**

- **No global state library**: Uses React Context API and local state
- **State colocation**: State kept close to where it's used
- **Minimal prop drilling**: Context used when state needs to be shared
- **Simple patterns**: Prefer `useState` over complex state management

---

## 🌐 API Integration

### **API Client Architecture**

```typescript
class ApiClient {
  - client: AxiosInstance
  - accessToken: string | null
  - refreshToken: string | null
  
  Methods:
  - get<T>(url): Promise<T>
  - post<T>(url, data?): Promise<T>
  - patch<T>(url, data?): Promise<T>
  - put<T>(url, data?): Promise<T>
  - delete<T>(url): Promise<T>
  
  Private:
  - loadTokens(): void
  - refreshAccessToken(): Promise<void>
  - formatError(error): ApiError
}
```

### **Request Interceptors**

1. **Before Request**: Adds `Authorization: Bearer <token>` header
2. **After Response**: Handles 401 errors with automatic token refresh

### **Error Handling**

- **Format**: Standardized `ApiError` interface
- **Extraction**: `extractErrorMessage()` utility for user-friendly messages
- **Display**: Toast notifications using `Message` component

### **API Base URL**

- **Development**: `/api` (proxied to `http://localhost:8000/api`)
- **Production**: `VITE_API_BASE_URL` environment variable

---

## 🚀 Build & Deployment

### **Build Configuration** (`vite.config.ts`)

#### **Code Splitting**
```typescript
manualChunks: {
  'vendor-react': React & React DOM
  'vendor-router': React Router
  'vendor-sentry': Sentry
  'vendor-axios': Axios
  'vendor-bootstrap': Bootstrap
  'vendor': Other node_modules
}
```

#### **CSS Optimization**
- CSS code splitting enabled
- Minification in production
- Source maps for debugging

#### **Bundle Analysis**
- Generates `dist/stats.html` after build
- Visual bundle size analysis
- Gzip and Brotli size information

### **Environment Variables**

- `VITE_APP_PUBLIC_URL`: Base URL for the application (default: `/`)
- `VITE_APP_VERSION`: Application version (for Sentry releases)
- `VITE_API_BASE_URL`: Backend API base URL
- `SENTRY_AUTH_TOKEN`: Sentry authentication token (production)
- `SENTRY_ORG`: Sentry organization (default: `ouiteo`)
- `SENTRY_PROJECT`: Sentry project (default: `shopline-frontend`)

### **Build Scripts**

```bash
npm run dev          # Development server (port 3000)
npm run build        # Production build
npm run preview      # Preview production build
npm run lint         # Lint code
npm run type-check   # TypeScript type checking
```

### **Development Server**

- **Port**: 3000
- **HMR**: Hot Module Replacement enabled
- **Proxy**: `/api` → `http://localhost:8000/api`
- **Source Maps**: Enabled for debugging

### **Production Build**

- **Output**: `dist/` directory
- **Optimization**: Minification, tree-shaking, code splitting
- **Source Maps**: Generated for Sentry error tracking
- **Bundle Analysis**: Available at `dist/stats.html`

---

## 🎨 Styling Architecture

### **CSS Framework Stack**

1. **Bootstrap 5**: Base CSS framework
2. **Keen Theme (Metronic)**: Professional UI theme
3. **Custom CSS**: `src/index.css` for app-specific styles
4. **Sass**: Used by Metronic theme

### **Icon System**

- **Keen Icons**: Three variants (duotone, outline, solid)
- **Dynamic Loading**: Icons loaded on-demand
- **Helper Component**: `KTIcon` for consistent icon usage

### **Theme Configuration**

- Managed by `LayoutProvider`
- Persisted to localStorage
- Supports theme switching and layout customization

---

## 🔒 Security

### **Authentication**

- **Token Storage**: localStorage (access_token, refresh_token)
- **Token Refresh**: Automatic on 401 errors
- **Token Validation**: JWT parsing for store handle extraction
- **Protected Routes**: Automatic redirect to login when unauthenticated

### **Error Tracking**

- **Sentry Integration**: Production error monitoring
- **Source Maps**: Uploaded for better error debugging
- **Release Tracking**: Version-based release tracking

---

## 📝 Development Guidelines

### **Code Style**

- Follow rules in `AGENTS.md`
- Prefer functional components
- Use TypeScript strict mode
- Avoid over-abstraction
- Keep components small and focused

### **Best Practices**

1. **Type Safety**: Always define types for props, state, and API responses
2. **Error Handling**: Use `extractErrorMessage()` for user-friendly errors
3. **Code Splitting**: Use `React.lazy()` for route-based splitting
4. **Custom Hooks**: Extract reusable logic into hooks
5. **API Calls**: Use centralized `api` client
6. **State Management**: Prefer local state, use Context when needed

### **File Organization**

- **Components**: Reusable UI components
- **Pages**: Route-level components
- **Hooks**: Custom React hooks
- **Services**: API clients and business logic
- **Types**: TypeScript type definitions
- **Utils**: Helper functions

---

## 🔍 Key Design Decisions

### **Why React Context over Redux?**

- Simpler state management needs
- Less boilerplate
- Better alignment with React patterns
- Sufficient for current app complexity

### **Why Lazy Loading?**

- Reduces initial bundle size
- Improves Time to Interactive (TTI)
- Better user experience on slower connections
- Route-based splitting is natural fit

### **Why Axios over Fetch?**

- Better error handling
- Request/response interceptors
- Automatic JSON parsing
- More mature ecosystem

### **Why TypeScript?**

- Type safety catches errors early
- Better IDE support and autocomplete
- Self-documenting code
- Easier refactoring

---

## 📈 Performance Optimizations

1. **Code Splitting**: Route-based and vendor chunking
2. **Lazy Loading**: All pages loaded on-demand
3. **CSS Splitting**: CSS split per route
4. **Icon Loading**: Icons loaded dynamically
5. **Bundle Analysis**: Regular monitoring of bundle sizes
6. **Tree Shaking**: Unused code eliminated in production

---

## 🧪 Testing Strategy

- **Functional Testing**: Test user interactions, not implementation
- **React Testing Library**: Preferred testing library
- **Mock API Calls**: Mock at service level, not in components
- **Test Behavior**: Focus on what users see and do

---

## 📚 Additional Resources

- **Coding Rules**: See `AGENTS.md` for detailed coding guidelines
- **README**: See `README.md` for setup and usage instructions
- **Type Definitions**: See `src/types/index.ts` for all type definitions

---

## 🔄 Future Considerations

### **Potential Improvements**

1. **State Management**: Consider Redux/Zustand if state complexity grows
2. **Testing**: Add comprehensive test coverage
3. **Performance**: Implement React.memo where beneficial
4. **Accessibility**: Enhance ARIA labels and keyboard navigation
5. **Internationalization**: Add i18n support if needed
6. **PWA**: Consider Progressive Web App features

---

*Last Updated: Based on current codebase structure*
*Version: 0.1.0*
