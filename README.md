# Seyran - Modern E-commerce Platform

<div align="center">
  <img src="./src/assets/images/logo.png" alt="Seyran Logo" width="200" />
  <p>A high-performance Nike landing page and shop built with React and Tailwind CSS.</p>

  <div>
    <img src="https://img.shields.io/badge/-React.js-black?style=for-the-badge&logo=react&color=61DAFB" alt="react" />
    <img src="https://img.shields.io/badge/-Tailwind_CSS-black?style=for-the-badge&logo=tailwindcss&color=06B6D4" alt="tailwindcss" />
    <img src="https://img.shields.io/badge/-Vite-black?style=for-the-badge&logo=vite&color=646CFF" alt="vite" />
    <img src="https://img.shields.io/badge/-Vitest-black?style=for-the-badge&logo=vitest&color=6E9F18" alt="vitest" />
  </div>
</div>

---

## 📖 Table of Contents
1. [Introduction](#introduction)
2. [Tech Stack](#tech-stack)
3. [Features](#features)
4. [Testing](#testing)
5. [Quick Start](#quick-start)

---

## <a name="introduction">🤖 Introduction</a>

**Seyran** is a premium e-commerce landing page project. It demonstrates advanced frontend development techniques, focusing on performance, reusable component architecture, and pixel-perfect design. The project is fully responsive and optimized for a modern shopping experience.

## <a name="tech-stack">⚙️ Tech Stack</a>

- **React.js**: Functional components and modern Hooks.
- **Tailwind CSS**: Utility-first styling for rapid and maintainable UI development.
- **Vite**: Ultra-fast build tool and development server.
- **Day.js**: For precise delivery time calculations.
- **Axios**: Handling asynchronous API requests for cart management.

## <a name="features">🔋 Features</a>

- **Dynamic Hero Section**: Interactive elements showcasing new collections.
- **Cart Management**: Real-time cart updates with interactive delivery options.
- **Order Tracking**: Visual progress bars and estimated delivery time calculation.
- **Mobile Responsive**: Fully adaptive design using Tailwind's mobile-first approach.
- **Performance Optimized**: Uses `useMemo`, `useCallback`, and `React.memo` to prevent unnecessary re-renders.

## <a name="testing">🧪 Testing</a>

Quality assurance is a priority. This project includes unit and integration tests:
- **Vitest & React Testing Library**: Testing component rendering and user interactions.
- **Mocking**: Axios calls are mocked to ensure reliable and fast test execution.

To run tests:
```bash
npm run test