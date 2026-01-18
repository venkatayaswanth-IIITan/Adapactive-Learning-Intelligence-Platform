# 🎓 LearnMate Vidya - AI-Powered Collaborative Learning Platform

[![Next.js](https://img.shields.io/badge/Next.js-15.2.0-black)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.0.0-blue)](https://reactjs.org/)
[![Firebase](https://img.shields.io/badge/Firebase-11.3.1-orange)](https://firebase.google.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4.0-38bdf8)](https://tailwindcss.com/)

> **Fearless Learning with AI Agents** - A comprehensive collaborative learning platform designed for students to learn together, grow faster, and achieve their academic goals through AI-powered features and real-time collaboration.

---

## 🌟 Overview

LearnMate Vidya is a modern, full-stack web application built for the **GDG Agentathon 2025**. It transforms solitary study into dynamic, social learning experiences by combining real-time video conferencing, interactive whiteboards, AI moderation, and comprehensive study tools.

**Sanskrit Meaning**: *Vidya* (विद्या) = Knowledge, Learning, Wisdom

---

## ✨ Core Features

### 🎥 **1. Real-Time Video Conferencing**
- **WebRTC-based video calls** with multiple participants
- **Dynamic grid layout** that adapts to participant count (1-16 users)
- **Picture-in-Picture mode** with draggable, resizable, and minimizable video overlay
- **Screen sharing** capabilities for presentations
- **Session recording** with download functionality
- **Audio/Video controls** with mute and camera toggle
- **Fullscreen mode** for immersive learning experience

### 🎨 **2. Collaborative Whiteboard**
- **Real-time drawing synchronization** across all participants
- **Firebase-powered** instant updates
- **Drawing tools**: Pen and Eraser
- **Color palette**: 10 predefined colors + custom color picker
- **Brush size control**: Adjustable from 1-20 pixels
- **Undo functionality** to remove last stroke
- **Clear all** to reset the whiteboard
- **User tracking**: Each stroke tagged with user info and timestamp

### 📅 **3. Scheduled Sessions Management**
- **Beautiful session cards** with modern UI design
- **Session details**: Title, date, time, host, description, attendees
- **Tag system** for categorizing sessions (React, Interview, Agile, etc.)
- **Join functionality** to enter fullscreen sessions
- **Create new sessions** with modal interface
- **Responsive grid layout** (1-3 columns based on screen size)

### 💬 **4. Group Chat & Messaging**
- **Real-time messaging** with Firebase Realtime Database
- **Group-based conversations**
- **User presence tracking**
- **Message timestamps**
- **File sharing capabilities**

### 📝 **5. Collaborative Notes**
- **Shared note-taking** within groups
- **Real-time synchronization**
- **Rich text editing**
- **PDF export** functionality using jsPDF
- **Organized by groups**

### 🎯 **6. Interactive Quizzes**
- **Live quiz component** for group assessments
- **Instant feedback** on answers
- **Score tracking**
- **Multiple question types**
- **Real-time participation**

### 🗺️ **7. AI-Powered Learning Roadmap**
- **Visual roadmap generator** for learning paths
- **AI-driven recommendations** using aiRoadmapEngine
- **Progress tracking**
- **Milestone visualization**
- **Customizable learning paths**

### 📊 **8. Student Analytics & SWOT Analysis**
- **SWOT Modal** for Strengths, Weaknesses, Opportunities, Threats analysis
- **Student profile management**
- **Performance metrics** tracking
- **Learning analytics dashboard**
- **Progress visualization**

### 🏆 **9. Leaderboard & Gamification**
- **Points system** managed by pointsManager
- **Competitive leaderboard**
- **Achievement tracking**
- **User rankings**
- **Engagement rewards**

### 🤖 **10. AI Features**
- **AI Tutor** (aitutor.jsx) for personalized assistance
- **Chatbot** for instant help and queries
- **AI Moderation** for maintaining productive discussions
- **Intelligent recommendations** based on user activity
- **Automated SWOT analysis** using studentSwotEngine

### ♿ **11. Accessibility Features**
- **Braille output** support (braile.jsx)
- **Font customization** with FontSettings and FontWrapper
- **Keyboard shortcuts** with comprehensive modal help
- **Screen reader compatibility**
- **High contrast modes**
- **Text-to-speech** integration with react-speech-kit

### 🎮 **12. User Experience Enhancements**
- **Glassmorphism design** for modern aesthetics
- **Smooth animations** with Lottie animations
- **Particle backgrounds** for visual appeal
- **Responsive design** for all devices
- **Dark mode** support
- **Custom scrollbars**
- **Hover effects** and micro-interactions

---

## 🏗️ Technical Architecture

### **Frontend Stack**
- **Framework**: Next.js 15.2.0 (App Router)
- **UI Library**: React 19.0.0
- **Styling**: Tailwind CSS 4.0
- **Animations**: Lottie React, Particles BG
- **Icons**: Lucide React
- **Date Handling**: date-fns

### **Backend & Database**
- **BaaS**: Firebase 11.3.1
  - Authentication (Email/Password, Phone OTP)
  - Firestore (Document database)
  - Realtime Database (Live sync)
  - Storage (File uploads)
- **API Calls**: Axios

### **Real-Time Features**
- **WebRTC**: Peer-to-peer video/audio
- **Firebase Realtime Database**: Live data sync
- **Presence System**: Online user tracking

### **Utilities & Services**
- **Logging**: loggingService.js for debugging
- **Metrics**: metricsService.js for analytics
- **Messaging**: messaging.js for notifications
- **Session Utils**: sessionUtils.js for video session helpers

---

## 📁 Project Structure

```
co-lab/
├── app/
│   ├── components/          # Reusable UI components
│   │   ├── FullscreenSession.jsx      # Main video session
│   │   ├── SessionControlBar.jsx      # Glassmorphic controls
│   │   ├── WhiteboardShare.jsx        # Collaborative whiteboard
│   │   ├── PictureInPictureVideo.jsx  # Draggable video overlay
│   │   ├── ScheduledSessions.jsx      # Session management
│   │   ├── GroupChat.jsx              # Real-time chat
│   │   ├── Notes.jsx                  # Collaborative notes
│   │   ├── QuizComponent.jsx          # Interactive quizzes
│   │   ├── VideoCall.jsx              # Video conferencing
│   │   ├── Whiteboard.jsx             # Drawing canvas
│   │   ├── Chatbot.jsx                # AI assistant
│   │   ├── aitutor.jsx                # AI tutor
│   │   ├── SwotModal.jsx              # SWOT analysis
│   │   ├── VisualRoadmap.jsx          # Learning path
│   │   ├── LeaderBoard.jsx            # Rankings
│   │   ├── StudentProfile.jsx         # User profile
│   │   ├── sidebar.jsx                # Navigation
│   │   └── ...more components
│   ├── context/             # React Context providers
│   ├── utils/               # Utility functions
│   │   ├── sessionUtils.js
│   │   ├── aiRoadmapEngine.js
│   │   ├── studentSwotEngine.js
│   │   ├── metricsService.js
│   │   ├── loggingService.js
│   │   └── ...more utils
│   ├── dashboard/           # Dashboard page
│   ├── groups/              # Groups management
│   ├── roadmap/             # Learning roadmap
│   ├── login/               # Authentication
│   ├── signup/              # User registration
│   └── firebase.js          # Firebase configuration
├── public/                  # Static assets
├── package.json             # Dependencies
└── README.md               # This file
```

---

## 🚀 Getting Started

### **Prerequisites**
- Node.js 16+ 
- npm or yarn
- Firebase account

### **Installation**

1. **Clone the repository**
```bash
git clone https://github.com/venkatayaswanth-IIITan/Learnmate-Vidya.git
cd Learnmate-Vidya/co-lab
```

2. **Install dependencies**
```bash
npm install
```

3. **Configure Firebase**
- Create a Firebase project at [firebase.google.com](https://firebase.google.com)
- Enable Authentication (Email/Password, Phone)
- Create Firestore and Realtime Database
- Update `app/firebase.js` with your config

4. **Run development server**
```bash
npm run dev
```

5. **Open in browser**
```
http://localhost:3000
```

---

## 🎯 Key User Flows

### **1. Join a Learning Session**
1. Sign up / Log in
2. Navigate to Dashboard
3. Browse Scheduled Sessions
4. Click "Join" on desired session
5. Enter fullscreen video session
6. Use controls: mic, camera, share, whiteboard, record

### **2. Collaborate on Whiteboard**
1. In a session, click Share → Whiteboard
2. Video minimizes to Picture-in-Picture
3. Draw with pen or erase
4. Choose colors and brush sizes
5. All participants see changes in real-time
6. Close whiteboard to return to video grid

### **3. Take Collaborative Notes**
1. Open Notes from sidebar
2. Create or edit shared notes
3. Changes sync instantly with group
4. Export to PDF when done

### **4. Track Learning Progress**
1. View Visual Roadmap
2. Complete milestones
3. Check Leaderboard for rankings
4. Analyze SWOT for improvement areas

---

## 🔑 Environment Variables

Create a `.env.local` file:

```env
NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
NEXT_PUBLIC_FIREBASE_DATABASE_URL=your_database_url
```

---

## 📦 Dependencies

### **Core**
- `next`: 15.2.0 - React framework
- `react`: 19.0.0 - UI library
- `firebase`: 11.3.1 - Backend services

### **UI & Styling**
- `tailwindcss`: 4.0 - Utility-first CSS
- `lucide-react`: 0.476.0 - Icon library
- `@lottiefiles/react-lottie-player`: 3.6.0 - Animations
- `particles-bg`: 2.5.5 - Background effects

### **Functionality**
- `axios`: 1.8.1 - HTTP client
- `date-fns`: 4.1.0 - Date utilities
- `jspdf`: 3.0.4 - PDF generation
- `react-speech-kit`: 3.0.1 - Text-to-speech
- `smooth-scroll`: 16.1.3 - Smooth scrolling

---

## 🎨 Design Philosophy

- **Glassmorphism**: Modern, translucent UI elements
- **Micro-interactions**: Smooth hover effects and transitions
- **Responsive**: Mobile-first, works on all devices
- **Accessible**: WCAG compliant with keyboard navigation
- **Dark Mode**: Eye-friendly for extended study sessions
- **Minimalist**: Clean, distraction-free interface

---

## 🔐 Security Features

- Firebase Authentication with secure tokens
- Real-time database security rules
- Input sanitization
- XSS protection
- CORS configuration
- Secure WebRTC connections

---

## 📈 Performance Optimizations

- Next.js App Router for optimal loading
- Image optimization with next/image
- Code splitting and lazy loading
- Firebase connection pooling
- Efficient state management
- Debounced real-time updates

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is open source and available under the MIT License.

---

## 👥 Team

**GDG Agentathon 2025 Entry**

- Project Lead: Venkata Yaswanth
- Repository: [github.com/venkatayaswanth-IIITan/Learnmate-Vidya](https://github.com/venkatayaswanth-IIITan/Learnmate-Vidya)

---

## 🙏 Acknowledgments

- **GDG Agentathon** for the opportunity
- **Google Gemini** for AI capabilities
- **Firebase** for backend infrastructure
- **Vercel** for Next.js framework
- **Open source community** for amazing tools

---

## 📞 Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Contact: [Your Email]
- Documentation: [Your Docs Link]

---

## 🗺️ Roadmap

### **Upcoming Features**
- [ ] Mobile app (React Native)
- [ ] Advanced AI tutoring
- [ ] Multi-language support
- [ ] Offline mode
- [ ] Integration with LMS platforms
- [ ] Advanced analytics dashboard
- [ ] Virtual study rooms with 3D avatars

---

## 📊 Project Stats

- **Components**: 28+ React components
- **Utilities**: 9 service modules
- **Features**: 12+ major feature sets
- **Tech Stack**: 15+ technologies
- **Lines of Code**: 10,000+

---

**Made with ❤️ for fearless learners everywhere**

*LearnMate Vidya – Where Learning Meets Collaboration* 🚀

**GDG Agentathon 2025** 🎓
