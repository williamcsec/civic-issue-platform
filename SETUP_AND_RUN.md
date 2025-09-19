# Civic Issue Platform - Setup & Run Guide

This guide will help you set up and run the Civic Issue Platform project from scratch.

---

## Prerequisites
- **Node.js** (v18 or newer recommended)
- **npm** (comes with Node.js)

---

## 1. Clone the Repository
If you haven't already, clone the project:
```sh
git clone <your-repo-url>
cd civic-issue-platform
```

---

## 2. Install Dependencies
Install all required packages:
```sh
npm install
```

---

## 3. Project Structure
- `components/` - React components (UI, municipal, citizen, etc.)
- `styles/globals.css` - Main CSS file (uses Tailwind CSS v3)
- `tailwind.config.js` - Tailwind CSS configuration
- `postcss.config.mjs` - PostCSS configuration
- `main.tsx` - App entry point

---

## 4. Tailwind CSS Setup
- **Tailwind v3 is used.**
- `styles/globals.css` must start with:
  ```css
  @tailwind base;
  @tailwind components;
  @tailwind utilities;
  ```
- `tailwind.config.js` should have content paths:
  ```js
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
    "./components/**/*.{js,ts,jsx,tsx}",
  ]
  ```

---

## 5. Running the Project
Start the development server:
```sh
npm run dev
```
- The app will be available at the URL shown in the terminal (usually http://localhost:5173/).

---

## 6. Troubleshooting
- **No CSS?**
  - Make sure you are using Tailwind v3 (`npm list tailwindcss` should show `tailwindcss@3.x.x`).
  - Ensure the top of `styles/globals.css` has the three `@tailwind` directives.
  - Restart the dev server after any config changes.
- **PostCSS errors?**
  - `postcss.config.mjs` should look like:
    ```js
    export default {
      plugins: {
        tailwindcss: {},
        autoprefixer: {},
      },
    };
    ```
- **Import errors?**
  - All imports should use relative paths (e.g., `../ui/button`).
  - Do not include version numbers in import paths.

---

## 7. Useful Scripts
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

---

## 8. Additional Notes
- If you upgrade to Tailwind v4, you must update your CSS and config as described in the Tailwind v4 migration guide.
- For custom at-rules like `@custom-variant` or `@theme`, ensure you have the necessary plugins or remove them for compatibility.

---

## 9. Support
If you encounter issues, check the error messages in your terminal and review this guide. For further help, open an issue in the repository.
