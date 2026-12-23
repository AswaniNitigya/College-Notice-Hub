# 📚 College Notice Hub (CNH) — The Complete Learning Guide

> **Who is this for?** You! A curious learner who knows the basics of computers (files, folders, browsers, typing) and wants to understand how a real web application is built from scratch. No prior coding experience with these tools is assumed — everything is explained step by step.

---

## 🌟 Chapter 1: What Is This Project?

### The Problem It Solves

Imagine you're a college student at MMMUT (Madan Mohan Malaviya University of Technology). Every day, your college posts important notices — exam schedules, placement drives, event announcements. But where do these notices go?

- Some land in a **WhatsApp group** with 500 people (buried under memes and "good morning" messages)
- Some are stuck as **PDF files** on the college website (in Hindi, hard to find)
- Some are on a **physical notice board** (who walks there anymore?)

**College Notice Hub (CNH)** fixes all of this. It's a **web application** (a website that works like an app) that:

1. **Collects** all notices in one place
2. **Translates** Hindi notices to English automatically
3. **Shows you only the notices meant for YOU** (based on your branch, year, section)
4. **Sends you notifications** when something important is posted
5. **Lets admins scrape** the college website automatically to find new notices

### Think of it Like...

Imagine Instagram, but instead of photos and reels, it shows you college notices. And instead of showing everything to everyone, it's smart enough to show CSE 2027 students only the notices that matter to them.

---

## 🧱 Chapter 2: What Is a "Full-Stack" Application?

Before we dive into the code, let's understand the **architecture** (the structure/design) of this app.

### The Restaurant Analogy 🍽️

Think of a restaurant:

| Restaurant Part | Web App Equivalent | In CNH |
|---|---|---|
| **The dining area** (what customers see — menus, tables, plates) | **Frontend** — the part users see and click on | React app (the website UI) |
| **The kitchen** (where food is prepared, recipes are followed) | **Backend** — the server that processes requests | Express.js server |
| **The pantry/fridge** (where ingredients are stored) | **Database** — where all data is saved | Supabase (PostgreSQL) |
| **The waiter** (carries orders back and forth) | **API** — the communication system between frontend and backend | REST API endpoints |

### The Three Main Pieces

```
┌──────────────────┐         ┌──────────────────┐         ┌──────────────────┐
│                  │  HTTP   │                  │  SQL    │                  │
│    FRONTEND      │ ◄─────► │    BACKEND       │ ◄─────► │    DATABASE      │
│   (React App)    │ Requests│  (Express Server)│ Queries │   (Supabase)     │
│                  │         │                  │         │                  │
│  Runs in YOUR    │         │  Runs on a       │         │  Stores all the  │
│  web browser     │         │  remote server   │         │  data forever    │
│                  │         │                  │         │                  │
└──────────────────┘         └──────────────────┘         └──────────────────┘
     You see this               You don't see this          You never see this
```

**Frontend** = What you SEE (buttons, colors, text, forms)
**Backend** = The BRAIN (handles logic, security, data processing)
**Database** = The MEMORY (remembers everything — users, notices, etc.)

---

## 🛠️ Chapter 3: The Tech Stack (Tools Used)

A "tech stack" is like a toolbox — it's the collection of programming languages, frameworks, and services used to build the app. Here's everything CNH uses:

### Frontend (What the User Sees)

