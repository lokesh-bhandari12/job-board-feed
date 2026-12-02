# Job Board Feed

A clean, responsive Job Board Feed web application built with **React** and **Redux Toolkit** that allows users to search, filter, sort, paginate, and bookmark job listings.

## Live Demo & Repository
- **Live App:** [https://job-board-feed-uld1-zeta.vercel.app](https://job-board-feed-uld1-zeta.vercel.app)
- **GitHub Repository:** [https://github.com/lokesh-bhandari12/job-board-feed](https://github.com/lokesh-bhandari12/job-board-feed)

## Features
- **Job Listings Feed:** Displays 15 mock job opportunities with title, company, location, salary, and posting date.
- **Keyword Search:** Real-time search by job title.
- **Multi-Criteria Filtering:** Filter listings dynamically by Company and Location.
- **Sorting:** Sort jobs by Date Posted (Newest) or Salary (High to Low / Low to High).
- **Bookmark Management:** Save/unsave jobs and view bookmarked listings in a dedicated **Bookmarks** tab with a live counter.
- **Redux State Management:** All application states (search, filters, sort order, bookmarks, and active pagination page) are centrally managed using Redux Toolkit.
- **Pagination:** Client-side pagination displaying 5 jobs per page with Previous/Next controls.

## Tech Stack
- **Frontend:** React 18, Vite
- **State Management:** Redux Toolkit (`@reduxjs/toolkit`), React-Redux (`react-redux`)
- **Styling:** Custom CSS3
- **Deployment:** Vercel

## Project Structure
```text
job-board-feed/
├── public/
├── src/
│   ├── App.css         # Application styling
│   ├── App.jsx         # Main UI, filtering, sorting, and pagination logic
│   ├── jobs.json       # Static JSON data for 15 job listings
│   ├── main.jsx        # React entry point with Redux Provider
│   └── store.js        # Redux Toolkit slice and store configuration
├── .npmrc              # Dependency resolution config for builds
├── index.html
└── package.json
