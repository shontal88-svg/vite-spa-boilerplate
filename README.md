# Vite SPA Boilerplate

A minimal boilerplate for building Single Page Applications (SPA) with [Vite](https://vite.dev/).

## Features

- Fast development with Vite's HMR (Hot Module Replacement)
- Optimized production builds
- Minimal setup, ready to extend

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or later)
- npm (comes with Node.js)

### Installation

```bash
git clone https://github.com/shontal88-svg/vite-spa-boilerplate.git
cd vite-spa-boilerplate
npm install
```

### Development

```bash
npm run dev
```

Opens the app at `http://localhost:5173`.

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

## Project Structure

```
├── index.html        # Entry HTML file
├── src/
│   ├── main.js       # Application entry point
│   ├── style.css     # Global styles
│   └── counter.js    # Example counter module
├── public/           # Static assets
├── vite.config.js    # Vite configuration (optional)
└── package.json
```

## License

MIT
