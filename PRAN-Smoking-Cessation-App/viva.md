# PRAN - Viva Preparation Document

---

## 1. PROJECT INTRODUCTION

### What is PRAN?
PRAN is an **AI-powered web application** that helps people quit smoking by tracking their progress, managing cravings, and providing 24/7 AI support through a chatbot called BreathBot.

### Why was it built?
- Smoking is a major health issue affecting millions
- People need constant support during their quit journey
- Traditional methods lack real-time assistance
- Need for personalized tracking and motivation

### Problem Statement
People trying to quit smoking face:
- Lack of 24/7 support
- No way to track cravings and triggers
- Difficulty seeing progress
- Need for instant motivation during cravings

### Solution Overview
PRAN provides:
- **BreathBot AI** - 24/7 chatbot for instant support
- **Craving Log** - Track and analyze craving patterns
- **Dashboard** - Visual progress tracking (days smoke-free, money saved)
- **Insights** - Analytics to understand triggers
- **Dark/Light Mode** - Comfortable user experience

---

## 2. TECH STACK (DETAILED)

### Frontend Technologies

#### React.js
**What:** JavaScript library for building user interfaces
**Why:** 
- Component-based architecture (reusable code)
- Fast rendering with Virtual DOM
- Large community support
- Easy state management

**Where used:**
- All UI components (Dashboard, Craving Log, Settings)
- Page routing
- Form handling
- Real-time updates

#### Tailwind CSS
**What:** Utility-first CSS framework
**Why:**
- Fast styling with pre-built classes
- No need to write custom CSS
- Responsive design made easy
- Consistent design system

**Where used:**
- All styling (buttons, cards, forms)
- Dark mode implementation
- Responsive layouts
- Color themes

#### React Router
**What:** Library for navigation in React apps
**Why:**
- Single Page Application (SPA) navigation
- No page reload on route change
- Protected routes for authentication

**Where used:**
- Page navigation (Dashboard → Craving Log → Settings)
- Auth protection (redirect to login if not logged in)

### Backend Technologies

#### Node.js
**What:** JavaScript runtime for server-side code
**Why:**
- Same language (JavaScript) for frontend and backend
- Fast and scalable
- Large package ecosystem (npm)

**Where used:**
- Running Express server
- Handling API requests
- Database operations

#### Express.js
**What:** Web framework for Node.js
**Why:**
- Simple API creation
- Middleware support (authentication, validation)
- Easy routing

**Where used:**
- Creating REST APIs
- Handling HTTP requests (GET, POST, PATCH)
- Authentication middleware

### Database

#### MongoDB (Atlas)
**What:** NoSQL cloud database
**Why:**
- Flexible schema (no fixed structure)
- Stores data as JSON-like documents
- Easy to scale
- Cloud-hosted (no server setup needed)

**Where used:**
- Storing user data
- Saving cravings
- Chat history
- Progress tracking

### State Management

#### Context API
**What:** React's built-in state management
**Why:**
- No need for external libraries (like Redux)
- Share data across components without prop drilling
- Simple to implement

**Where used:**
- **AuthContext** - User login state, token storage
- **ThemeContext** - Dark/light mode state

---

## 2.1 NPM PACKAGES & DEPENDENCIES

### Backend Dependencies

#### 1. Express.js
**What:** Web framework for Node.js
**Why used:**
- Create REST APIs easily
- Handle HTTP requests (GET, POST, PATCH, DELETE)
- Middleware support for authentication and validation

**Where used:**
- Creating all API endpoints
- Routing (`/api/auth`, `/api/cravings`, etc.)
- Server setup

---

#### 2. Mongoose
**What:** MongoDB ODM (Object Data Modeling) library
**Why used:**
- Schema validation (ensure data structure)
- Easier database queries
- Built-in type checking
- Relationships between collections

**Where used:**
- Defining database models (User, Craving, Progress, ChatHistory)
- Database operations (find, create, update, delete)
- Data validation before saving

---

#### 3. Bcryptjs
**What:** Password hashing library
**Why used:**
- Encrypt passwords before storing in database
- Security - even if database is hacked, passwords are safe
- One-way encryption (cannot be reversed)