| Tool | What It Is | Why We Use It | Real-World Analogy |
|---|---|---|---|
| **React 19** | A JavaScript library for building user interfaces | Makes it easy to build interactive, fast web pages | Like LEGO blocks — you build small pieces (components) and snap them together |
| **Vite 8** | A build tool that runs the development server | Makes development super fast (instant page refreshes) | Like a speed oven — cooks your code fast |
| **Tailwind CSS 3** | A CSS framework for styling | Write styles directly in your HTML using short class names | Like a pre-made paint palette — instead of mixing colors, you pick from ready options |
| **React Router v7** | Handles page navigation | Lets users move between pages without reloading | Like an elevator — takes you to different floors (pages) of the building |
| **Zustand** | State management library | Keeps track of shared data across the app (like "who is logged in?") | Like a shared whiteboard that every room in the building can see |
| **Axios** | HTTP client for making API calls | Sends requests from frontend to backend | Like a postal service — delivers and fetches packages (data) |
| **Lucide React** | Icon library | Provides beautiful icons (search, bell, user, etc.) | Like stickers you paste onto your UI |
| **Radix UI** | Accessible UI component primitives | Provides dropdown menus, dialogs, tabs, etc. | Like pre-built furniture — ready to use, well-designed |

### Backend (The Brain)

| Tool | What It Is | Why We Use It | Real-World Analogy |
|---|---|---|---|
| **Node.js** | JavaScript runtime for servers | Lets us write server code in JavaScript (same language as frontend!) | Like a kitchen that speaks the same language as the dining area |
| **Express.js 5** | Web framework for Node.js | Makes it easy to create API endpoints (URLs that do things) | Like a recipe book for the kitchen — organized instructions |
| **JWT (jsonwebtoken)** | Authentication tokens | Proves "this person is logged in" without checking the database every time | Like a wristband at a concert — shows you're allowed in |
| **bcryptjs** | Password hashing library | Scrambles passwords so even if the database leaks, nobody can read them | Like a paper shredder — once shredded, you can't reassemble the original |
| **Multer** | File upload handler | Handles image and PDF uploads from users | Like a mailroom — accepts packages and puts them in the right place |
| **Tesseract.js** | OCR (Optical Character Recognition) engine | Reads text from images — like a computer learning to read | Like a person who can look at a photo of text and type it out |
| **pdf-parse** | PDF text extractor | Pulls text out of PDF files | Like a scanner that reads documents |
| **pdfjs-dist + canvas** | PDF page renderer | Converts PDF pages to images (for OCR when text extraction fails) | Like a photocopier that turns PDFs into pictures |
| **Cheerio** | HTML parser (for web scraping) | Reads and navigates HTML from websites | Like a robot that reads web pages and picks out specific information |
| **google-translate-api-x** | Translation service | Translates Hindi text to English | Like Google Translate, but inside our app |
| **web-push** | Push notification sender | Sends browser notifications to users | Like a bell that rings on someone's phone |
| **CORS** | Cross-Origin Resource Sharing | Allows the frontend (on Vercel) to talk to the backend (on Render) | Like a security guard who checks if a visitor is allowed |

### Database & Infrastructure

| Tool | What It Is | Why We Use It |
|---|---|---|
| **Supabase** | Cloud database platform (uses PostgreSQL under the hood) | Free, powerful, gives us a real database without managing servers |
| **Vercel** | Frontend hosting platform | Deploys the React app for free, super fast |
| **Render** | Backend hosting platform | Runs the Express.js server for free |

---

## 📁 Chapter 4: Project File Structure (The Map)

Here's every file and folder, explained:

