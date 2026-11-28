# 💬 Real-Time Chat Application

A full-stack real-time messaging application that enables users to communicate through personal one-to-one chats and group conversations. The application provides secure authentication, instant messaging, group management, and chat history using Socket.IO and RESTful APIs.

## 🚀 Features

- **User Authentication:** Secure login using email or phone number with JWT authentication and Bcrypt password hashing.
- **Personal Chat:** Real-time one-to-one messaging between users.
- **Group Chat:** Create groups, join existing groups, and manage group members.
- **Real-Time Messaging:** Instant message delivery using Socket.IO.
- **Chat History:** Retrieve previous conversations using RESTful APIs.
- **Secure Communication:** Protected API routes using JWT-based authentication.
- **Responsive Interface:** User-friendly frontend built with HTML, CSS, and JavaScript.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive UI |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | REST API development |
| Socket.IO | Real-time communication |
| JWT | Authentication and authorization |
| Bcrypt | Password hashing |
| AWS EC2 | Application hosting |

## 📂 Project Structure

```text
Chat-Application/
│
├── backend/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── middleware/
│   ├── socket/
│   ├── app.js
│   └── package.json
│
├── frontend/
│   ├── index.html
│   ├── css/
│   ├── js/
│   └── assets/
│
└── README.md
```

*Note: Adjust the folder structure to match your actual repository.*

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone [GITHUB](https://github.com/subh-jaiswalll/Chat-apps/)
```

**2. Navigate to the project**

```bash
cd Chat-Application
```

**3. Install backend dependencies**

```bash
cd backend
npm install
```

**4. Configure environment variables**

Create a `.env` file in the backend directory and configure your application settings, including the port, JWT secret, and database credentials if required.

**5. Start the backend server**

```bash
npm start
```

**6. Run the frontend**

Open the frontend `index.html` file in your browser or use a local development server.

## 🔐 Security

- JWT-based authentication for protected routes.
- Bcrypt hashing for secure password storage.
- Authentication middleware for API access control.
- Environment variables for sensitive configuration.

## ☁️ Deployment

The backend application is hosted on **AWS EC2**, providing a cloud-based environment for handling API requests and real-time communication.

## 🎯 Future Enhancements

- Online/offline user status.
- Message read receipts.
- Image and file sharing.
- Message notifications.
- Typing indicators.
- Video and voice calling.

## 👨‍💻 Developer

**Subh Jaiswal**

Full Stack Developer | Node.js | JavaScript | Backend Development

---

⭐ If you find this project interesting, consider giving the repository a star!
