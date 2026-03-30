# CS 4318 DBMS Interactive Study Suite

A comprehensive, feature-rich interactive study platform for mastering Database Management Systems concepts through active recall, spaced repetition, and brain dump notetaking.

**🔗 [Live Demo](https://cs4318.netlify.app)** | **📊 Multiple Study Modules**

## Overview

CS 4318 DBMS Study Suite is a professional-grade study application designed for students learning Database Management Systems. Built entirely in vanilla JavaScript with no backend required, it combines multiple evidence-based learning methodologies into one cohesive platform.

The suite includes three integrated modules:
- **Interactive Study Guide** — Comprehensive course content with brain dump notes, test yourself recall exercises, and confidence-based learning
- **Mock Exam** — Full-length exam simulation with instant feedback
- **SQL Drill** — Hands-on SQL query practice and learning

## Key Features

### 📝 Brain Dump Section
Capture your thoughts, insights, and quick notes while studying. The brain dump feature lets you jot down ideas without breaking your flow. Perfect for:
- Writing down your understanding before checking answers
- Capturing practice patterns you notice
- Recording insights about complex topics

### 🧠 Test Yourself (Recall with Confidence Ratings)
After reading explanations, test your recall immediately:
- **Click to reveal** the full explanation
- **Rate your confidence** — Didn't Know / Hard / Easy
- **Confidence tracking** helps identify topics needing more review
- Metrics inform which topics appear most in future study sessions

### 📚 Chapter-by-Chapter Organization
Each chapter includes:
- **Concept explanations** with examples and details
- **SQL code snippets** with syntax highlighting
- **Data tables** showing real-world database structures
- **Test yourself questions** at the end of each section
- **MCQ (Multiple Choice)** with instant feedback and explanations

### 🎓 Additional Modules

**Mock Exam Mode**
- Full-length exam under timed conditions
- Randomized questions to prevent memorization
- Detailed results showing performance by topic
- Score calculation with pass/fail metrics

**SQL Drill**
- Interactive SQL query practice
- Write and execute queries
- Get instant feedback on correctness
- Progressive difficulty levels

### 📊 Flashcard System (Leitner Method)
- Cards organized by difficulty
- **Box 1** (Need practice) — Review frequently
- **Box 2** (Getting there) — Review moderately
- **Box 3** (Mastered) — Review infrequently
- 3D flip animation for engaging learning

### 🎨 Dark Mode
- Comfortable reading in any lighting
- Professional dark theme
- Reduces eye strain during long study sessions
- One-click toggle in navigation

### 💾 Persistent Progress
- All progress saved in browser
- Confidence ratings saved per question
- Notes in brain dump persist
- Resume exactly where you left off

## Technical Implementation

### Architecture
- **Single-page application (SPA)** with vanilla JavaScript
- **Client-side DOM manipulation** for instant UI updates
- **Zero backend required** — all data stays in browser
- **localStorage persistence** — survives browser refresh
- **Responsive design** — works on desktop, tablet, and mobile

### Technology Stack

| Technology | Purpose |
|-----------|---------|
| **HTML5** | Semantic markup and structure |
| **CSS3** | Modern styling with gradients, animations, dark mode |
| **Vanilla JavaScript** | DOM manipulation, event handling, state management |
| **localStorage API** | Persistent progress and notes tracking |
| **Netlify** | Instant deployment, fast CDN delivery |

### Key JavaScript Features

**Accordion Pattern**
```javascript
// Toggle content visibility with smooth animations
// Used for organizing large amounts of information hierarchically
```

**Confidence Tracking**
```javascript
// Store user confidence ratings per question
// Use data to prioritize study recommendations
```

**Brain Dump Persistence**
```javascript
// Save notes to localStorage
// Retrieve on next session
// Never lose your insights
```

**Flashcard Flip Animation**
```javascript
// 3D CSS transforms for realistic card flipping
// Smooth 0.6s transition using transform-style: preserve-3d
```

**Dark Mode Toggle**
```javascript
// CSS variables for theming
// Smooth color transitions
// Preference persisted in localStorage
```

## Learning Science Behind This App

### Active Recall
Testing yourself is more effective than reading. The "Test Yourself" feature forces active recall—retrieving information from memory—which strengthens neural pathways.

### Spaced Repetition
Reviewing material at increasing intervals (with confidence ratings informing interval spacing) maximizes long-term retention.

### Brain Dump / External Storage
Writing down what you know before checking the answer helps solidify understanding. Externalizing thoughts reduces cognitive load.

### Confidence-Based Learning
Not all questions are equally difficult. Tracking confidence tells you where to focus next study session.

## Content Coverage

**Chapters Included:**
- Introduction to DBMS concepts
- Relational model and algebra
- SQL and query optimization
- Database design and normalization
- Transactions and concurrency
- Data integrity and constraints
- Advanced topics in database management

**Question Types:**
- Conceptual questions with detailed explanations
- SQL syntax and query exercises
- Database design scenarios
- True/false with confidence ratings
- Multiple choice with detailed explanations

## Getting Started

### Online (Recommended)
Visit the [live demo](https://cs4318.netlify.app) — no installation required.

### Local Development
1. Clone this repository
2. Open `CS4318_Interactive_Study_Guide.html` (or other modules) in your browser
3. No build tools or server required

## File Structure

```
cs4318-dbms-study/
├── CS4318_Interactive_Study_Guide.html  (Main study module)
├── CS4318_Mock_Exam.html                (Exam simulation)
├── CS4318_SQL_Drill.html                (SQL practice)
├── README.md                            (This file)
└── .gitignore                           (Git configuration)
```

## Browser Support

- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Data & Privacy

- **All data stays in your browser** — nothing sent to external servers
- localStorage stores: confidence ratings, notes, progress
- Clear browser cache to reset progress
- No account or login required
- No analytics or tracking

## Future Enhancements

- Backend storage for syncing across devices
- Cloud backup of notes and progress
- Collaborative study with classmates
- Adaptive difficulty based on performance
- Progress reports and analytics dashboard
- Integration with course schedule
- Mobile app version

## Project Highlights

This project demonstrates:
- **Complex UI patterns** — Accordions, flashcards, modals, tabs
- **State management** — Tracking progress, notes, preferences without a database
- **Learning science implementation** — Evidence-based study techniques
- **User-centric design** — Dark mode, mobile responsive, smooth animations
- **Professional code organization** — Semantic HTML, modular CSS, clean JavaScript
- **Persistence** — Long-term data storage in browser

## About This Project

Built for a DBMS course with the goal of creating a study tool that actually works. Incorporates cognitive science research on effective learning: active recall, spaced repetition, confidence tracking, and external storage of ideas.

The result is an application that's both powerful and simple—no account to create, no monthly subscriptions, just a tool that helps you learn better.

## Questions or Feedback?

This app was built for learners, by a learner. If you have suggestions for improvement, feel free to reach out.

---

**Built with ❤️ for CS 4318 at University of Houston–Downtown**
