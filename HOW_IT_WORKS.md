# User Directory App - How It Works

## Overview
This is a responsive single-page React.js application that fetches and displays user data from the JSONPlaceholder API with real-time search functionality.

## Component Structure

### 1. App.jsx (Main Component)
- **State Management**: Uses three useState hooks to manage users data, filtered results, search term, loading state, and error handling
- **Data Fetching**: useEffect hook fetches user data from https://jsonplaceholder.typicode.com/users when the component mounts
- **Search Logic**: Second useEffect hook filters users based on search term (case-insensitive) whenever searchTerm or users array changes
- **Conditional Rendering**: Displays loading spinner, error messages, "no results" message, or the user list based on current state

### 2. SearchBar.jsx
- Simple, reusable search input component built with Material UI TextField
- Accepts searchTerm and onSearchChange props for controlled input
- Fully accessible with placeholder text and proper labeling

### 3. UserList.jsx
- Container component that maps over the filtered users array
- Uses Material UI Grid system for responsive layout
- Passes individual user data to UserCard components

### 4. UserCard.jsx
- Displays detailed user information in a clean, card-based layout
- Shows: name, username, email, phone, website, company info, and address
- Includes hover effects for better UX
- Uses Material UI icons for visual enhancement
- Fully responsive design that adapts to different screen sizes

## Key Features

**API Integration**: Fetches data asynchronously with proper error handling

**Real-time Search**: Filters users by name as you type, case-insensitive

**Loading States**: Shows spinner while data is being fetched

**Error Handling**: Displays user-friendly error messages if API call fails

**Responsive Design**:
- Mobile (xs): 1 card per row
- Tablet (sm): 2 cards per row
- Desktop (md+): 3 cards per row

**Clean UI**: Professional Material UI components with hover effects and smooth transitions

## Technologies Used
- React.js (functional components + hooks)
- Material UI for styling and components
- Fetch API for HTTP requests
- Modern ES6+ JavaScript

## Running the App
```bash
npm install
npm run dev
```

The app will automatically fetch and display user data, ready for searching and browsing.
