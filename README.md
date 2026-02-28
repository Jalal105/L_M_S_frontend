# Library Management System - Frontend

A modern, responsive React frontend for the Library Management System with digital content support.

## Features

- **User Authentication**: Secure login and registration
- **Book Management**: Browse, search, and filter books
- **Digital Library**: Access eBooks, journals, research papers, and more
- **Advanced Search**: Full-text search with filters and sorting
- **User Dashboard**: Manage borrowed books and downloads
- **Content Upload**: Upload digital content (librarians/admins only)
- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Real-time Updates**: Download tracking, view counts, ratings

## Tech Stack

- **React 18** - UI framework
- **React Router v6** - Navigation
- **Tailwind CSS** - Styling
- **Zustand** - State management
- **React Hook Form** - Form handling
- **Axios** - API calls
- **React Toastify** - Notifications
- **React Icons** - Icon library

## Installation

### Prerequisites

- Node.js 14+ and npm/yarn
- Backend API running on http://localhost:5000

### Setup

1. **Install dependencies**:
```bash
npm install
```

2. **Configure environment**:
Create a `.env` file in the root directory:
```
REACT_APP_API_URL=http://localhost:5000/api
```

3. **Start development server**:
```bash
npm start
```

The app will open at `http://localhost:3000`

## Project Structure

```
frontend/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Navbar.js          # Main navigation
│   │   ├── Footer.js          # Footer component
│   │   ├── Cards.js           # Reusable card components
│   │   └── PrivateRoute.js    # Protected route wrapper
│   ├── pages/
│   │   ├── Home.js            # Landing page
│   │   ├── Search.js          # Advanced search
│   │   ├── Auth/
│   │   │   ├── Login.js       # Login page
│   │   │   └── Register.js    # Registration page
│   │   ├── Books/
│   │   │   ├── BrowseBooks.js # Browse books with filters
│   │   │   └── BookDetail.js  # Book details page
│   │   ├── DigitalContent/
│   │   │   ├── BrowseDigitalContent.js
│   │   │   └── ContentDetail.js
│   │   ├── Dashboard/
│   │   │   ├── Dashboard.js       # User dashboard
│   │   │   ├── MyLibrary.js       # Borrowed books
│   │   │   ├── UploadContent.js   # Upload page
│   │   │   └── ManageBooks.js     # Manage books (librarian)
│   │   └── Admin/
│   │       └── Admin.js           # Admin panel
│   ├── services/
│   │   └── api.js             # API client & endpoints
│   ├── stores/
│   │   └── authStore.js       # Auth state management
│   ├── App.js                 # Main app component
│   ├── index.js               # React entry point
│   ├── index.css              # Global styles
│   └── App.css
├── tailwind.config.js
├── postcss.config.js
├── package.json
└── README.md
```

## Available Scripts

- `npm start` - Run development server
- `npm build` - Build for production
- `npm test` - Run tests
- `npm eject` - Eject from create-react-app (irreversible)

## API Integration

### Authentication

- Register: `POST /api/auth/register`
- Login: `POST /api/auth/login`
- Get Profile: `GET /api/auth/me`

### Books

- Get all books: `GET /api/books`
- Get book details: `GET /api/books/:id`
- Search books: `GET /api/books/search?query=keyword`
- Create book: `POST /api/books` (librarian)
- Update book: `PUT /api/books/:id` (librarian)
- Delete book: `DELETE /api/books/:id` (librarian)

### Digital Content

- Browse: `GET /api/digital-content`
- Search: `GET /api/digital-content/search?query=keyword`
- Get details: `GET /api/digital-content/:id`
- Trending: `GET /api/digital-content/trending`
- Recommended: `GET /api/digital-content/recommended`
- Browse by category: `GET /api/digital-content/browse/category/:category`
- Download: `GET /api/digital-content/:id/download`
- Upload: `POST /api/digital-content/upload` (librarian)
- Add review: `POST /api/digital-content/:id/review`

## Features by User Role

### Student
- Browse books and digital content
- Search and filter materials
- Download digital content
- View and write reviews
- Manage borrowed books

### Librarian
- All student features
- Upload digital content
- Manage books
- Issue and return books
- View user activities

### Admin
- All librarian features
- View system statistics
- Manage users
- Storage management
- System settings

## Responsive Design

The frontend is fully responsive with:
- Mobile-first approach
- Tailwind CSS responsive utilities
- Adaptive layouts for all screen sizes
- Touch-friendly interface
- Optimized navigation for mobile

## State Management

Uses Zustand for lightweight state management:
- Authentication state
- User data
- Token management
- Global error handling

## Form Handling

React Hook Form for efficient form management:
- Minimal re-renders
- Form validation
- Error handling
- Custom validations

## Error Handling

- Global error boundary
- API error handling with toast notifications
- Form validation errors
- Network error recovery

## Performance

- Code splitting with React.lazy
- Image optimization
- CSS minification
- Production build optimization

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Contributing

1. Create a feature branch
2. Make your changes
3. Submit a pull request

## License

ISC

## Support

For issues and questions, please contact the development team or open an issue on GitHub.
