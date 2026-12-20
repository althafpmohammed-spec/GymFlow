# GymFlow

A modern, responsive gym management dashboard built with React and Vite.

> **MVP note:** This version stores demo data in browser `localStorage`. It is for learning, demos, and UI testing—not production use with real member data, staff accounts, multiple gyms, or online payments.

## Features
- Dashboard with member, attendance, revenue, and expiring-membership summaries
- Searchable member directory; add and remove members
- Daily attendance check-in with duplicate check-in protection
- Membership plan overview
- Payment recording and transaction history
- Responsive desktop/mobile layout
- Demo data on first launch

## Stack
React 18 · Vite 6 · Lucide React · CSS · browser localStorage

## Requirements
Node.js 20.19+ or 22.12+ recommended, npm, and Git.

## Run locally
1. Extract the ZIP and open a terminal in the `GymFlow` folder.
2. Install packages:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open the local URL shown in the terminal (usually `http://localhost:5173`).

Build and preview:
```bash
npm run build
npm run preview
```

## Project structure
```text
GymFlow/
├── .gitignore
├── LICENSE
├── README.md
├── index.html
├── package.json
├── vite.config.js
└── src/
    ├── App.jsx
    ├── index.css
    └── main.jsx
```

## Publish to GitHub
Create an empty GitHub repository named `GymFlow`. Then, from this project folder:
```bash
git init
git add .
git commit -m "Initial GymFlow MVP"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/GymFlow.git
git push -u origin main
```
Replace `YOUR-USERNAME` with your GitHub username.

## Before production
- Replace localStorage with a secure backend such as Supabase/PostgreSQL.
- Add authentication and role-based permissions.
- Enforce gym-level data isolation (for example, `gym_id` and database row-level security).
- Validate data server-side; browser checks are not security controls.
- Add backups, audit logs, privacy controls, and tested restore procedures.
- Integrate payments through a trusted provider; never store card details here.
- Test with synthetic data and obtain a security review before onboarding a real gym.

## License
MIT. See [LICENSE](./LICENSE).
