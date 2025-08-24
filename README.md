# 🎓 EduFlow - Free E-Learning Platform

A modern, interactive e-learning platform built with React, TypeScript, and Tailwind CSS. Features comprehensive quiz functionality, learning dashboard, and progress tracking - all free and no signup required!

## ✨ Features

### 🏠 **Homepage**
- Beautiful hero section with gradient design
- Featured courses showcase
- Platform statistics display
- Call-to-action sections

### 📊 **Smart Dashboard**
- Personal learning progress tracking
- Study streak monitoring
- Course completion statistics
- Quick access to recent activities
- Daily study goals and time tracking

### 🧠 **Interactive Quiz System**
- Multiple choice questions across various topics
- Real-time feedback and explanations
- Score tracking and performance analytics
- Progress indicators and timers
- Comprehensive results review

### 📚 **Course Library**
- Browse courses by category and difficulty
- Filter by beginner, intermediate, and advanced levels
- Progress tracking for each course
- Course ratings and student counts

### 🏆 **Achievement System**
- Unlock badges and milestones
- Track learning achievements
- Progress indicators for locked achievements
- Points and ranking system

### 🎨 **Modern UI/UX**
- Clean, responsive design
- Dark/light mode support
- Mobile-first approach
- Smooth animations and transitions

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- pnpm (recommended) or npm

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repository-url>
   cd eduflow
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   # or
   npm install
   ```

3. **Start development server**
   ```bash
   pnpm dev
   # or
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:8080` to view the application

## 📁 Project Structure

```
├── client/                 # Frontend React application
│   ├── components/        # Reusable UI components
│   │   ├── ui/           # shadcn/ui component library
│   │   └── Layout.tsx    # Main app layout with navigation
│   ├── pages/            # Route components
│   │   ├── Index.tsx     # Homepage
│   │   ├── Dashboard.tsx # Learning dashboard
│   │   ├── Quiz.tsx      # Interactive quiz
│   │   ├── Courses.tsx   # Course catalog
│   │   └── Achievements.tsx # Achievement tracking
│   ├── hooks/            # Custom React hooks
│   ├── lib/              # Utility functions
│   ├── App.tsx           # Main app component with routing
│   └── global.css        # Global styles and theme
├── server/               # Express backend (optional)
├── shared/               # Shared types and utilities
└── public/               # Static assets
```

## 🛠 Tech Stack

### Frontend
- **React 18** - Modern UI framework
- **TypeScript** - Type-safe development
- **Vite** - Fast build tool and dev server
- **React Router 6** - Client-side routing
- **Tailwind CSS** - Utility-first styling
- **shadcn/ui** - High-quality component library
- **Lucide React** - Beautiful icons

### Backend (Optional)
- **Express** - Node.js web framework
- **TypeScript** - Backend type safety

### Development Tools
- **ESLint** - Code linting
- **Prettier** - Code formatting
- **Vitest** - Unit testing
- **pnpm** - Fast package manager

## 🎯 Core Features Explained

### Quiz System
The quiz system includes:
- 5 sample questions covering JavaScript, React, CSS, and Algorithms
- Multiple choice format with immediate feedback
- Explanations for correct answers
- Score calculation and performance tracking
- Question review after completion
- Timer and progress indicators

### Dashboard Analytics
- **Study Statistics**: Completed courses, active courses, quiz scores
- **Progress Tracking**: Visual progress bars and completion percentages
- **Study Streaks**: Daily learning consistency tracking
- **Quick Actions**: Easy access to quizzes and courses
- **Achievement Display**: Recent unlocked achievements

### Course Management
- **Course Categories**: JavaScript, React, CSS, Node.js, Algorithms
- **Difficulty Levels**: Beginner, Intermediate, Advanced
- **Progress Tracking**: Individual course completion status
- **Ratings & Reviews**: Community feedback system

## 🚀 Deployment

### Option 1: Netlify (Recommended)
1. Build the application:
   ```bash
   pnpm build
   ```

2. Deploy to Netlify:
   - Connect your GitHub repository to Netlify
   - Set build command: `pnpm build`
   - Set publish directory: `dist`
   - Deploy automatically

### Option 2: Vercel
1. Build the application:
   ```bash
   pnpm build
   ```

2. Deploy to Vercel:
   - Connect your GitHub repository to Vercel
   - Vercel will auto-detect settings
   - Deploy with one click

### Option 3: Manual Deployment
1. Build the application:
   ```bash
   pnpm build
   ```

2. Serve the `dist` folder using any static file server

## 🔧 Development Scripts

```bash
# Start development server
pnpm dev

# Build for production
pnpm build

# Build client only
pnpm build:client

# Build server only
pnpm build:server

# Start production server
pnpm start

# Run tests
pnpm test

# Type checking
pnpm typecheck

# Format code
pnpm format.fix
```

## 🎨 Customization

### Theme Colors
Edit `client/global.css` to customize the color scheme:
```css
:root {
  --primary: 217 91% 60%;        /* Main brand color */
  --success: 142 76% 36%;        /* Success states */
  --warning: 38 92% 50%;         /* Warning states */
  --quiz-correct: 142 76% 36%;   /* Quiz correct answers */
  --quiz-incorrect: 0 84% 60%;   /* Quiz incorrect answers */
}
```

### Adding New Quiz Questions
Edit `client/pages/Quiz.tsx` and add questions to the `sampleQuestions` array:
```typescript
{
  id: 6,
  question: "Your question here?",
  options: ["Option A", "Option B", "Option C", "Option D"],
  correctAnswer: 1, // Index of correct answer (0-based)
  explanation: "Explanation of the correct answer",
  category: "Category Name",
  difficulty: "easy" | "medium" | "hard"
}
```

### Adding New Courses
Edit `client/pages/Courses.tsx` and add courses to the `courses` array.

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

If you encounter any issues or have questions:

1. Check the [Issues](../../issues) page
2. Create a new issue with detailed description
3. Provide steps to reproduce any bugs

## 🌟 Acknowledgments

- [shadcn/ui](https://ui.shadcn.com/) for the excellent component library
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework
- [Lucide](https://lucide.dev/) for beautiful icons
- [React](https://reactjs.org/) team for the amazing framework

---

**Built with ❤️ for free education and learning accessibility**

## 🚀 Live Demo

> **Note**: Replace this with your actual deployment URL after deploying to Netlify or Vercel

**🔗 [View Live Demo](https://your-eduflow-app.netlify.app)**

---

*Made with React, TypeScript, and lots of ☕*