**Where used:**
- Hashing password during signup
- Comparing password during login
- 10 salt rounds for strong encryption

**Example:**
```javascript
// Signup
const hashedPassword = await bcrypt.hash(password, 10)

// Login
const isMatch = await bcrypt.compare(password, user.password_hash)
```

---

#### 4. Jsonwebtoken (JWT)
**What:** Library for creating and verifying JSON Web Tokens
**Why used:**
- Stateless authentication (no session storage needed)
- Secure token-based auth
- Token contains user ID (no database query needed)

**Where used:**
- Generating token after login
- Verifying token in middleware
- Protecting routes

**Example:**
```javascript
// Generate token
const token = jwt.sign({ userId: user._id }, JWT_SECRET, { expiresIn: '7d' })

// Verify token
const decoded = jwt.verify(token, JWT_SECRET)
```

---

#### 5. Multer
**What:** Middleware for handling file uploads
**Why used:**
- Handle multipart/form-data (file uploads)
- Save uploaded files to server
- Validate file type and size

**Where used:**
- Profile image upload
- Saving images to `uploads/` folder
- File validation (only images, max 5MB)

**Example:**
```javascript
const upload = multer({
  storage: multer.diskStorage({
    destination: 'uploads/',
    filename: (req, file, cb) => {
      cb(null, `profile-${userId}-${Date.now()}.png`)
    }
  }),
  limits: { fileSize: 5 * 1024 * 1024 } // 5MB
})
```

---

#### 6. CORS
**What:** Cross-Origin Resource Sharing middleware
**Why used:**
- Allow frontend (localhost:3000) to access backend (localhost:5000)
- Security - control which domains can access API
- Prevent unauthorized access

**Where used:**
- Server configuration
- Allowing specific origins

**Example:**
```javascript
app.use(cors({
  origin: 'http://localhost:3000',
  credentials: true
}))
```

---

#### 7. Dotenv
**What:** Load environment variables from .env file
**Why used:**
- Keep sensitive data (MongoDB URI, JWT secret) secure
- Different configs for development and production
- Never commit secrets to GitHub

**Where used:**
- Loading MongoDB connection string
- Loading JWT secret key
- Port configuration

**Example:**
```javascript
require('dotenv').config()
const MONGODB_URI = process.env.MONGODB_URI
```

---

#### 8. Nodemon (Dev Dependency)
**What:** Auto-restart server on file changes
**Why used:**
- Development convenience
- No need to manually restart server
- Faster development

**Where used:**
- Development mode only
- `npm run dev` script

---

### Frontend Dependencies

#### 1. React
**What:** JavaScript library for building UIs
**Why used:**
- Component-based architecture
- Virtual DOM for fast rendering
- Reusable components
- Large ecosystem

**Where used:**
- All UI components
- State management with hooks
- Event handling

---

#### 2. React-DOM
**What:** React package for DOM manipulation
**Why used:**
- Render React components to browser DOM
- Required for web applications

**Where used:**
- Rendering root component
- `ReactDOM.createRoot()`

---

#### 3. React Router DOM
**What:** Routing library for React
**Why used:**
- Single Page Application (SPA) navigation
- No page reload on route change
- Protected routes
- URL parameters

**Where used:**
- Page navigation (Dashboard, Settings, etc.)
- Route protection (redirect if not logged in)
- Browser history management

**Example:**
```javascript
<Routes>
  <Route path="/" element={<Onboarding />} />
  <Route path="/auth" element={<Auth />} />
  <Route path="/dashboard" element={<Dashboard />} />
</Routes>
```

---

#### 4. Axios
**What:** Promise-based HTTP client
**Why used:**
- Make API calls to backend
- Automatic JSON parsing
- Interceptors (add token to all requests)
- Better error handling than fetch

**Where used:**
- All API calls (login, get cravings, send message)
- Request interceptor (add JWT token)
- Response error handling

