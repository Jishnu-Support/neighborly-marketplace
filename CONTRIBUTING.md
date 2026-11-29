# Contributing to Bizearch.in

Thank you for your interest in contributing to **Bizearch.in**! We welcome community contributions, bug fixes, UI enhancements, and feature suggestions.

---

## 🚀 Getting Started

1. **Fork the Repository:**
   Click the **Fork** button on GitHub to create your own copy of the repository.

2. **Clone your Fork:**
   ```bash
   git clone https://github.com/<your-username>/neighborly-marketplace.git
   cd neighborly-marketplace
   ```

3. **Install Dependencies:**
   ```bash
   npm install
   ```

4. **Run the Development Server:**
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 🛠️ Development Guidelines

### Branching Strategy
- Create a dedicated feature branch for your work:
  ```bash
  git checkout -b feat/your-feature-name
  # or
  git checkout -b fix/your-bugfix-name
  ```

### Code Quality & Standards
- **TypeScript:** Ensure strict typing. All code must pass `npx tsc --noEmit` without errors.
- **Production Build:** Always verify that `npm run build` succeeds cleanly before opening a pull request.
- **Mobile First:** Bizearch is heavily used on mobile devices. Always test responsive behavior on small screen viewports (360px - 414px width).
- **Zero Commission Philosophy:** Core functionality (direct WhatsApp contact, direct phone dialer, verified listings) must remain transparent and unencumbered by artificial paywalls or middleman markups.

---

## 📤 Submitting a Pull Request

1. Commit your changes with clear, descriptive commit messages:
   ```bash
   git commit -m "Add real-time category filtering to Discover page"
   ```
2. Push to your fork:
   ```bash
   git push origin feat/your-feature-name
   ```
3. Open a Pull Request against the `main` branch of `Jishnu-Support/neighborly-marketplace`.
4. Fill out the PR template completely with verification steps and screenshots.

---

## 📜 Code of Conduct
Please be respectful, collaborative, and constructive in all repository discussions, issue comments, and code reviews.
