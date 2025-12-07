# DSA Tracker

A simple website to store and practice DSA questions.

## Features

- **Question Store**: View all available DSA questions.
- **Daily Practice**: Practice questions in sets of 10.
- **Persistence**: Progress is saved automatically using LocalStorage.
- **History**: View previously completed sets.
- **Alerts**: Get notified when you're running low on questions.

## Folder Structure

- `/app`: Main application code (Next.js App Router).
  - `/questions`: Page to view all questions.
  - `/practice`: Page for daily practice sets.
  - `/completed`: Page to view completed sets.
  - `/components`: Reusable UI components (Navbar, QuestionCard, etc.).
  - `/lib`: Utility functions (data fetching).
  - `layout.tsx`: Main layout with global styles and font settings.
  - `page.tsx`: Home page.
- `/data`: Contains `questions.json`, the source of truth for questions.

## How to Run

1. Install dependencies:
   ```bash
   npm install
   ```

2. Run the development server:
   ```bash
   npm run dev
   ```

3. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Logic Explanation

- **Data Source**: Questions are stored in `data/questions.json`.
- **State Management**:
  - `currentSetIndex`: Tracks which set of 10 questions you are currently on.
  - `completedQuestionIds`: Tracks individual questions you have checked off.
  - `completedSets`: Stores history of completed sets (date and questions).
  - These are saved to the browser's `localStorage` so you don't lose progress on refresh.
- **Practice Flow**:
  - The app calculates the current set based on `currentSetIndex`.
  - When you check all 10 questions, a "Next Set" button appears.
  - Clicking it saves the current set to history and advances the index.