**Example:**
```javascript
// Interceptor - Add token to all requests
axios.interceptors.request.use((config) => {
  const token = localStorage.getItem('token')
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

// API call
const response = await axios.post('/api/auth/login', { email, password })
```

---

### Frontend Dev Dependencies

#### 1. Vite
**What:** Fast build tool and dev server
**Why used:**
- Lightning-fast hot reload
- Faster than Create React App
- Optimized production builds
- Modern tooling

**Where used:**
- Development server
- Production build
- Module bundling

---

#### 2. Tailwind CSS
**What:** Utility-first CSS framework
**Why used:**
- Fast styling with pre-built classes
- No custom CSS needed
- Responsive design made easy
- Dark mode support built-in

**Where used:**
- All component styling
- Dark mode implementation
- Responsive layouts

**Example:**
```javascript
<button className="bg-blue-500 hover:bg-blue-600 text-white px-4 py-2 rounded-lg dark:bg-blue-700">
  Click Me
</button>
```

---

#### 3. PostCSS & Autoprefixer
**What:** CSS processing tools
**Why used:**
- Process Tailwind CSS
- Add vendor prefixes automatically
- Browser compatibility

**Where used:**
- Build process
- CSS optimization

---

## 2.2 DEPENDENCY SUMMARY TABLE

| Package | Type | Purpose | Used In |
|---------|------|---------|---------|
| **Express** | Backend | Web framework | API creation |
| **Mongoose** | Backend | MongoDB ODM | Database operations |
| **Bcryptjs** | Backend | Password hashing | Authentication |
| **JWT** | Backend | Token authentication | Auth middleware |
| **Multer** | Backend | File upload | Profile images |
| **CORS** | Backend | Cross-origin requests | API security |
| **Dotenv** | Backend | Environment variables | Config management |
| **Nodemon** | Backend Dev | Auto-restart server | Development |
| **React** | Frontend | UI library | All components |
| **React Router** | Frontend | Navigation | Page routing |
| **Axios** | Frontend | HTTP client | API calls |
| **Vite** | Frontend Dev | Build tool | Dev server & build |
| **Tailwind** | Frontend Dev | CSS framework | Styling |

---

## 3. SYSTEM ARCHITECTURE

### Flow Diagram
```
User (Browser)
    ↓
Frontend (React)
    ↓ (API Calls via Axios)
Backend (Express.js)
    ↓ (Mongoose)
Database (MongoDB Atlas)
```

### Detailed Flow

#### 1. User Interaction
- User opens app in browser
- React renders UI components
- User performs action (login, log craving, send message)

#### 2. API Communication
- Frontend sends HTTP request to backend
- Example: `POST /api/auth/login` with email & password
- Axios handles the request

#### 3. Backend Processing
- Express receives request
- Middleware checks authentication (JWT token)
- Controller processes logic
- Database query executed

#### 4. Database Operation
- MongoDB stores/retrieves data
- Returns result to backend

#### 5. Response to Frontend
- Backend sends JSON response
- Frontend updates UI
- User sees result

### Example: Logging a Craving
```
1. User fills craving form → clicks "Log Craving"
2. Frontend: POST /api/cravings { intensity: 4, trigger: "stress" }
3. Backend: Validates data → Saves to MongoDB
4. Database: Creates new craving document
5. Backend: Returns success message
6. Frontend: Updates craving list → Shows success notification
```

---

## 4. DATABASE DESIGN

### Why MongoDB?
- **Flexible Schema:** Can add new fields without changing structure
- **JSON Format:** Easy to work with JavaScript
- **Scalable:** Handles large amounts of data
- **Cloud-Hosted:** MongoDB Atlas provides free hosting

### Collections (Tables)

#### 1. Users Collection
Stores user account information
```javascript
{
  _id: ObjectId,
  name: "John Doe",
  email: "john@example.com",
  password_hash: "encrypted_password",
  quit_date: "2024-01-01",
  cigarettes_per_day: 20,
  cost_per_pack: 10,
  profile_image: "/uploads/profile.png",
  theme: "dark",
  createdAt: Date,
  updatedAt: Date
}
```

