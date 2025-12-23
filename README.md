# Library Management System

A modern Library Management System (LMS) built with Next.js 15, Tailwind CSS, and Shadcn UI.

## 🚀 Features
- **Dashboard**: Real-time stats for books and members.
- **Inventory Management**: View, search, and add new books to the catalog.
- **Modern UI**: Clean, responsive design with dark mode support.
- **Dockerized**: Ready for containerized deployment.

## 🛠️ Tech Stack
- **Frontend**: Next.js 15 (App Router), TypeScript
- **Styling**: Tailwind CSS, Shadcn UI
- **Icons**: Lucide React
- **Package Manager**: Bun (compatible with npm/pnpm)

---

## 📖 Instructions

### 1. Git & GitHub
To manage your code and share it on GitHub:
```bash
# Initialize git
git init

# Add files
git add .

# Commit changes
git commit -m "Initial commit: Library Management System"

# Push to GitHub (replace with your repo URL)
git remote add origin https://github.com/yourusername/library-management-system.git
git branch -M main
git push -u origin main
```

### 2. Maven (Note)
This project uses **Bun/npm** as the build tool for the modern web frontend. If your requirements specifically demand **Maven**, it is typically used for a Java/Spring Boot backend. You can connect this frontend to a Spring Boot API via REST calls.

### 3. Docker
Build and run the application using Docker:
```bash
# Build the Docker image
docker build -t library-management-system .

# Run the container
docker run -p 3000:3000 library-management-system
```

---

## 🏃 Getting Started (Local Development)

First, install dependencies:
```bash
bun install
# or
npm install
```

Then, run the development server:
```bash
bun dev
# or
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.
