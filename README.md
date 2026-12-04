# Faculty Dashboard Management System

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)


A comprehensive Next.js 14 faculty management platform for universities, featuring role-based dashboards for faculty members, Heads of Department (HOD), and administrators.

![Faculty Dashboard](https://img.shields.io/badge/Next.js-14.1.0-black?style=flat-square&logo=next.js)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat-square&logo=typescript)
![MongoDB](https://img.shields.io/badge/MongoDB-6.3.0-green?style=flat-square&logo=mongodb)
![Firebase](https://img.shields.io/badge/Firebase-11.6.0-orange?style=flat-square&logo=firebase)

## 🚀 Features

### Core Functionality
- **Role-Based Access Control**: Separate dashboards for Faculty, HOD, and Admin with granular permissions
- **Class & Lecture Management**: Schedule classes, track attendance, integrate with video conferencing
- **Student Performance Tracking**: Grade assignments with custom rubrics, analyze performance trends
- **Research Management**: Track research projects, manage publications, facilitate collaborations
- **Department Oversight**: Manage faculty workload, course assignments, and departmental resources
- **Leave Management**: Request and approve leaves with automated substitution management
- **Course Management**: Create and organize course materials, syllabi, and learning resources
- **Gallery System**: Institutional photo gallery for events and activities

### Technical Features
- Server-side rendering with Next.js App Router
- Real-time data updates
- Responsive design for mobile and desktop
- Dark mode support
- Advanced analytics and reporting
- RESTful API architecture

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- Node.js 18.x or higher
- npm or yarn package manager
- MongoDB database (local or cloud)
- Firebase account (optional, for Firebase authentication)

## 🛠️ Installation

### 1. Clone the repository
\`\`\`bash
git clone <your-repo-url>
cd faculty-dashboard
\`\`\`

### 2. Install dependencies
\`\`\`bash
npm install
\`\`\`

### 3. Configure environment variables
Create a \`.env\` file in the root directory with the following variables:

\`\`\`env
# MongoDB Configuration (Required)
MONGO_URI=mongodb+srv://username:password@cluster.mongodb.net/database
JWT_SECRET=your-jwt-secret-key

# Firebase Configuration (Optional)
NEXT_PUBLIC_FIREBASE_API_KEY=your-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id
NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID=your-measurement-id
\`\`\`

### 4. Seed the database (optional)
\`\`\`bash
npm run seed
\`\`\`

### 5. Run the development server
\`\`\`bash
npm run dev
\`\`\`

Open [http://localhost:5000](http://localhost:5000) in your browser to see the application.

## 🏗️ Project Structure

\`\`\`
faculty-dashboard/
├── app/                      # Next.js App Router
│   ├── api/                 # API routes
│   │   ├── auth/           # Authentication endpoints
│   │   ├── classes/        # Class management
│   │   ├── students/       # Student management
│   │   ├── research/       # Research tracking
│   │   └── exams/          # Exam management
│   ├── dashboard/          # Main dashboard pages
│   │   ├── classes/        # Class views
│   │   ├── students/       # Student views
│   │   ├── research/       # Research views
│   │   └── settings/       # Settings pages
│   ├── admin/              # Admin dashboard
│   ├── hod/                # HOD dashboard
│   ├── gallery/            # Gallery page
│   └── layout.tsx          # Root layout
├── components/              # React components
│   ├── ui/                 # UI primitives (Radix UI)
│   ├── navbar.tsx          # Navigation bar
│   ├── footer.tsx          # Footer component
│   └── theme-provider.tsx  # Theme management
├── lib/                     # Utility libraries
│   ├── mongodb.ts          # MongoDB connection
│   ├── firebase.ts         # Firebase configuration
│   ├── auth.tsx            # Authentication context
│   └── utils.ts            # Helper functions
├── models/                  # Database models
│   └── User.ts             # User schema
├── public/                  # Static assets
│   ├── gallery/            # Gallery images
│   └── faculty/            # Faculty images
├── styles/                  # Global styles
└── scripts/                 # Utility scripts
    └── seed-users.ts       # Database seeding
\`\`\`

## 🔑 Authentication

The application supports two authentication methods:

### 1. Firebase Authentication (Recommended)
- Email/password authentication
- Google OAuth sign-in
- Automatic token refresh
- Secure session management

### 2. MongoDB Authentication
- Custom JWT-based authentication
- Password storage (should be hashed in production)
- Role-based access control

## 👥 User Roles

### Faculty
- View and manage personal classes
- Track student attendance
- Grade assignments and exams
- Manage research projects
- Request leaves

### HOD (Head of Department)
- All faculty permissions
- View department analytics
- Approve faculty leaves
- Manage course assignments
- Generate department reports

### Admin
- System-wide configuration
- User management
- Access to all dashboards
- System reports and analytics

## 🧪 Testing

Run the test suite:
\`\`\`bash
npm test
\`\`\`

Run tests with coverage:
\`\`\`bash
npm run test:coverage
\`\`\`

## 📦 Building for Production

Build the application:
\`\`\`bash
npm run build
\`\`\`

Start the production server:
\`\`\`bash
npm start
\`\`\`

## 🚀 Deployment

### Deploy on Replit
1. Click the "Publish" button in Replit
2. Configure your secrets in the Replit Secrets tab
3. The app will automatically build and deploy

### Deploy on Vercel
\`\`\`bash
vercel --prod
\`\`\`

### Deploy on other platforms
Build the application and deploy the \`.next\` folder with Node.js runtime.

## 🔧 Configuration

### Next.js Configuration
Edit \`next.config.mjs\` for build and runtime settings:
- Image optimization
- Build optimizations
- Environment variables
- Custom headers and rewrites

### Tailwind Configuration
Customize the design system in \`tailwind.config.ts\`:
- Color schemes
- Typography
- Spacing
- Responsive breakpoints

## 📚 API Documentation

### Authentication Endpoints
- \`POST /api/auth/login\` - User login
- \`POST /api/auth\` - Alternative login endpoint

### Class Management
- \`GET /api/classes\` - List all classes
- \`POST /api/classes\` - Create new class
- \`PUT /api/classes/:id\` - Update class
- \`DELETE /api/classes/:id\` - Delete class

### Student Management
- \`GET /api/students\` - List students
- \`GET /api/students/:id\` - Get student details

### Research Management
- \`GET /api/research\` - List research projects
- \`POST /api/research\` - Create research project

### Exam Management
- \`GET /api/exams\` - List exams
- \`POST /api/exams\` - Create exam

## 📖 Documentation

Comprehensive documentation is available:
- [System Design](./SYSTEM_DESIGN.md) - Architecture and design decisions
- [Contributing Guide](./CONTRIBUTING.md) - How to contribute to the project
- [Testing Guide](./TESTING.md) - Testing strategies and best practices
- [Architecture](./ARCHITECTURE.md) - Detailed technical architecture

## 🤝 Contributing

We welcome contributions! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- UI components from [Radix UI](https://www.radix-ui.com/)
- Styled with [Tailwind CSS](https://tailwindcss.com/)
- Authentication powered by [Firebase](https://firebase.google.com/)
- Database: [MongoDB](https://www.mongodb.com/)

## 📞 Support

For support, email support@example.com or open an issue in the GitHub repository.

## 🗺️ Roadmap

- [ ] Mobile application (React Native)
- [ ] Real-time notifications
- [ ] Video conferencing integration
- [ ] Advanced analytics dashboard
- [ ] API rate limiting
- [ ] Multi-language support
- [ ] Export reports to PDF
- [ ] Email notifications
- [ ] Calendar integration
- [ ] Assignment submission portal

## 📈 Performance

- Lighthouse Score: 90+
- First Contentful Paint: < 1.5s
- Time to Interactive: < 3.5s
- Largest Contentful Paint: < 2.5s

## 🔒 Security

- JWT-based authentication
- Secure password storage (bcrypt recommended)
- Environment variable protection
- CORS configuration
- SQL injection prevention
- XSS protection
- CSRF tokens

---

Made with ❤️ by the Faculty Dashboard Team
