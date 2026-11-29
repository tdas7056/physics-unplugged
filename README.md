# Physics Unplugged ⚛️

**An Online Physics Examination Platform by Tanmay Das**

Physics Unplugged is an online examination platform designed for Physics students. It helps teachers create and manage examinations while allowing students to take online tests, view results, and review detailed explanations.

## 🚀 Features

### 👨‍🎓 Student Dashboard
- Student registration and login
- View available examinations
- Timed online MCQ examinations
- Automatic exam submission
- Question navigation and marking for review
- Exam history and performance tracking
- Detailed answer review and explanations

### 👨‍🏫 Teacher Dashboard
- Create, edit, and publish examinations
- Question bank management
- Organise questions by class
- Import questions using JSON
- Upload question images
- Configure exam duration
- Positive and negative marking
- Student result management
- Export examination results to Excel

### 🔐 Security
- Supabase authentication
- Row Level Security (RLS)
- Cloudflare Turnstile CAPTCHA
- Protected teacher access
- Secure examination data management

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend |
| Vite | Development and build |
| Supabase | Database and authentication |
| PostgreSQL | Database |
| Cloudflare Turnstile | CAPTCHA protection |
| Lucide React | Icons |
| XLSX | Excel export |

## 💻 Installation

### 1. Clone Repository

```bash
git clone https://github.com/tdas7056/physics-unplugged.git
```

### 2. Open Project

```bash
cd physics-unplugged
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_TURNSTILE_SITE_KEY=your_turnstile_site_key
```

Use your own project credentials. Never expose private service-role keys in frontend code.

### 5. Run Development Server

```bash
npm run dev
```

### 6. Build for Production

```bash
npm run build
```

## 🌐 Deployment

The project can be deployed using Vercel or another hosting platform supporting Vite.

- Build command: `npm run build`
- Output directory: `dist`

Configure your environment variables and Supabase authentication redirect URLs in your hosting settings.

## 👨‍💻 Developer

**Tanmay Das**

Project: Physics Unplugged

GitHub: https://github.com/tdas7056/physics-unplugged

---

⭐ If you find this project useful, consider giving it a star!

**Physics Unplugged – Making Physics Learning Smarter.**