```
webscap2/                          ← The main project folder (root)
│
├── README.md                      ← Project overview (like a cover page)
├── deployment.md                  ← Step-by-step guide to deploy the app online
├── learn.md                       ← THIS file you're reading right now!
│
├── backend/                       ← ALL server-side code lives here
│   ├── server.js                  ← 🚀 THE STARTING POINT of the backend
│   ├── package.json               ← Lists all backend dependencies (tools it needs)
│   ├── seed_cnh.js                ← Script to add sample data to the database
│   ├── .env                       ← Secret keys (NEVER share this!)
│   ├── .vapid.json                ← Push notification encryption keys
│   │
│   ├── controllers/               ← Business logic (the "what to do" files)
│   │   ├── auth.controller.js     ← Login, register, change password logic
│   │   ├── notice.controller.js   ← Create, read, update, delete notices
│   │   ├── admin.controller.js    ← Admin dashboard, scraper, user management
│   │   ├── ocr.controller.js      ← Image/PDF → text extraction
│   │   └── push.controller.js     ← Push notifications & in-app notifications
│   │
│   ├── middleware/                 ← Security checkpoints
│   │   └── auth.middleware.js     ← Checks if user is logged in & has permission
│   │
│   ├── models/                    ← Database configuration
│   │   ├── supabase.js            ← Connects to the Supabase database
│   │   ├── schema.sql             ← Database table structure (the blueprint)
│   │   └── notifications_schema.sql ← Tables for notification system
│   │
│   ├── routes/                    ← URL definitions ("which URL does what")
│   │   ├── auth.routes.js         ← /api/auth/* routes
│   │   ├── notice.routes.js       ← /api/notices/* routes
│   │   ├── admin.routes.js        ← /api/admin/* routes
│   │   └── push.routes.js         ← /api/push/* routes
│   │
│   ├── services/                  ← Specialized worker modules
│   │   ├── scraper.service.js     ← Web scraper (visits MMMUT website)
│   │   ├── ocr.service.js         ← Image OCR using Tesseract
│   │   ├── pdf-ocr.service.js     ← PDF to image to OCR pipeline
│   │   └── translator.service.js  ← Hindi → English translation
│   │
│   ├── uploads/                   ← Uploaded files are saved here temporarily
│   ├── eng.traineddata            ← Tesseract language model (English)
│   └── hin.traineddata            ← Tesseract language model (Hindi)
│
├── frontend/                      ← ALL user-facing code lives here
│   ├── index.html                 ← The single HTML file (entry point for React)
│   ├── package.json               ← Lists all frontend dependencies
│   ├── vite.config.js             ← Vite build configuration
│   ├── tailwind.config.js         ← Tailwind CSS customization
│   ├── postcss.config.js          ← PostCSS config (needed by Tailwind)
│   ├── vercel.json                ← Vercel deployment settings (SPA routing fix)
│   ├── .env                       ← Frontend environment variables
│   │
│   ├── public/                    ← Static files (served as-is)
│   │   ├── favicon.svg            ← The little icon in the browser tab
│   │   ├── icons.svg              ← Additional icons
│   │   └── sw.js                  ← Service Worker (handles push notifications)
│   │
│   └── src/                       ← THE ACTUAL REACT CODE
│       ├── main.jsx               ← React entry point (mounts App to the page)
│       ├── App.jsx                ← 🎯 THE MAIN APP (routing, layout, auth guard)
│       ├── index.css              ← Global styles, CSS variables, theme system
│       │
│       ├── components/            ← Reusable building blocks
│       │   ├── NoticeCard.jsx     ← A single notice card (used on Dashboard)
│       │   └── layout/
│       │       ├── Sidebar.jsx    ← The left navigation menu (desktop)
│       │       └── TopBar.jsx     ← The top bar (search, theme toggle, notifications)
│       │
│       ├── pages/                 ← Full pages (one per URL/route)
│       │   ├── Dashboard.jsx      ← Home page — shows notice feed with filters
│       │   ├── Login.jsx          ← Login form
│       │   ├── Register.jsx       ← Multi-step registration form
│       │   ├── NoticeDetail.jsx   ← Single notice full view
│       │   ├── PostNotice.jsx     ← Form to create/edit a notice
│       │   ├── OCRUpload.jsx      ← Upload image → OCR → translate → post
│       │   ├── AdminPanel.jsx     ← Admin dashboard (stats, scraper, approvals)
│       │   ├── Search.jsx         ← Search notices by text
│       │   └── Profile.jsx        ← User profile & change password
│       │
│       ├── store/                 ← Global state management (Zustand)
│       │   ├── authStore.js       ← Manages login/logout/user data
│       │   ├── themeStore.js      ← Manages dark/light mode
│       │   └── notificationStore.js ← Manages notification bell & push setup
│       │
│       └── lib/                   ← Utility functions
│           ├── api.js             ← Axios instance (configured with auth token)
│           └── utils.js           ← Helper functions (date formatting, etc.)
```

