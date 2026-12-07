# ReactJS - Hello World

A basic React application that displays the text **"Hello, World!"** on the screen.

## Problem Statement

Develop a basic "Hello World" React application.

## Problem Description

Create a simple React application that displays the text "Hello, World!" on the screen.

## Tech Stack

- [React](https://react.dev/)
- [Vite](https://vitejs.dev/) (build tool and dev server)

## Prerequisites

- [Node.js](https://nodejs.org/) v18 or later
- npm (comes with Node.js)

## Getting Started

1. **Clone the repository**

   ```bash
   git clone <your-repository-url>
   cd hello-world
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Start the development server**

   ```bash
   npm run dev
   ```

4. **Open the app**

   Visit the local URL shown in the terminal (usually `http://localhost:5173`).

## Expected Output

The browser displays:

```
Hello, World!
```

## Project Structure

```
hello-world/
├── public/
├── src/
│   ├── App.jsx      # Main component that renders "Hello, World!"
│   └── main.jsx     # Entry point that mounts the app
├── index.html
├── package.json
└── README.md
```

## Available Scripts

| Command           | Description                          |
| ----------------- | ------------------------------------ |
| `npm run dev`     | Start the development server         |
| `npm run build`   | Create a production build            |
| `npm run preview` | Preview the production build locally |

## Code Overview

`src/App.jsx`

```jsx
function App() {
  return (
    <div>
      <h1>Hello, World!</h1>
    </div>
  );
}

export default App;
```