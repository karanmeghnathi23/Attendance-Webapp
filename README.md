# VisionAccess 👁️

**VisionAccess** is a modern, vision-based attendance system that leverages real-time face recognition to automate the attendance process. Built with a robust **FastAPI** backend and a sleek, premium **React** frontend.

## 🚀 Features

- **Real-time Face Recognition**: Instant student identification using computer vision.
- **Live Attendance**: Mark attendance automatically via webcam feed.
- **Student Registration**: Easy onboarding with photo capture.
- **Interactive Dashboard**: View real-time statistics and today's attendance logs.
- **Premium UI**: Designed with a modern, glassmorphic **Beige/Light** aesthetic.

## 🛠️ Tech Stack

- **Frontend**: React, Vite, Tailwind CSS, Lucide React
- **Backend**: Python, FastAPI, OpenCV, Face Recognition
- **Database**: SQLite (managed via SQLAlchemy)

## 📦 Installation & Setup

### Prerequisites
- Node.js (v16 or higher)
- Python (v3.9 or higher)

### 1. Backend Setup (Server)
Navigate to the server directory and install the required Python packages.

```bash
cd server
# Install dependencies
pip install fastapi uvicorn opencv-python numpy sqlalchemy python-multipart face-recognition
```

Start the backend server:
```bash
uvicorn main:app --reload
```
The server will run on `http://127.0.0.1:8000`.

### 2. Frontend Setup (Client)
Navigate to the client directory and install the Node packages.

```bash
cd client
npm install
```

Start the development server:
```bash
npm run dev
```
The application will be accessible at `http://localhost:5173`.

## 📁 Project Structure

```
attendance-app/
├── client/           # React Frontend (Vite + Tailwind)
│   ├── src/          # Source code (Components, Pages, Styles)
│   └── ...
└── server/           # FastAPI Backend
    ├── main.py       # Main application entry point
    └── ...
```

## 📝 Usage

1. **Register Students**: Go to the **Register** page to add students by capturing their photos.
2. **Mark Attendance**: Navigate to **Live Attendance** and let the camera scan authorized faces.
3. **Monitor**: Check the **Dashboard** for live attendance feeds and daily statistics.