---

## 🧠 Chapter 5: Core Concepts You MUST Know

### 5.1 What is an API?

**API** stands for **Application Programming Interface**. Think of it as a **menu at a restaurant**:

- You (the frontend) look at the menu (API documentation)
- You tell the waiter (HTTP request) what you want
- The kitchen (backend) prepares it
- The waiter brings it back (HTTP response)

In CNH, the API looks like this:

| What You Want | HTTP Method | URL (Endpoint) | Who Can Use It |
|---|---|---|---|
| Login | `POST` | `/api/auth/login` | Anyone |
| Register | `POST` | `/api/auth/register` | Anyone |
| Get my profile | `GET` | `/api/auth/me` | Logged-in users |
| Get notice feed | `GET` | `/api/notices/feed` | Logged-in users |
| Get one notice | `GET` | `/api/notices/:id` | Logged-in users |
| Search notices | `GET` | `/api/notices/search` | Logged-in users |
| Post a notice | `POST` | `/api/notices/manual` | Faculty, CR, Admin |
| Upload for OCR | `POST` | `/api/notices/ocr-upload` | Faculty, Admin |
| Edit a notice | `PUT` | `/api/notices/:id` | Owner or Admin |
| Delete a notice | `DELETE` | `/api/notices/:id` | Faculty, Admin |
| Run scraper | `POST` | `/api/admin/trigger-scraper` | Admin only |
| Get stats | `GET` | `/api/admin/stats` | Admin, Faculty |
| Get pending users | `GET` | `/api/admin/users/pending` | Admin only |
| Approve a user | `POST` | `/api/admin/users/:id/approve` | Admin only |
| Reject a user | `POST` | `/api/admin/users/:id/reject` | Admin only |
| Get notifications | `GET` | `/api/push/notifications` | Logged-in users |
| Subscribe to push | `POST` | `/api/push/subscribe` | Logged-in users |

**HTTP Methods** explained simply:
- **GET** = "Give me data" (like reading a book)
- **POST** = "Here's new data, save it" (like writing a letter)
- **PUT** = "Update this existing data" (like editing a document)
- **DELETE** = "Remove this data" (like throwing away a paper)

### 5.2 What is Authentication? (Logging In)

Authentication is **proving who you are**. Here's how it works in CNH:

```
Step 1: You send your email + password to /api/auth/login
Step 2: Backend checks the password (using bcrypt to compare hashes)
Step 3: If correct, backend creates a JWT token (a long encoded string)
Step 4: Frontend stores this token in localStorage (browser memory)
Step 5: Every future request includes this token in the header
Step 6: Backend verifies the token to know who you are
```

**What is a JWT?** It's like a **movie ticket** — it has your name, seat number, and movie title encoded into it. The theater (backend) can verify it's real without calling the box office every time. JWTs expire after 30 days in CNH.

**What is password hashing?** When you type "mypassword123", the app converts it into something like `$2b$12$LJ3m5...` — a completely unreadable scramble. Even if hackers steal the database, they can't figure out your actual password. The magic is that the same password always produces the same hash, so we can verify without storing the original.

### 5.3 Role-Based Access Control (RBAC)

Not everyone can do everything. CNH has **4 roles**:

```
┌──────────────────────────────────────────────────────┐
│                    SUPER ADMIN                        │
│  Can do EVERYTHING: manage users, run scraper,        │
│  post notices, approve/reject registrations           │
├──────────────────────────────────────────────────────┤
│                      FACULTY                          │
│  Can: post notices, use OCR, see stats                │
│  Cannot: manage users, run scraper                    │
├──────────────────────────────────────────────────────┤
│                CLASS REPRESENTATIVE (CR)              │
│  Can: post notices (ONLY to their own class)          │
│  Cannot: OCR upload, admin panel, manage users        │
├──────────────────────────────────────────────────────┤
│                      STUDENT                          │
│  Can: view notices, search, see profile               │
│  Cannot: post notices, admin panel, nothing else      │
└──────────────────────────────────────────────────────┘
```