#### 2. Cravings Collection
Stores craving logs
```javascript
{
  _id: ObjectId,
  user_id: ObjectId (reference to User),
  intensity: 4,
  trigger: "stress",
  notes: "Had a tough day at work",
  resisted: true,
  timestamp: Date
}
```

#### 3. Progress Collection
Stores calculated progress
```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  smoke_free_days: 14,
  cigarettes_avoided: 280,
  money_saved: 2800,
  last_updated: Date
}
```

#### 4. ChatHistory Collection
Stores chat messages
```javascript
{
  _id: ObjectId,
  user_id: ObjectId,
  sender: "user" or "bot",
  message: "I'm having a craving",
  timestamp: Date
}
```

---

## 5. FEATURE IMPLEMENTATION

### A. BreathBot AI Chatbot

#### How It Works
1. **User sends message** → "I'm having a craving"
2. **Intent Detection** → Analyzes message using regex patterns
3. **Knowledge Base Lookup** → Finds matching responses
4. **Response Selection** → Picks random response from category
5. **Personalization** → Adds user's name, smoke-free days
6. **Send Response** → Bot replies with helpful message

#### Knowledge Base Structure
```javascript
const knowledgeBase = {
  cravings: [
    "Take 5 deep breaths...",
    "Drink a glass of water...",
    "Go for a short walk..."
  ],
  stress: [
    "Try meditation...",
    "Listen to calming music..."
  ],
  motivation: [
    "You're doing great!",
    "Every day counts..."
  ]
}
```

#### Intent Detection
```javascript
if (message.includes("craving") || message.includes("urge")) {
  category = "cravings"
} else if (message.includes("stress") || message.includes("anxiety")) {
  category = "stress"
}
```

#### Why This Approach?
- **Fast:** No external API calls
- **Reliable:** Works offline
- **Customizable:** Easy to add new responses
- **Cost-effective:** No API fees

### B. Dark/Light Mode System

#### How Toggle Works
1. User clicks theme toggle button
2. ThemeContext updates state
3. CSS classes change (`dark` class added/removed)
4. Theme saved to localStorage (guest) or database (logged-in user)

#### Guest vs Logged-in User Logic

**Guest User (Not Logged In):**
```javascript
// Theme stored in localStorage as "guestTheme"
localStorage.setItem('guestTheme', 'dark')
```

**Logged-in User:**
```javascript
// Theme stored in user profile in MongoDB
user.theme = 'dark'
// Also saved in localStorage for quick access
```

#### On Login - Theme Sync
```javascript
// Check if guest had a theme preference
const guestTheme = localStorage.getItem('guestTheme')

if (guestTheme) {
  // Apply guest theme to user account
  user.theme = guestTheme
  // Save to database
  updateProfile({ theme: guestTheme })
  // Clear guest theme
  localStorage.removeItem('guestTheme')
}
```

#### Why This Approach?
- **User-specific:** Each user has their own theme
- **No leakage:** One user's theme doesn't affect others
- **Persistent:** Theme saved across sessions
- **Seamless:** Guest theme transfers on login

### C. Dashboard Data

#### How Stats Are Calculated

**Smoke-Free Days:**
```javascript
const quitDate = new Date(user.quit_date)
const today = new Date()
const daysDiff = Math.floor((today - quitDate) / (1000 * 60 * 60 * 24))
const smokeFree = Math.max(0, daysDiff)
```

**Cigarettes Avoided:**
```javascript
const cigarettesAvoided = smokeFree * user.cigarettes_per_day
// Example: 14 days × 20 cigarettes = 280 cigarettes
```

**Money Saved:**
```javascript
const moneySaved = cigarettesAvoided * user.cost_per_pack
// Example: 280 cigarettes × ₹10 = ₹2,800
```

#### Real-time Updates
- Dashboard fetches data on page load
- API endpoint: `GET /api/dashboard`
- Backend calculates fresh stats
- Frontend displays updated numbers

### D. Craving Log

#### Data Storage
Each craving stored with:
- Intensity (1-5 scale)
- Trigger (what caused it)
- Notes (optional)
- Timestamp (when it happened)
- Resisted (yes/no)

