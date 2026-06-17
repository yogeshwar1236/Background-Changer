# Background Color Changer

A simple and interactive React application that allows users to change the background color of the page by clicking on color buttons.

## Features

- 🎨 **9 Color Options**: Red, Green, Blue, Yellow, Orange, Lavender, White, Black, and Purple
- ⚡ **Instant Feedback**: Smooth color transitions with 200ms duration
- 📱 **Responsive Design**: Works seamlessly on different screen sizes
- 🎯 **Simple UI**: Clean and intuitive button interface positioned at the bottom of the screen
- ⚙️ **Built with Modern Tools**: React 19 + Vite for fast development

## Tech Stack

- **React** (v19.2.6) - JavaScript library for building user interfaces
- **Vite** (v8.0.12) - Next generation frontend build tool
- **Tailwind CSS** (v4.3.0) - Utility-first CSS framework
- **ESLint** - Code quality and consistency

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone or navigate to the project directory
2. Install dependencies:
```bash
npm install
```

### Development

Run the development server:
```bash
npm run dev
```

The app will be available at `http://localhost:5173` (or another port if 5173 is in use).

### Build

Create a production build:
```bash
npm run build
```

### Preview

Preview the production build:
```bash
npm run preview
```

### Linting

Check code quality with ESLint:
```bash
npm run lint
```

## How to Use

1. Open the application in your browser
2. Click any color button at the bottom of the screen
3. The background color will smoothly transition to the selected color
4. Click other buttons to change colors

## Project Structure

```
src/
├── App.jsx          # Main component with color changing logic
├── App.css          # App styling
├── index.css        # Global styles
├── main.jsx         # Application entry point
└── assets/          # Images and assets
```

## License

This project is open source and available for personal and educational use.
