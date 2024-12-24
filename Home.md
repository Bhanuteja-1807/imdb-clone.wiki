Welcome to the imdb-clone wiki!
Project Description: Movies Watchlist App
Overview: The Movies Watchlist App is a React-based web application designed to let users explore and manage their personalized watchlist of movies. It provides a seamless way to add or remove movies from the list and ensures persistence by storing the data locally on the user's device. The application uses Tailwind CSS for modern and responsive UI design, making the interface both user-friendly and visually appealing.

**Features:**
Movie Management:

Users can view a list of movies.
Each movie has options to be added to or removed from the watchlist.
Watchlist Functionality:

A dedicated section for the user's watchlist.
Real-time updates as movies are added or removed.
Persistent Data Storage:

Leverages browser localStorage to save the watchlist.
Ensures that the watchlist remains intact even after refreshing the page or closing the browser.
Routing:

Provides easy navigation between:
Home Page: Displays movies and a banner.
Watchlist Page: Shows movies saved in the watchlist.
Uses react-router-dom for smooth navigation.
Responsive Design:

Styled with Tailwind CSS for a responsive and clean layout.
Optimized for various screen sizes and devices.
**Technologies Used:**
Frontend Framework:

React.js: For building the user interface.
React Router: For routing and navigation.
Styling:

Tailwind CSS: For utility-first and modern styling.
State Management:

React's useState for managing the watchlist.
React's useEffect for lifecycle management.
Storage:

Browser localStorage for persisting user data.
User Journey:
Explore Movies:

On visiting the homepage, users see a banner and a list of movies.
Each movie has options to be added to the watchlist.
Manage Watchlist:

The watchlist page displays all saved movies.
Users can remove movies directly from the watchlist.
Session Persistence:

The watchlist is saved in localStorage and automatically reloaded when the app is revisited.