#### Filters Implementation
```javascript
// Frontend sends filter parameters
GET /api/cravings?minStrength=3&maxStrength=5&trigger=stress

// Backend filters MongoDB query
Craving.find({
  user_id: userId,
  intensity: { $gte: 3, $lte: 5 },
  trigger: { $regex: 'stress', $options: 'i' }
})
```

#### Strength Calculation
- User moves slider (1-5)
- Value clamped between 1-5
- Displayed as "4/5" with visual dots
- Stored in database as integer

---

## 6. CHALLENGES FACED

### 1. Dark Mode Text Visibility
**Problem:** Text not visible in dark mode (white text on white background)
**Cause:** Hardcoded color classes like `text-black`, `bg-white`

### 2. Theme Leakage Between Users
**Problem:** One user's dark mode affecting all users
**Cause:** Global localStorage without user isolation

### 3. Authentication Persistence
**Problem:** User logged out on page refresh
**Cause:** Pages checking auth before Context loaded from localStorage

### 4. Craving Filter Not Working
**Problem:** Filter button did nothing
**Cause:** No backend support for query parameters

### 5. Chatbot Repetitive Responses
**Problem:** Same response every time
**Cause:** Simple if-else logic with single response per category

### 6. Cost Calculation Confusion
**Problem:** Users confused about "cost per pack"
**Cause:** Needed to divide by 20 to get per-cigarette cost

---

## 7. SOLUTIONS IMPLEMENTED

### 1. Dark Mode Fix
**Solution:**
- Added conditional classes: `text-gray-900 dark:text-gray-100`
- Used Tailwind's `dark:` prefix
- Applied to all text, backgrounds, borders

### 2. Theme System Fix
**Solution:**
- Created user-specific theme storage
- Guest theme in `guestTheme` localStorage
- Logged-in user theme in database
- Theme sync on login
- Clear theme on logout

### 3. Authentication Fix
**Solution:**
- Added `loading` state in AuthContext
- Pages wait for Context to load
- Check: `if (loading) return <Loading />`
- Then check: `if (!user) navigate('/auth')`

### 4. Filter Implementation
**Solution:**
- Backend accepts query parameters
- MongoDB query with `$gte`, `$lte`, `$regex`
- Frontend sends filters via URL params

### 5. Chatbot Improvement
**Solution:**
- Created knowledge base with multiple responses per category
- Random selection: `responses[Math.floor(Math.random() * responses.length)]`
- Added context tracking to avoid repetition
- Personalized with user data

### 6. Cost Per Piece
**Solution:**
- Changed label from "Cost per pack" to "Cost per piece"
- Direct multiplication: `cigarettes × cost_per_piece`
- No division needed
- More intuitive for users

---

## 8. ADVANCED CONCEPTS USED

### 1. Component Architecture
- **Reusable Components:** Same component used in multiple places
- **Props:** Pass data from parent to child
- **Composition:** Combine small components to build pages

Example:
```javascript
// Reusable StatsCard component
<StatsCard title="Smoke-Free Days" value={14} icon="calendar" />
```

### 2. API Integration
- **Axios:** HTTP client for API calls
- **Interceptors:** Automatically add JWT token to requests
- **Error Handling:** Catch and display errors

### 3. State Management
- **Local State:** `useState` for component-specific data
- **Global State:** Context API for app-wide data
- **Derived State:** Calculate values from existing state

### 4. Dynamic UI Rendering
- **Conditional Rendering:** Show/hide based on state
- **List Rendering:** `.map()` to render arrays
- **Loading States:** Show spinner while fetching data

Example:
```javascript
{loading ? <Spinner /> : <CravingList cravings={cravings} />}
```

### 5. Protected Routes
- Check if user is logged in
- Redirect to login if not authenticated
- Middleware on backend for API protection

### 6. File Upload
- **Multer:** Handle multipart form data
- **Image Storage:** Save to `uploads/` folder
- **URL Generation:** Return image URL to frontend

---

## 9. VIVA QUESTIONS & ANSWERS

### Basic Questions