**Important:** Students register instantly. Faculty and CRs go into "pending_approval" status and must wait for the Super Admin to approve them. This prevents random people from claiming to be faculty!

### 5.4 Smart Targeting (How Notices Find the Right Students)

When a Faculty or Admin posts a notice, they can choose WHO should see it:

```json
// Target everyone
{ "global": true }

// Target only CSE 2027 students
{ "branch": "CSE", "year": "2027" }

// Target CSE 2027 Section A students
{ "branch": "CSE", "year": "2027", "section": "A" }
```

When a student opens their Dashboard, the backend **filters** notices: it compares the notice's `target_criteria` to the student's profile (branch, year, section) and only shows matching ones. CR notices are automatically locked to their own class.

---

## ⚙️ Chapter 6: How Major Features Work (Deep Dive)

### 6.1 The Web Scraper 🕷️

The scraper is like a **robot that visits the MMMUT website** and collects new notices:

```
Step 1: Admin clicks "Run Scraper" in the Admin Panel
Step 2: Backend sends HTTP request to https://www.mmmut.ac.in/AllRecord
Step 3: Cheerio (HTML parser) finds all PDF download links on the page
Step 4: For each PDF link:
   a. Generate a SHA-256 hash of the URL (a unique fingerprint)
   b. Check the scraped_logs table — has this PDF been processed before?
   c. If YES → skip it (deduplication!)
   d. If NO → download the PDF
Step 5: Extract text from the PDF using pdf-parse
   a. If the text looks garbled (common with scanned Hindi PDFs) → fall back to OCR
   b. OCR renders each PDF page as an image, then Tesseract reads the text
Step 6: If the text contains Hindi characters (Unicode range \u0900-\u097F):
   a. Translate it to English using Google Translate API
Step 7: Save the notice to the database with source='scraper'
Step 8: Log the URL hash in scraped_logs so we never re-process it
```

### 6.2 OCR Upload (Image/PDF → Text → Notice) 📸

OCR stands for **Optical Character Recognition** — teaching a computer to "read" text in images.

```
Step 1: Faculty uploads an image or PDF via the OCR Upload page
Step 2: Multer (middleware) saves the file to backend/uploads/
Step 3: If PDF → pdf-parse extracts text directly
        If Image → Tesseract.js runs OCR (supports Hindi + English)
Step 4: If no usable text extracted → return error to user
Step 5: The extracted text (likely Hindi) is sent to Google Translate
Step 6: Both Hindi and English versions are returned to the frontend
Step 7: Faculty can review, edit, add a title, pick category/target
Step 8: Faculty clicks "Post Notice" → standard notice creation
```

### 6.3 Push Notifications 🔔

Push notifications are those pop-ups you get on your phone/computer even when the website is closed:

```
Step 1: When user logs in, the frontend registers a Service Worker (sw.js)
Step 2: Service Worker asks browser permission: "Allow notifications?"
Step 3: If allowed, browser generates a "push subscription" (unique per device)
Step 4: Frontend sends this subscription to backend → saved in push_subscriptions table
Step 5: When an Admin/CR posts a notice with "Send Notification" checked:
   a. Backend finds all targeted users
   b. Creates in-app notifications (saved in notifications table)
   c. Sends push notifications using web-push library + VAPID keys
Step 6: User's browser shows the notification even if the site is closed!
Step 7: Clicking the notification opens the specific notice page
```

**VAPID Keys** are like an ID card for your server — they prove to the browser that the push notification is really from your app and not spam.

### 6.4 Dark/Light Theme 🌙☀️

The theme system uses **CSS Custom Properties** (variables):

