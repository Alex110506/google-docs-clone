# Google Docs Clone

A small **Google Docs clone** built with **React**, **Quill**, **Socket.IO**, and **MongoDB**.  
Allows multiple users to collaborate in real-time on rich-text documents, with live updates and auto-saving.

---

## Features

- Real-time collaborative editing
- Rich-text formatting with **Quill**
- Automatic document saving every 5 seconds
- Unique document URLs for each document
- Multiple users can edit simultaneously

---

## Tech Stack

- **Frontend:** React, Quill
- **Backend:** Node.js, Express, Socket.IO
- **Database:** MongoDB with Mongoose

---

## Getting Started

```bash
# Clone the repository
git clone https://github.com/Alex110506/google-docs-clone
cd google-docs-clone

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../google-docs-clone
npm install

# Start MongoDB (ensure it's running locally)
mongod

# Start the backend server
cd ../server
npm run dev

# Start the frontend
cd ../google-docs-clone
npm start

# Open the app in your browser
# Go to: http://localhost:3000