#### Q1: What is React?
**Answer:** React is a JavaScript library for building user interfaces. It uses components (reusable pieces of UI) and Virtual DOM for fast rendering.

**Why I used it:** Easy to build complex UIs, reusable components, large community support.

---

#### Q2: What is MongoDB?
**Answer:** MongoDB is a NoSQL database that stores data in JSON-like documents instead of tables.

**Why I used it:** Flexible schema (can add fields easily), works well with JavaScript, cloud-hosted on Atlas.

---

#### Q3: What is the difference between SQL and NoSQL?
**Answer:**
- **SQL:** Fixed schema, tables with rows/columns, relationships (MySQL, PostgreSQL)
- **NoSQL:** Flexible schema, documents/key-value, no fixed structure (MongoDB)

**Why NoSQL for PRAN:** User data structure can change, easier to scale, faster development.

---

#### Q4: What is REST API?
**Answer:** REST API is a way for frontend and backend to communicate using HTTP methods (GET, POST, PATCH, DELETE).

**Example:** `GET /api/cravings` - Get all cravings, `POST /api/cravings` - Create new craving

---

#### Q5: What is JWT?
**Answer:** JWT (JSON Web Token) is a secure way to authenticate users. After login, server sends a token that frontend includes in all requests.

**Why I used it:** Stateless (no session storage needed), secure, works well with REST APIs.

---

#### Q6: What is state management?
**Answer:** State management is how we store and share data across components in React.

**In PRAN:** Used Context API for user authentication (AuthContext) and theme (ThemeContext).

---

#### Q7: What is Node.js?
**Answer:** Node.js is a JavaScript runtime that lets us run JavaScript on the server (not just in browser).

**Why I used it:** Same language for frontend and backend, fast, large package ecosystem (npm).

---

#### Q8: What is Express.js?
**Answer:** Express is a web framework for Node.js that makes it easy to create APIs and handle HTTP requests.

**Why I used it:** Simple routing, middleware support, widely used.

---

#### Q9: What is Tailwind CSS?
**Answer:** Tailwind is a utility-first CSS framework with pre-built classes like `bg-blue-500`, `text-white`.

**Why I used it:** Fast styling, no custom CSS needed, responsive design made easy.

---

#### Q10: How does the chatbot work?
**Answer:** 
1. User sends message
2. Backend analyzes message using regex patterns (intent detection)
3. Matches to category (cravings, stress, motivation)
4. Picks random response from knowledge base
5. Personalizes with user data
6. Sends response back

**Why this approach:** Fast, no external API needed, customizable, free.

---

### Technical Questions

#### Q11: How does dark mode work?
**Answer:**
1. User clicks toggle
2. ThemeContext updates state
3. `dark` class added to `<html>` element
4. Tailwind applies dark mode styles
5. Theme saved to localStorage (guest) or database (logged-in)

---

#### Q12: How is authentication handled?
**Answer:**
1. User logs in with email/password
2. Backend verifies credentials
3. If valid, generates JWT token
4. Frontend stores token in localStorage
5. All API requests include token in header
6. Backend middleware verifies token

---

#### Q13: How are dashboard stats calculated?
**Answer:**
- **Smoke-free days:** Current date - Quit date
- **Cigarettes avoided:** Days × Cigarettes per day
- **Money saved:** Cigarettes avoided × Cost per piece

Calculated in real-time on backend, sent to frontend.

---

#### Q14: What is Context API?
**Answer:** Context API is React's built-in way to share data across components without passing props manually.

**In PRAN:**
- **AuthContext:** Stores user login state, token
- **ThemeContext:** Stores dark/light mode preference

---

#### Q15: How do you handle errors?
**Answer:**
- **Frontend:** Try-catch blocks, display error messages
- **Backend:** Error handling middleware, return proper status codes
- **Validation:** Check data before saving to database

Example:
```javascript
try {
  const response = await api.login(email, password)
} catch (error) {
  alert(error.message)
}
```

---

### Advanced Questions

#### Q16: What is middleware in Express?
**Answer:** Middleware is a function that runs between receiving a request and sending a response.

