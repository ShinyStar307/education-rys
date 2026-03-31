# Edrys - Online Laboratory Platform

[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Security Policy](https://img.shields.io/badge/security-policy-blue.svg)](SECURITY.md)

Edrys is a modern, open-source online laboratory platform designed for interactive education. It enables instructors and students to collaborate in virtual lab environments with real-time code execution, module management, and station-based learning.

## 🌟 Features

- **Interactive Modules**: Develop and deploy custom educational modules
- **Role-Based Access**: Student, teacher, and admin roles with specific permissions
- **Real-Time Collaboration**: Live feedback and interaction within lab stations
- **Code Editor Integration**: Built-in code editor with syntax highlighting (Prism.js)
- **Drag-and-Drop Interface**: Intuitive module and component management with Vuedraggable
- **Progressive Web App (PWA)**: Works offline and installable on any device
- **Multi-Platform Deployment**: Docker support with flexible deployment options
- **Authentication System**: Secure user authentication and session management
- **Data Management**: Persistent storage of lab sessions and user data

## 📋 Tech Stack

### Frontend
- **Framework**: Nuxt.js 2 (Vue.js 2)
- **UI Components**: Vuetify
- **HTTP Client**: Axios
- **Editor**: Vue Prism Editor
- **Package Manager**: npm
- **PWA Support**: @nuxtjs/pwa

### Backend
- **Runtime**: Deno (TypeScript)
- **Framework**: Oak (Deno web framework)
- **Language**: TypeScript
- **Features**: Authentication, Data Management, CORS support

### Deployment
- **Containerization**: Docker (multi-stage build)
- **Port**: 8000 (TCP)
- **Server**: Deno runtime

## 🚀 Quick Start

### Prerequisites
- Node.js 16+
- Deno (latest)
- Docker (optional, for containerized deployment)

### Development Setup

#### Install Dependencies
```bash
# Frontend dependencies
cd client
npm install

# Backend uses Deno (no separate install needed)
```

#### Development Server
```bash
# Run development client (from client directory)
npm run dev

# Run Deno backend (from project root)
deno run -A server/app.ts --address localhost:8000 --serve-path dist/static
```

#### Build & Run Production

Using Make:
```bash
# Build frontend and backend
make all

# Run the application
make run
```

Or manually:
```bash
# Build frontend
cd client && npm run generate

# Bundle Deno backend
deno bundle --unstable server/app.ts dist/app.js

# Run application
deno run -A dist/app.js --address 0.0.0.0:8000 --serve-path dist/static
```

### Docker Deployment

Build and run with Docker:
```bash
docker build -t edrys .
docker run -p 8000:8000 edrys
```

Access the application at `http://localhost:8000`

## 📁 Project Structure

```
edrys/
├── client/              # Frontend (Nuxt.js)
│   ├── components/      # Vue components (Module, Settings, Student, Teacher)
│   ├── pages/           # Nuxt pages (index, class management)
│   ├── layouts/         # Application layouts
│   ├── store/           # Vuex state management
│   ├── plugins/         # Vue plugins (axios, mixins)
│   ├── assets/          # Fonts and SCSS styles
│   └── static/          # Static files (service worker)
├── server/              # Backend (Deno + TypeScript)
│   ├── app.ts           # Main application entry
│   ├── auth.ts          # Authentication logic
│   ├── data.ts          # Data management
│   ├── deps.ts          # Deno dependencies
│   └── env.ts           # Environment configuration
├── module/              # Module system
│   ├── edrys.js         # Core module API
│   └── vendor/          # Third-party libraries (Alpine.js, Water CSS)
├── docs/                # Documentation
│   ├── Deployment.md    # Deployment guides
│   ├── Modules.md       # Module development guide
│   └── Stations.md      # Station configuration
├── Dockerfile           # Docker build configuration
├── Makefile             # Build automation
└── package.json         # Project metadata (in client/)
```

## 🏗️ Core Components

### Frontend Components
- **Module.vue**: Individual lab module display
- **Modules.vue**: Module listing and management
- **Student.vue**: Student-specific interface
- **Teacher.vue**: Teacher dashboard and controls
- **Settings.vue**: Application settings

### Backend Services
- **Authentication** (`auth.ts`, `auth_web.ts`): User login, session management
- **Data Management** (`data.ts`, `data_web.ts`): Lab session persistence
- **Core App** (`app.ts`): Oak server setup, routing, middleware

## 🔧 Configuration

### Environment Variables
Configure via `server/env.ts`:
- `frontend_address`: CORS frontend address
- `log_level`: Logging level (DEBUG, INFO, etc.)
- `address`: Server listen address
- `serve_path`: Static files path
- `secret`: Session secret for authentication

### Build Scripts (Frontend)

```json
{
  "dev": "nuxt",                    // Development server
  "build": "nuxt build",            // Production build
  "start": "nuxt start",            // Production server
  "generate": "nuxt generate"       // Static site generation
}
```

## 📚 Documentation

For comprehensive guides, see the `/docs` folder:
- [Deployment Guide](docs/Deployment.md) - Setup on Heroku, Deno Land, and other platforms
- [Module Development](docs/Modules.md) - Creating custom lab modules
- [Station Configuration](docs/Stations.md) - Working with learning stations

## 🤝 Community & Support

- **Questions & Discussions**: [Gitter Community](https://gitter.im/edrys-org/community)
- **Bug Reports & Features**: [GitHub Issues](https://github.com/edrys-org/edrys/issues)
- **Security Issues**: [security@edrys.org](mailto:edrys.org@pm.me)

## 🔐 Security

For security policies and vulnerability reporting, please see [SECURITY.md](SECURITY.md).

## 📄 License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

## 🎯 Getting Involved

Edrys is an open-source project and welcomes contributions! Whether you're:
- Reporting bugs
- Suggesting features
- Writing documentation
- Creating modules
- Contributing code

Your contribution makes Edrys better for educators and learners worldwide.

---

**Made with ❤️ for educators and learners**