```css
/* Light mode (default) */
:root {
  --bg-primary: #fafafa;      /* Light gray background */
  --text-primary: #0f172a;     /* Dark text */
}

/* Dark mode (when <html> has class "dark") */
.dark {
  --bg-primary: #0f172a;       /* Dark navy background */
  --text-primary: #f1f5f9;     /* Light text */
}
```

When you click the moon/sun icon:
1. Zustand's `themeStore` toggles the theme
2. It adds/removes the `dark` class from `<html>`
3. All CSS variables instantly change
4. The preference is saved in `localStorage` (survives page reload)

---

## 🗄️ Chapter 7: The Database (Where Data Lives)

### Tables (Think of them like spreadsheets)

**1. `users` table** — Stores every registered person
| Column | Type | Purpose |
|---|---|---|
| `id` | UUID | Unique ID (auto-generated) |
| `email` | Text | Login email (must be unique) |
| `password` | Text | Hashed password (never plain text!) |
| `name` | Text | Display name |
| `role` | Text | One of: super_admin, faculty, cr, student |
| `course`, `branch`, `year_of_grad`, `section` | Text/Int | Academic details |
| `status` | Text | "active" or "pending_approval" |

**2. `notices` table** — Every notice ever posted
| Column | Type | Purpose |
|---|---|---|
| `id` | UUID | Unique ID |
| `title`, `content` | Text | The notice itself |
| `category` | Text | academic, exam, event, placement, general |
| `source` | Text | "manual" (human-posted), "ocr", or "scraper" |
| `target_criteria` | JSONB | Who should see this notice |
| `posted_by` | UUID | The user who posted it (foreign key → users) |
| `priority` | Text | p1 (high), p2 (medium), p3 (low), or null |
| `pinned_until` | Timestamp | If set, notice stays at the top until this time |
| `status` | Text | active, draft, or archived |

**3. `scraped_logs` table** — Tracks what the scraper has already processed
| Column | Purpose |
|---|---|
| `source_url` | The PDF URL that was scraped |
| `content_hash` | SHA-256 hash (prevents duplicates) |

**4. `notifications` table** — In-app notification bell items
**5. `push_subscriptions` table** — Browser push subscription data

---

## 🔀 Chapter 8: How Data Flows (A Complete Example)

Let's trace what happens when a student opens the Dashboard:

```
1. 🖥️  Browser loads Dashboard.jsx
2. 📡  useEffect triggers fetchNotices()
3. 📨  Axios sends GET /api/notices/feed with JWT token in header
4. 🔐  auth.middleware.js verifies the JWT token → extracts user info
5. 🧮  notice.controller.js getFeed() runs:
   a. Queries Supabase for active notices (ordered by date, paginated)
   b. Filters by category/source if query params are set
   c. For each notice, checks target_criteria vs. user's branch/year/section
   d. Only keeps notices that match the user
6. 📤  Returns JSON array of matching notices
7. 🎨  Dashboard.jsx receives the data, sorts pinned notices to top
8. 🃏  Maps each notice to a <NoticeCard /> component
9. ✨  Each card fades in with a staggered animation delay
```

---

## 🏃 Chapter 9: How to Run This Project Locally

### Prerequisites (What you need installed)

