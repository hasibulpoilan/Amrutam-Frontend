# Amrutam Frontend Assignment – Doctor Portal 

This project is built as part of the **Amrutam Frontend**.  
I have recreated the **Doctor Portal** using **React.js, TS**, implementing the UI screens provided in the Figma file.

The project focuses on:
- Pixel-perfect UI  
- Responsiveness  
- Clean reusable components  
- SEO considerations  
- Good code structure  
- Professional presentation of all required screens  



## 📌 Assignment Task Chosen  
**Doctor Portal**

### ✔ Why I chose this  
The Doctor Portal includes complex UI blocks (Forums, Consultations, Session Modes), which showcases advanced React + UI implementation skills.

---

# 📱 Pages Implemented 

I built the following 10 pages/sections fully responsive based on Figma:

1. **Header + Sticky Bar**
2. **Hero Section**
3. **Why Doctors Choose Us (5 Feature Rows)**
4. **Onboarding Steps Page**
5. **Testimonials Section**
6. **App Download Section**
7. **Featured In Section**
8. **FAQ Page**
9. **Contact Page**
10. **Footer**

Each page is structured as a separate reusable component using TailwindCSS for styling.

---

## 🧩 Tech Stack

### **Frontend**
- React.js (Vite)
- Tailwind CSS
- shadcn/ui Components
- lucide-react (icons)
- Custom assets from Figma

### **Why this stack?**
- Fast development  
- Great performance  
- Easy responsive styling  
- UI consistency  
- Clean modern component architecture  

---

# 🗂 Project Folder Structure

📦 amrutam-doctor-portal-frontend
│
├── 📁 client/
│   │
│   ├── 📁 assets/                # All images, icons, logos, illustrations
│   │     ├── dr1.png
│   │     ├── dr2.png
│   │     ├── mobile app.png
│   │     └── ...more assets
│   │
│   ├── 📁 components/            # Reusable UI components
│   │   │
│   │   ├── 📁 landing/           # All Landing Page Sections
│   │   │     ├── Header.tsx
│   │     │   ├── Hero.tsx
│   │     │   ├── WhyChooseUs.tsx
│   │     │   ├── OnboardingSteps.tsx
│   │     │   ├── AppDownload.tsx
│   │     │   ├── Testimonials.tsx
│   │     │   ├── Featured.tsx
│   │     │   ├── FAQ.tsx
│   │     │   ├── CTA.tsx
│   │     │   └── Footer.tsx
│   │     │
│   │   ├── 📁 ui/                # shadcn/ui components (Button, Card, Input etc.)
│   │   │     ├── button.tsx
│   │   │     ├── card.tsx
│   │   │     ├── accordion.tsx
│   │   │     └── ...more UI components
│   │
│   ├── 📁 hooks/                 # Custom React Hooks (e.g., toast hook)
│   │     ├── use-mobile.ts
│   │     ├── use-toast.ts
│   │     └── ...
│   │
│   ├── 📁 lib/                   # Utility functions, shared logic
│   │     ├── utils.ts
│   │     ├── utils.spec.ts
│   │     └── ...
│   │
│   ├── 📁 pages/                 # All React pages
│   │     ├── Home.tsx
│   │     └── ...
│   │
│   ├── App.tsx                   # Main App Component
│   ├── main.tsx                  # React Root Setup
│   ├── global.css                # Global Styling (Tailwind base)
│   ├── vite-env.d.ts             # TypeScript Vite Types
│   │
│
├── 📁 public/                    # Static public assets served directly
│   ├── favicon.ico
│   └── ...
│
├── package.json                  # Dependencies, scripts
├── package-lock.json / pnpm-lock.yaml
├── index.html                    # Root HTML for Vite
├── tailwind.config.js            # Tailwind Configuration
├── postcss.config.js             # PostCSS config for Tailwind
├── tsconfig.json                 # TypeScript Configuration
├── .gitignore                    # Files ignored in Git
├── .npmrc                        # Package manager configuration
├── vite.config.ts                # Vite Config (build + deployment)
└── README.md                     # Project Documentation