**Example:** Authentication middleware checks if user is logged in before allowing access to protected routes.

---

#### Q17: What is Virtual DOM?
**Answer:** Virtual DOM is a lightweight copy of the real DOM. React updates Virtual DOM first, compares with real DOM, and only updates what changed.

**Benefit:** Faster rendering, better performance.

---

#### Q18: How do you prevent unauthorized access?
**Answer:**
- **Frontend:** Protected routes redirect to login if not authenticated
- **Backend:** Middleware checks JWT token on every request
- **Database:** User ID from token ensures users only access their own data

---

#### Q19: What is Mongoose?
**Answer:** Mongoose is an ODM (Object Data Modeling) library for MongoDB. It provides schema validation and easier database operations.

**Why I used it:** Type checking, validation, cleaner code.

---

#### Q20: How do you handle file uploads?
**Answer:**
1. User selects image
2. Frontend sends as FormData
3. Backend uses Multer middleware
4. File saved to `uploads/` folder
5. File path stored in database
6. Frontend displays image using URL

---

### Dependency Questions

#### Q21: What is Axios and why use it over fetch?
**Answer:** Axios is a promise-based HTTP client for making API calls.

**Why over fetch:**
- Automatic JSON parsing (no need for `.json()`)
- Interceptors (add token to all requests automatically)
- Better error handling
- Request/response transformation

**Example:**
```javascript
// Axios
const response = await axios.get('/api/cravings')
console.log(response.data) // Already parsed

// Fetch
const response = await fetch('/api/cravings')
const data = await response.json() // Manual parsing
```

---

#### Q22: What is Multer and why is it needed?
**Answer:** Multer is a middleware for handling file uploads in Express.

**Why needed:**
- Express cannot handle multipart/form-data by default
- Saves files to server
- Validates file type and size
- Generates unique filenames

**In PRAN:** Used for profile image upload.

---

#### Q23: What is Bcrypt and why hash passwords?
**Answer:** Bcrypt is a library for hashing (encrypting) passwords.

**Why hash:**
- Security - if database is hacked, passwords are still safe
- One-way encryption (cannot be reversed)
- Even same password gives different hash (salt)

**Example:**
```javascript
// Original: "password123"
// Hashed: "$2a$10$N9qo8uLOickgx2ZMRZoMyeIjZAgcfl7p92ldGxad68LJZdL17lhWy"
```

---

#### Q24: What is JWT and how does it work?
**Answer:** JWT (JSON Web Token) is a secure way to authenticate users.

**How it works:**
1. User logs in with email/password
2. Server verifies and creates JWT token
3. Token contains user ID (encoded, not encrypted)
4. Frontend stores token in localStorage
5. Every API request includes token in header
6. Backend verifies token and extracts user ID

**Why JWT:**
- Stateless (no session storage on server)
- Scalable (works across multiple servers)
- Secure (signed with secret key)

---

#### Q25: What is CORS and why is it needed?
**Answer:** CORS (Cross-Origin Resource Sharing) allows frontend and backend on different ports to communicate.

**Problem without CORS:**
- Frontend: `http://localhost:3000`
- Backend: `http://localhost:5000`
- Browser blocks requests (security)

**Solution:**
```javascript
app.use(cors({
  origin: 'http://localhost:3000'
}))
```

---

#### Q26: What is Mongoose and why use it?
**Answer:** Mongoose is an ODM (Object Data Modeling) library for MongoDB.

**Benefits:**
- Schema validation (ensure data structure)
- Type checking
- Built-in methods (find, create, update)
- Relationships between collections
- Cleaner code

**Without Mongoose:**
```javascript
db.collection('users').find({ email: 'test@test.com' })
```

**With Mongoose:**
```javascript
User.findOne({ email: 'test@test.com' })
```

---

#### Q27: What is Nodemon?
**Answer:** Nodemon automatically restarts Node.js server when files change.

**Why use it:**
- Development convenience
- No manual restart needed
- Faster development

**Usage:**
```bash
# Without nodemon
node server.js
# Need to restart manually after every change

# With nodemon
nodemon server.js
# Auto-restarts on file save
```

