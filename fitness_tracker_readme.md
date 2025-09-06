# FitTrack MVP 🏋️‍♂️

A modern, futuristic fitness tracking web application built with React, Tailwind CSS, and Supabase. Track your workouts with style in a sleek, abstract interface designed for the future of fitness.

## ✨ Features

- 🎨 **Futuristic UI/UX** - Abstract design with glassmorphism and smooth animations
- 🔐 **Secure Authentication** - Email verification and password management via Supabase Auth
- 📊 **Personal Statistics** - Track workout frequency and progress with visual analytics
- 📝 **Workout Logger** - Add, edit, and delete workout sessions with detailed exercise tracking
- 👤 **Profile Management** - Update personal settings and preferences
- 📱 **Responsive Design** - Optimized for desktop, tablet, and mobile devices

## 🚀 Tech Stack

- **Frontend:** React 18, Tailwind CSS
- **Backend:** Supabase (PostgreSQL, Auth, Real-time)
- **Styling:** Custom design system with futuristic aesthetics
- **Deployment:** Vercel/Netlify ready
- **Fonts:** Times New Roman, Roboto

## 🎨 Design Philosophy

FitTrack embraces a **futuristic, abstract aesthetic** featuring:
- Modern glassmorphism effects
- Smooth transition animations
- Black, blue, green, and off-white color scheme
- Geometric shapes and holographic elements
- Asymmetrical layouts with floating UI components

## 📋 Prerequisites

Before running this project, make sure you have:

- Node.js (v16 or higher)
- npm or yarn package manager
- Supabase account and project setup

## ⚙️ Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/fittrack-mvp.git
   cd fittrack-mvp
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Environment Setup**
   
   Create a `.env.local` file in the root directory:
   ```env
   REACT_APP_SUPABASE_URL=your_supabase_url
   REACT_APP_SUPABASE_ANON_KEY=your_supabase_anon_key
   ```

4. **Supabase Database Setup**
   
   Run the following SQL in your Supabase SQL editor:
   ```sql
   -- Users table (handled by Supabase Auth)
   
   -- Workouts table
   CREATE TABLE workouts (
     id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
     user_id UUID REFERENCES auth.users NOT NULL,
     date DATE NOT NULL,
     duration INTEGER, -- in minutes
     notes TEXT,
     created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL,
     updated_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
   );
   
   -- Exercises table
   CREATE TABLE exercises (
     id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
     workout_id UUID REFERENCES workouts(id) ON DELETE CASCADE NOT NULL,
     name TEXT NOT NULL,
     sets INTEGER,
     reps INTEGER,
     weight DECIMAL(5,2),
     created_at TIMESTAMP WITH TIME ZONE DEFAULT timezone('utc'::text, now()) NOT NULL
   );
   
   -- Enable Row Level Security
   ALTER TABLE workouts ENABLE ROW LEVEL SECURITY;
   ALTER TABLE exercises ENABLE ROW LEVEL SECURITY;
   
   -- RLS Policies
   CREATE POLICY "Users can view own workouts" ON workouts FOR SELECT USING (auth.uid() = user_id);
   CREATE POLICY "Users can insert own workouts" ON workouts FOR INSERT WITH CHECK (auth.uid() = user_id);
   CREATE POLICY "Users can update own workouts" ON workouts FOR UPDATE USING (auth.uid() = user_id);
   CREATE POLICY "Users can delete own workouts" ON workouts FOR DELETE USING (auth.uid() = user_id);
   
   CREATE POLICY "Users can view own exercises" ON exercises FOR SELECT USING (auth.uid() = (SELECT user_id FROM workouts WHERE id = workout_id));
   CREATE POLICY "Users can insert own exercises" ON exercises FOR INSERT WITH CHECK (auth.uid() = (SELECT user_id FROM workouts WHERE id = workout_id));
   CREATE POLICY "Users can update own exercises" ON exercises FOR UPDATE USING (auth.uid() = (SELECT user_id FROM workouts WHERE id = workout_id));
   CREATE POLICY "Users can delete own exercises" ON exercises FOR DELETE USING (auth.uid() = (SELECT user_id FROM workouts WHERE id = workout_id));
   ```

5. **Start the development server**
   ```bash
   npm start
   # or
   yarn start
   ```

6. **Open your browser**
   
   Navigate to `http://localhost:3000`

## 📁 Project Structure

```
fittrack-mvp/
├── public/
├── src/
│   ├── components/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── workout/
│   │   ├── profile/
│   │   └── common/
│   ├── pages/
│   │   ├── Landing.jsx
│   │   ├── Dashboard.jsx
│   │   ├── WorkoutLogger.jsx
│   │   └── Profile.jsx
│   ├── hooks/
│   ├── utils/
│   ├── styles/
│   └── supabase/
├── docs/
│   ├── PRD.md
│   ├── design-system.md
│   └── user-flow.md
└── README.md
```

## 🔧 Available Scripts

- `npm start` - Runs the app in development mode
- `npm test` - Launches the test runner
- `npm run build` - Builds the app for production
- `npm run deploy` - Deploy to production (configure as needed)

## 🎯 MVP Features Scope

This is a **Minimum Viable Product (MVP)** focused on core functionality:

### ✅ Included Features
- Modern landing page with animations
- User authentication (signup/signin/email verification)
- Personal workout statistics dashboard
- Workout logger (CRUD operations)
- Exercise tracking (sets, reps, weight)
- Profile and settings management

### ❌ Explicitly Excluded (Future Versions)
- Social features
- Advanced analytics
- Nutrition tracking
- Third-party integrations
- Mobile app
- Offline functionality

## 🎨 Design System

The app follows a comprehensive design system featuring:
- **Colors:** Black (#000000), Blue (#0066FF), Green (#00FF66), Off White (#F8F9FA)
- **Typography:** Times New Roman (headings), Roboto (body text)
- **Components:** Glassmorphism cards, animated buttons, futuristic forms
- **Animations:** Smooth transitions, floating elements, glow effects

See `docs/design-system.md` for complete specifications.

## 🔐 Security

- Row Level Security (RLS) enabled on all tables
- Email verification required for signup
- Secure authentication via Supabase Auth
- Environment variables for sensitive data

## 📱 Responsive Design

- Mobile-first approach
- Optimized for all screen sizes
- Touch-friendly interactions
- Progressive enhancement

## 🚀 Deployment

### Vercel Deployment
1. Connect your GitHub repository to Vercel
2. Add environment variables in Vercel dashboard
3. Deploy automatically on git push

### Netlify Deployment
1. Build the project: `npm run build`
2. Deploy the `build` folder to Netlify
3. Configure environment variables

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Supabase for the excellent backend platform
- Tailwind CSS for the utility-first styling approach
- React community for the amazing ecosystem

## 📞 Support

If you encounter any issues or have questions:
1. Check the documentation in the `docs/` folder
2. Search existing issues on GitHub
3. Create a new issue with detailed information

---

**Built with ❤️ for the future of fitness tracking**