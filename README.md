# 🌱 AgriTools – Enterprise Agricultural Technology Procurement Platform

AgriTools is a full-stack agricultural technology procurement platform designed to simplify the process of discovering, comparing, and procuring agricultural equipment and technology.

Built using the MERN stack, the platform provides a centralized experience for agricultural buyers through product discovery, intelligent product matching, Request for Quotation (RFQ) management, and agricultural calculators.

## 🚀 Key Features

- **Agricultural Product Marketplace:** Explore 26+ agricultural technology and equipment products.
- **AI Matcher Wizard:** Helps users discover suitable agricultural products based on their requirements.
- **RFQ Management:** Add products to an RFQ cart and streamline quotation requests.
- **Agricultural Calculators:** Provides useful calculators to support agricultural decision-making.
- **Product Discovery:** Browse agricultural equipment and technology through an organized interface.
- **Full-Stack Architecture:** React frontend integrated with a Node.js and Express.js backend.
- **Database Integration:** MongoDB for storing and managing application data.

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- REST APIs

### Database
- MongoDB
- Mongoose

### Development Tools
- Git
- GitHub
- npm
- Visual Studio Code

## 🏗️ Project Architecture

AgriTools follows a full-stack MERN architecture.

```text
             USER
               |
               v
       React Frontend
        (Vite + UI)
               |
               v
        REST API Requests
               |
               v
       Node.js + Express
               |
        +------+------+
        |             |
        v             v
      Routes        Models
        |             |
        +------+------+
               |
               v
           MongoDB
               |
               v
        Application Data
```

## 📂 Project Structure

```text
agritools-platform/
│
├── backend/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   ├── package.json
│   └── package-lock.json
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── package-lock.json
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/anshulpatidar012/Agritools.git
```

### 2. Navigate to the Project Directory

```bash
cd AgriTools
```

### 3. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file in the backend directory and configure the required environment variables, including your MongoDB connection string.

Start the backend development server:

```bash
npm run dev
```

### 4. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

## 🔄 Application Workflow

1. Users access the AgriTools platform through the React frontend.
2. Users explore agricultural equipment and technology products.
3. The AI Matcher Wizard helps identify suitable products based on user requirements.
4. Users add selected products to the RFQ cart.
5. The frontend communicates with the backend through REST APIs.
6. Express.js processes requests and interacts with MongoDB.
7. Agricultural calculators provide additional decision-support functionality.

## 🎯 Project Objective

The primary objective of AgriTools is to build a centralized agricultural technology procurement platform that simplifies product discovery, supports informed purchasing decisions, and makes agricultural equipment procurement more accessible and efficient.

## 🔮 Future Enhancements

- Integration of real-time agricultural product marketplaces.
- AI-powered product recommendations.
- Online quotation and procurement workflows.
- Secure user authentication and role-based access control.
- Payment gateway integration.
- Advanced analytics and agricultural insights.
- Cloud deployment and scalability improvements.

---

**Built with ❤️ using the MERN Stack**

*AgriTools – Simplifying Agricultural Technology Procurement.*