1. **Node.js** (v16 or higher) — Download from [nodejs.org](https://nodejs.org)
2. **A code editor** — VS Code recommended ([code.visualstudio.com](https://code.visualstudio.com))
3. **A Supabase account** — Free at [supabase.com](https://supabase.com)

### Step-by-Step Setup

```bash
# 1. Set up the database
#    Go to Supabase → SQL Editor → Run the contents of:
#    backend/models/schema.sql
#    backend/models/notifications_schema.sql

# 2. Start the backend
cd backend
npm install                    # Download all dependencies
# Create .env file with your secrets (see README.md)
npm run dev                    # Starts server on port 5000

# 3. In a NEW terminal, start the frontend
cd frontend
npm install                    # Download all dependencies
# Create .env file: VITE_API_URL=http://localhost:5000/api
npm run dev                    # Starts on port 5173
```

### Environment Variables Explained

**Backend `.env`:**
```env
PORT=5000                           # Server port
JWT_SECRET=some_random_string       # Secret key for signing tokens
SUPABASE_URL=https://xxx.supabase.co  # Your Supabase project URL
SUPABASE_SERVICE_ROLE_KEY=xxx       # Admin-level database key
FRONTEND_URL=http://localhost:5173  # Allowed CORS origin
```

**Frontend `.env`:**
```env
VITE_API_URL=http://localhost:5000/api  # Where the backend is
```

> **⚠️ NEVER commit `.env` files to GitHub!** They contain secret keys. The `.gitignore` file prevents this.

---

## 🎨 Chapter 10: The Design System

CNH uses a carefully crafted visual design:

### Color Palette
- **Brand color:** Indigo (#6366f1) — used for buttons, active states, links
- **Light mode:** Clean whites and light grays
- **Dark mode:** Deep navy blues (#0f172a, #1e293b)

### Glassmorphism Cards
The `.glass-card` CSS class creates cards that:
- Have a subtle border
- Lift up slightly on hover (`transform: translateY(-1px)`)
- Have a growing shadow on hover (feels like it's floating)

### Category Badges
Each notice category has its own color (with dark mode variants):
- 📘 Academic → Blue
- 📝 Exam → Amber/Yellow
- 🎉 Event → Green
- 💼 Placement → Purple
- 📋 General → Gray

### Responsive Design
- **Desktop:** Sidebar navigation on the left
- **Mobile:** Bottom tab navigation (like a phone app) + hamburger menu

---

## 🧩 Chapter 11: Key Patterns in the Code

### 11.1 The Controller Pattern (Backend)

Every feature follows this pattern:
```
Route (URL definition) → Middleware (security check) → Controller (business logic)
```

Example for posting a notice:
```
POST /api/notices/manual
  → verifyToken (is user logged in?)
  → requireRole('super_admin', 'faculty', 'cr') (can they post?)
  → createNotice (actually create the notice)
```

### 11.2 The Zustand Store Pattern (Frontend)

Zustand stores are like global notebooks that any component can read/write:

```javascript
// Creating a store
const useAuthStore = create((set) => ({
  user: null,              // The data
  login: async () => {     // Actions that change data
    const data = await api.post('/auth/login', ...);
    set({ user: data.user }); // Update the store
  },
}));

// Using the store in any component
const { user, login } = useAuthStore();
```

### 11.3 Protected Routes (Frontend)

```jsx
<ProtectedRoute roles={['super_admin']}>
  <AdminPanel />
</ProtectedRoute>
```

This checks: Are you logged in? Do you have the right role? If not, you're redirected to login or home.

---

## 🔒 Chapter 12: Security Features

1. **Password Hashing**: bcrypt with salt rounds = 12 (very secure)
2. **JWT Tokens**: Expire after 30 days, verified on every request
3. **Role-Based Access**: Middleware checks your role before allowing actions
4. **CORS**: Only the frontend URL is allowed to talk to the backend
5. **Row-Level Security (RLS)**: Database-level security policies in Supabase
6. **Input Validation**: Backend validates all inputs before processing
7. **File Upload Limits**: Max 10MB, only images and PDFs allowed
8. **Token Interception**: If a token expires, user is auto-redirected to login

---

## 🚀 Chapter 13: Deployment (Going Live)

The app is deployed on free cloud platforms:

| Component | Platform | URL Pattern |
|---|---|---|
| Frontend | **Vercel** | `https://your-app.vercel.app` |
| Backend | **Render** | `https://cnh-backend.onrender.com` |
| Database | **Supabase** | `https://xxx.supabase.co` |

### Key Deployment Gotchas
- **Render free tier**: Server "sleeps" after 15 min of inactivity (first request takes ~30s). Fix with UptimeRobot pinging every 14 minutes.
- **Ephemeral filesystem**: Uploaded files are lost on redeploy (Render doesn't have permanent storage on free tier).
- **VAPID keys**: Must be in environment variables (not `.vapid.json`) since files don't persist on Render.
- **SPA Routing**: `vercel.json` has a rewrite rule so React Router works (otherwise refreshing a page like `/profile` would give a 404).

---

## 📖 Glossary (Important Terms)

| Term | Meaning |
|---|---|
| **API** | A set of URLs your frontend calls to get/send data |
| **Backend** | Server-side code that processes business logic |
| **CORS** | Security rule that controls which websites can call your API |
| **CRUD** | Create, Read, Update, Delete — the four basic data operations |
| **Database** | Organized storage for all application data |
| **Endpoint** | A specific URL that does a specific thing (e.g., `/api/auth/login`) |
| **Environment variable** | A secret value stored outside your code (in `.env` files) |
| **Frontend** | Client-side code that runs in the user's browser |
| **Hashing** | Converting readable text into an unreadable scramble (one-way) |
| **HTTP** | The protocol (set of rules) for sending data over the internet |
| **JSON** | JavaScript Object Notation — the format data is sent in (like `{ "name": "John" }`) |
| **JSX** | JavaScript + XML — React's way of writing HTML inside JavaScript |
| **JWT** | JSON Web Token — a secure token proving you're logged in |
| **Middleware** | Code that runs between receiving a request and processing it |
| **OCR** | Optical Character Recognition — computer reading text from images |
| **ORM** | Object-Relational Mapping — but CNH uses direct Supabase queries |
| **REST** | A design pattern for APIs (uses HTTP methods + URLs) |
| **Route** | A URL pattern that maps to a specific function |
| **SPA** | Single Page Application — the whole app is one HTML page, React swaps content |
| **SQL** | Structured Query Language — the language for talking to databases |
| **State** | Data that changes over time in your app (e.g., whether you're logged in) |
| **UUID** | Universally Unique Identifier — a random ID like `a1b2c3d4-e5f6-...` |
| **VAPID** | Voluntary Application Server Identification — keys for push notifications |

---

## 🎯 Chapter 14: Where to Start if You Want to Modify the Code

### Difficulty Levels

**🟢 Easy (Start here)**
1. Change the app's brand color → Edit `--brand-500` in `frontend/src/index.css`
2. Add a new notice category → Update `CATEGORIES` arrays in PostNotice.jsx and Dashboard.jsx, plus the `CHECK` constraint in `schema.sql`
3. Change the app name/logo → Edit `Sidebar.jsx` and `TopBar.jsx`

**🟡 Medium**
1. Add a new page → Create a file in `pages/`, add a `<Route>` in `App.jsx`
2. Add a new API endpoint → Create a controller function, add a route, wire it up in `server.js`
3. Change the notice card layout → Edit `NoticeCard.jsx`

**🔴 Advanced**
1. Add a new user role → Update `schema.sql`, `auth.controller.js`, sidebar links, and all `requireRole()` checks
2. Add a new scraper target → Modify `scraper.service.js` to handle different HTML structures
3. Switch from Google Translate to another API → Replace `translator.service.js`

---

## 💡 Final Tips

1. **Read error messages carefully** — they almost always tell you exactly what's wrong
2. **Use `console.log()`** — it's the simplest debugging tool. Print variables to see their values
3. **Start the backend first, then the frontend** — the frontend needs the backend to be running
4. **Check the browser's DevTools** (F12 → Network tab) — you can see every API request and response
5. **Never push secrets to GitHub** — always use `.env` files and `.gitignore`
6. **Make small changes and test often** — don't write 100 lines and then try to figure out what broke

---

*Written for the CNH project. Happy learning! 🚀*