---

#### Q28: What is Vite and why use it over Create React App?
**Answer:** Vite is a modern build tool for React applications.

**Why over CRA:**
- **Faster:** Hot reload in milliseconds
- **Lighter:** Smaller bundle size
- **Modern:** Uses ES modules
- **Better DX:** Faster development experience

**Speed comparison:**
- CRA: 3-5 seconds to start
- Vite: < 1 second to start

---

#### Q29: What is Tailwind CSS?
**Answer:** Tailwind is a utility-first CSS framework with pre-built classes.

**Why use it:**
- Fast styling (no custom CSS)
- Consistent design
- Responsive design made easy
- Dark mode support built-in

**Example:**
```html
<!-- Traditional CSS -->
<button class="my-button">Click</button>
<style>
  .my-button {
    background: blue;
    color: white;
    padding: 8px 16px;
    border-radius: 8px;
  }
</style>

<!-- Tailwind -->
<button class="bg-blue-500 text-white px-4 py-2 rounded-lg">
  Click
</button>
```

---

#### Q30: What is dotenv?
**Answer:** Dotenv loads environment variables from `.env` file.

**Why use it:**
- Keep secrets secure (MongoDB URI, JWT secret)
- Different configs for dev/production
- Never commit secrets to GitHub

**Example `.env`:**
```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/
JWT_SECRET=my_super_secret_key_12345
PORT=5000
```

**Usage:**
```javascript
require('dotenv').config()
const dbUri = process.env.MONGODB_URI
```

---

## 10. CONCLUSION

### What I Learned

#### Technical Skills
- Building full-stack applications with MERN stack
- REST API design and implementation
- Database schema design
- State management with Context API
- Authentication with JWT
- File upload handling
- Dark mode implementation

#### Problem-Solving
- Debugging UI issues (dark mode visibility)
- Fixing authentication persistence
- Implementing complex filters
- Optimizing chatbot responses

#### Best Practices
- Component reusability
- Code organization
- Error handling
- Security (password hashing, JWT)
- User experience (loading states, error messages)

### Future Improvements

#### Features
- **Mobile App:** React Native version
- **Advanced AI:** Integrate GPT API for smarter responses
- **Social Features:** Support groups, forums
- **Gamification:** Points, badges, leaderboards
- **Health Tracking:** Integration with fitness devices
- **Notifications:** Push notifications for motivation
- **Multi-language:** Hindi, Spanish, French support

#### Technical
- **Testing:** Unit tests, integration tests
- **Performance:** Code splitting, lazy loading
- **PWA:** Offline support
- **Analytics:** Track user behavior
- **Email:** Verification, password reset
- **Payment:** Premium features

#### UI/UX
- **Animations:** Smooth transitions
- **Accessibility:** Screen reader support
- **Onboarding:** Interactive tutorial
- **Customization:** Themes, avatars

---

## QUICK REVISION CHECKLIST

### Must Remember
- [ ] PRAN = AI-powered smoking cessation app
- [ ] Tech Stack: React, Node.js, Express, MongoDB
- [ ] Main Features: Dashboard, Craving Log, BreathBot, Dark Mode
- [ ] Database: 4 collections (Users, Cravings, Progress, ChatHistory)
- [ ] Chatbot: Knowledge-based with intent detection
- [ ] Theme: User-specific, syncs on login
- [ ] Auth: JWT-based, token in localStorage

### Key Points for Viva
1. **Why React?** Component-based, Virtual DOM, reusable
2. **Why MongoDB?** Flexible schema, JSON format, scalable
3. **How chatbot works?** Intent detection → Knowledge base → Response
4. **How dark mode works?** Toggle → Context → CSS classes → Save
5. **How auth works?** Login → JWT token → Store → Include in requests

### Common Questions
- What is REST API?
- Difference between SQL and NoSQL?
- What is JWT?
- What is Context API?
- How do you handle errors?

---

**Good Luck! 🎯**

*Remember: Speak confidently, explain with examples, and relate everything back to your project.*