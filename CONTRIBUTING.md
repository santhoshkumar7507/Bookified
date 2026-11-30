# Contributing to Bookified

Thank you for your interest in contributing to **Bookified**! We welcome community contributions to help improve this interactive AI voice reading platform.

---

## 🛠️ Development Setup

1. **Fork and clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/Bookified.git
   cd Bookified/my-app
   ```

2. **Install project dependencies:**
   ```bash
   npm install
   ```

3. **Configure environment keys:**
   Copy `.env.example` to `.env.local` inside `my-app` and provide your test credentials:
   ```bash
   cp .env.example .env.local
   ```

4. **Launch the local development server:**
   ```bash
   npm run dev
   ```

---

## 🌿 Branching and Commit Standards

- Create feature branches named after the feature or fix:
  - `feature/voice-persona-customization`
  - `fix/pdf-page-boundary-parsing`
  - `docs/clarify-clerk-billing-setup`
- Keep commit messages descriptive and clear, using conventional commit prefixes (`feat:`, `fix:`, `docs:`, `chore:`, `refactor:`, `ci:`).

---

## 🧪 Quality Standards

Before submitting a Pull Request, ensure that:
1. `npm run lint` passes without errors.
2. TypeScript types compile cleanly without `any` regressions.
3. Component styling remains mobile-responsive and follows Tailwind CSS standards.

---

## 📬 Submitting a Pull Request

1. Push your changes to your feature branch.
2. Open a Pull Request pointing to `main`.
3. Provide a clear description of your changes and any testing steps.
