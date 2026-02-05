<<<<<<< HEAD
# Movies-List-Application

A modern, fast movie browsing application built with React and Vite. This project showcases a responsive web application for discovering and exploring movies.

## 🎬 Features

- **Fast Performance**: Built with Vite for lightning-fast development and production builds
- **Modern React**: Uses React 19 with the latest features and best practices
- **Hot Module Replacement (HMR)**: Instant updates during development without losing state
- **Clean Code**: ESLint configured to maintain consistent code quality
- **Responsive Design**: CSS-based styling for a modern, adaptive user interface

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v16 or higher)
- **npm** or **yarn**

### Installation

1. Clone or navigate to the project directory:
```bash
cd movies-site
```

2. Install dependencies:
```bash
npm install
```

### Development

Start the development server with hot module replacement:
```bash
npm run dev
```

The application will open at `http://localhost:5173` (or another available port).

### Building for Production

Create an optimized production build:
```bash
npm run build
```

### Preview Production Build

Preview the production build locally:
```bash
npm run preview
```

### Linting

Run ESLint to check code quality:
```bash
npm run lint
```

## 📁 Project Structure

```
movies-site/
├── src/
│   ├── App.jsx          # Main application component
│   ├── App.css          # Application styles
│   ├── main.jsx         # React entry point
│   ├── index.css        # Global styles
│   └── assets/          # Images and static files
├── public/              # Static assets
├── package.json         # Project dependencies and scripts
├── vite.config.js       # Vite configuration
├── eslint.config.js     # ESLint configuration
└── index.html           # HTML template
```

## 🛠️ Technologies Used

- **React 19**: User interface library
- **Vite 7**: Fast build tool and dev server
- **ESLint 9**: Code quality and linting
- **CSS3**: Styling and responsive design

## 📝 Development Notes

- The project uses ES modules (`type: "module"` in package.json)
- React Fast Refresh is configured for smooth development experience
- Code changes are automatically linted on save (with ESLint configured)

## 🤝 Contributing

When making changes to the code:

1. Ensure your code passes ESLint checks: `npm run lint`
2. Test your changes during development with `npm run dev`
3. Build the project to verify production compatibility: `npm run build`

## 📄 License

This project is part of ReactJS coursework at university.
