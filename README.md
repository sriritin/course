# Antigravity Courses Platform

A premium online learning platform built with React, Tailwind CSS, and Framer Motion. This project features a completely responsive, modern UI with glassmorphism, dark/light mode support, and seamless animations.

## Features

- **Premium UI/UX:** Glassmorphism, smooth gradients, and Framer Motion animations.
- **Dark Mode Support:** Fully integrated dark mode with context API persistence.
- **Fake Authentication:** Login, Register, and Forgot Password flows using `localStorage`.
- **Course System:** Search, filter, and view detailed course pages.
- **Student Dashboard:** Track enrolled courses, wishlist, and progress.
- **Responsive Design:** Mobile-first approach for all pages.

## Tech Stack

- React 18
- Vite
- Tailwind CSS
- React Router DOM
- Framer Motion
- React Icons
- React Hot Toast

## Setup Instructions

1. Clone or download the repository.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Build for production:
   ```bash
   npm run build
   ```

## Dummy Data

The application uses dummy JSON data located in `src/data/dummy.js` to populate courses, categories, testimonials, FAQs, and pricing plans.

## Usage Notes

- This app relies on `localStorage` to simulate an backend database. Clearing your browser data will reset user state and course enrollments.
