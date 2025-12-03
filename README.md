# 🎓 EDUN E-Learning Backend  
## *Powering the Future of Education*

![Node.js](https://img.shields.io/badge/Node.js-18.x+-green?style=for-the-badge&logo=node.js)
![Express.js](https://img.shields.io/badge/Express.js-4.x-blue?style=for-the-badge&logo=express)
![JWT](https://img.shields.io/badge/JWT-Authentication-orange?style=for-the-badge&logo=jsonwebtokens)
![JSON Storage](https://img.shields.io/badge/JSON-File_Storage-yellow?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-purple?style=for-the-badge)

<div align="center">
  <img src="https://media.tenor.com/4nJkR5lRQnYAAAAC/online-learning-education.gif" width="400" alt="E-Learning Animation">
  <p><em>"Education is the passport to the future, for tomorrow belongs to those who prepare for it today."</em> — Malcolm X</p>
</div>

---

## 📋 Table of Contents
- [✨ Overview](#-overview)
- [🚀 Features](#-features)
- [⚙️ Technologies](#️-technologies)
- [🔧 Setup & Installation](#-setup--installation)
- [💾 Data Storage](#-data-storage)
- [🌱 Seeding Data](#-seeding-data)
- [🔗 API Endpoints](#-api-endpoints)
- [👥 Default Test Accounts](#-default-test-accounts)
- [🛡️ Security](#️-security)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)

---

## ✨ Overview

**EDUN E-Learning Backend** is a robust RESTful API built with Express.js that powers the EDUN E-Learning System. This backend is uniquely designed to use **JSON file-based storage**, eliminating the need for a traditional database setup while maintaining full functionality. The system supports multiple user roles (admin, teacher, student, parent) with comprehensive role-based access control and internationalization support.

---

## 🚀 Features

### 🔐 Authentication & Security
- **JWT-based Authentication** with secure token management
- **Role-Based Access Control** (RBAC) for all endpoints
- **Password hashing** with industry-standard algorithms
- **Environment variable** configuration for sensitive data

### 🌐 API Capabilities
- **RESTful API design** following industry best practices
- **Internationalization (i18n)** support for multi-language content
- **Comprehensive endpoints** for courses, assignments, quizzes, grades, and more
- **File upload support** for course materials and assignments

### 💾 Storage System
- **JSON file-based storage** - no database installation required
- **Automatic data persistence** with file system operations
- **Seamless data seeding** for initial content and test accounts
- **Modular data structure** organized by resource types

### 🛠️ Developer Experience
- **Hot reloading** for development with nodemon
- **Environment-based configuration** (.env support)
- **Structured error handling** with meaningful status codes
- **Comprehensive logging** for debugging and monitoring

---

## ⚙️ Technologies

<div align="center">
  
| Category | Technologies |
|----------|--------------|
| **Runtime** | Node.js 18.x+ |
| **Framework** | Express.js 4.x |
| **Authentication** | JSON Web Tokens (JWT) |
| **Data Storage** | JSON Files |
| **Internationalization** | i18n-node |
| **Development Tools** | Nodemon, ESLint, Prettier |
| **Security** | Bcrypt.js, Helmet, CORS |

</div>

---

## 🔧 Setup & Installation

### Prerequisites
- **Node.js** (v18.x or higher)
- **npm** (v9.x or higher)
- Basic understanding of RESTful APIs and Express.js

### Installation Steps

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ethcocoder/elearning_system.git
   cd elearning_system
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment variables:**
   Create a `.env` file in the root directory:
   ```env
   PORT=5000
   JWT_SECRET=your_secret_key_here
   NODE_ENV=development
   ```

4. **Start the server:**
   ```bash
   # Production mode
   npm start
   
   # Development mode (with auto-restart)
   npm run dev
   ```

5. **Access the API:**
   The server will be running at `http://localhost:5000`

---

## 💾 Data Storage

All application data is stored in JSON files within the `data/` directory, making the system extremely portable and easy to set up. No database installation or configuration is required.

### Data Structure
```
data/
├── users.json          # User accounts and profiles
├── courses.json        # Course definitions and metadata
├── content.json        # Course materials and resources
├── assignments.json    # Assignment details and submissions
├── grades.json         # Student grades and evaluations
├── messages.json       # Internal messaging system
├── quizzes.json        # Quiz questions and results
├── calendar.json       # Academic calendar and events
└── announcements.json  # System-wide announcements
```

> **Note**: The JSON files are automatically created and seeded with initial data when the server starts for the first time.

---

## 🌱 Seeding Data

The application automatically seeds initial data on first startup. To manually reset or reseed the data:

```bash
npm run seed
```

This command will:
- Reset all JSON data files to their initial state
- Create default test accounts
- Populate sample courses and content
- Set up initial system configurations

---

## 🔗 API Endpoints

### Authentication
| Endpoint | Method | Description | Access |
|----------|--------|-------------|--------|
| `/api/auth/register` | POST | Register a new user | Public |
| `/api/auth/login` | POST | Login and get token | Public |
| `/api/auth/user` | GET | Get current user data | Authenticated |

### Users
| Endpoint | Method | Description | Access |
|----------|--------|-------------|--------|
| `/api/users` | GET | Get all users | Admin only |
| `/api/users/me` | GET | Get current user profile | Authenticated |
| `/api/users/me` | PUT | Update current user profile | Authenticated |

### Courses
| Endpoint | Method | Description | Access |
|----------|--------|-------------|--------|
| `/api/courses` | GET | Get all courses | Authenticated |
| `/api/courses/:id` | GET | Get a specific course | Authenticated |
| `/api/courses` | POST | Create a new course | Teacher/Admin |
| `/api/courses/:id` | PUT | Update a course | Teacher/Admin |
| `/api/courses/:id` | DELETE | Delete a course | Admin only |

### Additional Endpoints
- **Assignments**: CRUD operations for assignments and submissions
- **Quizzes**: Create, take, and grade quizzes
- **Grades**: View and manage student grades
- **Messages**: Internal messaging between users
- **Calendar**: Academic events and deadlines
- **Announcements**: System-wide notifications

---

## 👥 Default Test Accounts

After seeding the database, the following test accounts are available (all with password: `password123`):

| Role | Email | Permissions |
|------|-------|-------------|
| **Administrator** | admin@edun.edu | Full system access, user management, course approval |
| **Teacher** | teacher@edun.edu | Create/manage courses, grade assignments, view student progress |
| **Student** | student@edun.edu | Enroll in courses, submit assignments, view grades |
| **Parent** | parent@edun.edu | View child's progress, communicate with teachers |

---

## 🛡️ Security Features

- **JWT Authentication**: Secure token-based authentication for all API endpoints
- **Role-Based Authorization**: Strict access control based on user roles
- **Password Hashing**: Bcrypt.js for secure password storage
- **Input Validation**: Comprehensive validation for all user inputs
- **Rate Limiting**: Protection against brute force attacks
- **CORS Configuration**: Controlled cross-origin resource sharing
- **Helmet.js**: Security headers for Express applications
- **Environment Variables**: Sensitive data stored outside codebase

---

## 🤝 Contributing

We welcome contributions to the EDUN E-Learning Backend! To contribute:

1. **Fork** the repository
2. Create a new **feature branch** (`git checkout -b feature/your-feature`)
3. **Commit** your changes (`git commit -am 'Add some feature'`)
4. **Push** to the branch (`git push origin feature/your-feature`)
5. Create a **Pull Request** with detailed description

Please ensure your code follows ESLint rules and includes appropriate tests.

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2025 Ethco Coders

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

<div align="center">
  
## 🌐 Connect with Ethco Coders
  
[![GitHub](https://img.shields.io/badge/GitHub-ethcocoder-181717?style=for-the-badge&logo=github)](https://github.com/ethcocoder)
[![Twitter](https://img.shields.io/badge/Twitter-@ethcocoder-1DA1F2?style=for-the-badge&logo=twitter)](https://twitter.com/ethcocoder)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ethco_Coders-0077B5?style=for-the-badge&logo=linkedin)](https://linkedin.com/company/ethco-coders)

</div>

---

<div align="center">
  
### 🙏 Acknowledgments
Special thanks to all contributors and educators who have provided valuable feedback to improve this system.

<br/>

<p><b>"The beautiful thing about learning is that no one can take it away from you."</b> — B.B. King</p>

<br/>

<p><em>Education for All • Powered by Ethco Coders • 2025</em></p>

</div>
